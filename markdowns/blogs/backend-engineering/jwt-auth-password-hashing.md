---
title: "JWT Authentication and Password Hashing From First Principles"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 7
---

# JWT Authentication and Password Hashing From First Principles

## Learning Objectives
- Explain why passwords must never be stored in plaintext or reversibly encrypted, and how a salted hash function protects them
- Implement password hashing with bcrypt and issue/verify a signed JWT for stateless authentication
- Identify the specific attacks (rainbow tables, token tampering, replay) each mechanism defends against

## Why This Matters
Even backend engineers who will only ever call `hash_password()` and `verify_token()` from a library need to understand what those functions are actually protecting against — because the moment something goes wrong (a security review, a breach post-mortem, a subtly broken auth flow), that understanding is what lets you reason correctly instead of guessing. Authentication is one of the few areas where "it looks like it works" and "it is actually secure" can diverge sharply, so the underlying mechanics deserve to be understood, not just imported.

## The Concept
**Password hashing** solves the problem of authenticating a user without ever storing their actual password. A cryptographic hash function turns the password into a fixed-length string that cannot practically be reversed. But a plain hash alone is still vulnerable to precomputed "rainbow table" attacks, so a password hashing algorithm like bcrypt adds a random **salt** per password (so two users with the same password get different hashes) and a deliberately tunable **cost factor** (so computing the hash is slow enough to make brute-forcing expensive, but fast enough to not annoy a real user logging in once).

**JWT (JSON Web Token) authentication** solves a different problem: once a user has proven who they are, how does the server avoid re-checking a password on every single request? A JWT is a signed, self-contained token: a header, a payload of claims (who the user is, when the token expires), and a cryptographic signature over both. Because the signature is verifiable with a secret (or public key) the server holds, the server can trust the claims in a presented token without looking anything up — as long as the signature checks out and the token hasn't expired. This is what "stateless" means here: no server-side session store is required to validate a request.

```mermaid
sequenceDiagram
    participant U as User
    participant API as Fitness API
    participant DB as User Store

    U->>API: POST /login {email, password}
    API->>DB: fetch stored password_hash for email
    API->>API: bcrypt.verify(password, password_hash)
    API-->>U: 200 {access_token: JWT}
    Note over U,API: token contains user_id + expiry, signed by server secret

    U->>API: GET /workouts (Authorization: Bearer JWT)
    API->>API: verify signature + check expiry
    API-->>U: 200 {workouts: [...]}
    Note over API: no database lookup needed to authenticate this request
```

## Code Example
Consider a fitness-tracker app's authentication endpoints.

```python
from datetime import datetime, timedelta, timezone

import bcrypt
import jwt
from fastapi import FastAPI, HTTPException, Depends
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from pydantic import BaseModel

JWT_SECRET = "replace-with-a-long-random-value-from-your-secret-manager"
JWT_ALGORITHM = "HS256"
ACCESS_TOKEN_TTL = timedelta(hours=2)

app = FastAPI()
bearer_scheme = HTTPBearer()


def hash_password(plain_password: str) -> str:
    # bcrypt generates and embeds a random salt automatically; the cost
    # factor (12 here) controls how slow — and brute-force-resistant — hashing is.
    salt = bcrypt.gensalt(rounds=12)
    hashed = bcrypt.hashpw(plain_password.encode("utf-8"), salt)
    return hashed.decode("utf-8")


def verify_password(plain_password: str, stored_hash: str) -> bool:
    return bcrypt.checkpw(plain_password.encode("utf-8"), stored_hash.encode("utf-8"))


def create_access_token(user_id: str) -> str:
    now = datetime.now(timezone.utc)
    payload = {
        "sub": user_id,
        "iat": now,
        "exp": now + ACCESS_TOKEN_TTL,
    }
    return jwt.encode(payload, JWT_SECRET, algorithm=JWT_ALGORITHM)


def decode_access_token(token: str) -> str:
    try:
        payload = jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGORITHM])
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="invalid token")
    return payload["sub"]


class LoginRequest(BaseModel):
    email: str
    password: str


# --- Example fake user store for illustration ---
_users_db = {
    "runner@example.com": {
        "user_id": "u_123",
        "password_hash": hash_password("correct-horse-battery-staple"),
    }
}


@app.post("/login")
def login(payload: LoginRequest):
    user = _users_db.get(payload.email)
    if not user or not verify_password(payload.password, user["password_hash"]):
        # Same error for "no such user" and "wrong password" — don't leak which one.
        raise HTTPException(status_code=401, detail="invalid email or password")
    token = create_access_token(user["user_id"])
    return {"access_token": token, "token_type": "bearer"}


def current_user_id(creds: HTTPAuthorizationCredentials = Depends(bearer_scheme)) -> str:
    return decode_access_token(creds.credentials)


@app.get("/workouts")
def list_workouts(user_id: str = Depends(current_user_id)):
    return {"user_id": user_id, "workouts": ["5k run", "leg day"]}
```

## Common Pitfalls
- Hashing passwords with a fast general-purpose hash (MD5, SHA-256 alone) instead of a purpose-built, slow algorithm like bcrypt, Argon2, or scrypt — fast hashes make brute-forcing cheap.
- Storing JWTs long-lived with no expiration, so a leaked token grants access indefinitely; use short-lived access tokens plus a separate refresh-token flow instead.
- Putting sensitive data (raw email, roles used for authorization decisions) directly in the JWT payload, which is base64-encoded, not encrypted, and readable by anyone holding the token.
- Returning different error messages for "user not found" versus "wrong password," which lets an attacker enumerate valid accounts.
- Forgetting that a JWT cannot be revoked before it expires without extra infrastructure (a blocklist or short TTLs) — "stateless" cuts both ways.

## Try It Yourself
Add a refresh-token flow: issue a long-lived, single-purpose refresh token alongside the short-lived access token at login, store only its hash server-side, and write a `/refresh` endpoint that exchanges a valid refresh token for a new access token without requiring the password again.

## Further Reading
- OWASP Cheat Sheet Series, "Password Storage" and "JSON Web Token for Java" (language-agnostic guidance)
- RFC 7519, "JSON Web Token (JWT)"
- bcrypt's original paper, "A Future-Adaptable Password Scheme" by Niels Provos and David Mazières

## Key Takeaways
- Never store plaintext or reversibly-encrypted passwords; use a slow, salted hashing algorithm purpose-built for passwords.
- A JWT's signature makes its claims tamper-evident, letting a server authenticate a request without a database lookup — but only until it expires.
- Short-lived access tokens plus a separate refresh mechanism balance statelessness against the need to revoke access.
- Uniform error responses on login prevent leaking which part of the credential pair was wrong.
