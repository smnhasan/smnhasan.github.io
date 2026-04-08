---
title: "Caching Role-Based Access Control Decisions"
parent: "Backend Engineering"
grand_parent: "Blog"
nav_order: 8
---

# Caching Role-Based Access Control Decisions

## Learning Objectives
- Explain the structure of role-based access control (users, roles, permissions) and why permission checks can become a hot path
- Implement a cache-aside layer over role-permission lookups using a fast key-value store
- Design cache invalidation that fires correctly when roles or permissions change

## Why This Matters
Role-based access control (RBAC) is checked on nearly every authorized request a system handles — sometimes several times per request, for nested resources. If each check requires joining users to roles to permissions in the primary database, that query runs constantly, competing for the same database capacity as the actual business logic it's supposed to be gating. Because role-to-permission mappings change rarely compared to how often they're read, they're an excellent candidate for caching: a textbook case of read-heavy, write-light data.

## The Concept
In RBAC, permissions are attached to roles, and roles are attached to users, so "can this user delete this post" resolves through an indirection: user → roles → permissions → does any role grant this permission. The role-to-permission mapping itself changes only when an administrator edits role definitions — far less often than user requests query it — which makes it a good fit for a **cache-aside** pattern: on a cache miss, load the mapping from the primary database and populate the cache; on a hit, skip the database entirely; and on any write that changes a role's permissions, explicitly invalidate the cached entry for that role so stale grants can't outlive the change.

The two failure modes to design against are opposite each other: caching too loosely (long TTL, no invalidation on writes) risks a revoked permission remaining active for users until the cache expires; caching too tightly (very short TTL as the only safety net) defeats the purpose by hitting the database almost as often as no cache at all. Explicit invalidation on write, backed by a moderate TTL as a safety net for any invalidation you miss, gets the best of both.

```mermaid
sequenceDiagram
    participant Req as Incoming Request
    participant App as Application
    participant Cache as Redis
    participant DB as Primary DB

    Req->>App: can role "editor" perform "publish_post"?
    App->>Cache: GET perms:editor
    alt cache hit
        Cache-->>App: {"publish_post", "edit_post", ...}
    else cache miss
        App->>DB: SELECT permissions JOIN role_permissions WHERE role = 'editor'
        DB-->>App: {"publish_post", "edit_post", ...}
        App->>Cache: SET perms:editor (TTL 300s)
    end
    App-->>Req: allow / deny

    Note over App,Cache: separately, when an admin edits role "editor"...
    App->>DB: UPDATE role_permissions
    App->>Cache: DEL perms:editor
```

## Code Example
Consider a blog/CMS platform where every write action (publish, edit, delete, moderate comments) is gated by a role check.

```python
import json
from functools import wraps

import redis.asyncio as redis
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

cache = redis.Redis(host="localhost", decode_responses=True)
PERMISSION_CACHE_TTL = 300  # seconds; safety net beyond explicit invalidation


async def get_role_permissions(session: AsyncSession, role_name: str) -> set[str]:
    cache_key = f"perms:{role_name}"
    cached = await cache.get(cache_key)
    if cached is not None:
        return set(json.loads(cached))

    rows = await session.execute(
        select(Permission.name)
        .join(RolePermission, RolePermission.permission_id == Permission.id)
        .join(Role, Role.id == RolePermission.role_id)
        .where(Role.name == role_name)
    )
    permissions = {row[0] for row in rows}
    await cache.set(cache_key, json.dumps(list(permissions)), ex=PERMISSION_CACHE_TTL)
    return permissions


async def user_has_permission(session: AsyncSession, user_role: str, permission: str) -> bool:
    permissions = await get_role_permissions(session, user_role)
    return permission in permissions


async def update_role_permissions(session: AsyncSession, role_name: str, new_permissions: set[str]) -> None:
    """Admin action: change what a role can do. Must invalidate the cache
    in the same operation, not rely on TTL expiry alone."""
    role = (await session.execute(select(Role).where(Role.name == role_name))).scalar_one()
    await session.execute(RolePermission.__table__.delete().where(RolePermission.role_id == role.id))
    for perm_name in new_permissions:
        perm = (await session.execute(select(Permission).where(Permission.name == perm_name))).scalar_one()
        session.add(RolePermission(role_id=role.id, permission_id=perm.id))
    await session.commit()

    await cache.delete(f"perms:{role_name}")  # explicit invalidation on write


def require_permission(permission: str):
    """Decorator-style guard usable on request handlers."""
    def decorator(handler):
        @wraps(handler)
        async def wrapper(*args, session: AsyncSession, user_role: str, **kwargs):
            if not await user_has_permission(session, user_role, permission):
                raise PermissionError(f"role '{user_role}' lacks '{permission}'")
            return await handler(*args, session=session, user_role=user_role, **kwargs)
        return wrapper
    return decorator


@require_permission("publish_post")
async def publish_post(post_id: int, *, session: AsyncSession, user_role: str):
    # ... actual publish logic
    return {"post_id": post_id, "status": "published"}
```

## Common Pitfalls
- Invalidating the cache for the wrong key — e.g. clearing a user-level cache entry when the change was actually to a role, leaving every other user with that role still serving stale permissions.
- Setting no TTL at all and relying purely on invalidation code paths, so any missed invalidation (a direct database edit, a bug) caches a stale grant forever.
- Caching at too coarse a granularity (one blob per user including every permission) so a single permission change invalidates and rebuilds far more than necessary.
- Not handling cache unavailability gracefully — if Redis is down, permission checks should fail closed (deny, or fall back to the database) rather than silently granting access.
- Forgetting that role *membership* (which users have which roles) and role *permissions* (what a role can do) are different caches that need independent invalidation.

## Try It Yourself
Add a second cache layer for user-to-role membership (`roles:{user_id}`), and write the invalidation call needed when an admin removes a user from a role, making sure both the membership cache and the (unaffected) permission cache stay correctly scoped.

## Further Reading
- NIST, "Role Based Access Control" (the standard reference model for RBAC)
- Redis documentation, "Caching Patterns" (cache-aside, write-through, TTL strategies)
- OWASP, "Authorization Cheat Sheet"

## Key Takeaways
- Role-to-permission mappings are read far more often than they change, making them a strong caching candidate.
- Cache-aside (check cache, fall back to DB, populate cache) combined with explicit invalidation on writes prevents both staleness and unnecessary database load.
- A moderate TTL is a safety net for missed invalidations, not a substitute for invalidating on write.
- Cache failures in an authorization path should fail closed, not silently grant access.
