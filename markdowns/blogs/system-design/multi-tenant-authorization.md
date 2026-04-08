---
title: "Multi-Tenant Authorization"
parent: "System Design"
grand_parent: "Blog"
nav_order: 12
---

# Multi-Tenant Authorization

## Learning Objectives
- Design an authorization model where a user's role can differ per tenant
- Avoid the common mistake of storing a single global role per user
- Implement a permission check that correctly scopes to the current tenant context

## Why This Matters
A project management tool used by many organizations will inevitably have users who
belong to more than one workspace — a contractor who is an admin in one client's
workspace and merely a viewer in another. If the system models "role" as a single
attribute on the user record, it cannot represent this: the user is either an admin
everywhere or nowhere. Getting multi-tenant authorization right means scoping every
role and permission check to a specific tenant, never to the user in isolation.

## The Concept
The foundational fix is structural: **role is not a property of a user; it's a property
of a (user, tenant) pair.** This is usually modeled as a membership table — often called
`workspace_members` or `tenant_memberships` — with columns for `user_id`, `tenant_id`,
and `role`, rather than a `role` column on the `users` table itself.

From there, authorization checks always take three inputs, never two: *who* is asking,
*what* tenant they're asking about, and *what* action they want to perform. A check like
"can this user delete this project?" must first resolve the user's role in the
project's tenant before answering the permission question — skipping tenant-scoping is
the most common way multi-tenant systems leak data or permissions across boundaries.

Common refinements on the base membership model:
- **Role hierarchies** (owner > admin > member > viewer), so checks can use "at least
  this role" rather than enumerating every role explicitly.
- **Resource-level overrides** — a workspace viewer explicitly granted edit access to
  one specific project within it.
- **Explicit, unambiguous tenant context per request** — derived from a URL path,
  subdomain, or resource lookup, never inferred from "whatever tenant this user
  happened to touch last."

## Diagram
```mermaid
erDiagram
    USERS ||--o{ MEMBERSHIPS : has
    TENANTS ||--o{ MEMBERSHIPS : has
    MEMBERSHIPS {
        string user_id
        string tenant_id
        string role
    }
    USERS {
        string id
        string email
    }
    TENANTS {
        string id
        string name
    }
```

```mermaid
flowchart TD
    A["Request: user X wants to delete project P in tenant T"] --> B["Look up membership: (X, T)"]
    B --> C{Membership exists?}
    C -- no --> D[Deny: not a member of this tenant]
    C -- yes --> E{Role >= required role for 'delete_project'?}
    E -- no --> F[Deny: insufficient role]
    E -- yes --> G[Allow]
```

## Code Example
```python
# multi_tenant_auth.py
from enum import IntEnum
from dataclasses import dataclass


class Role(IntEnum):
    """Ordered so role comparisons ('at least this role') are simple integer checks."""
    VIEWER = 1
    MEMBER = 2
    ADMIN = 3
    OWNER = 4


@dataclass
class Membership:
    user_id: str
    tenant_id: str
    role: Role


class MembershipRepository:
    def __init__(self):
        # (user_id, tenant_id) -> Membership. A real table, not a dict, but
        # the same lookup shape.
        self._memberships: dict[tuple[str, str], Membership] = {}

    def add(self, membership: Membership) -> None:
        self._memberships[(membership.user_id, membership.tenant_id)] = membership

    def get(self, user_id: str, tenant_id: str) -> Membership | None:
        return self._memberships.get((user_id, tenant_id))


class NotAMemberError(Exception):
    pass


class InsufficientRoleError(Exception):
    pass


def require_role(
    repo: MembershipRepository, user_id: str, tenant_id: str, minimum_role: Role
) -> Membership:
    """Core check: always takes user, tenant, AND required role. No valid
    call site omits tenant_id."""
    membership = repo.get(user_id, tenant_id)
    if membership is None:
        raise NotAMemberError(f"user {user_id} is not a member of tenant {tenant_id}")
    if membership.role < minimum_role:
        raise InsufficientRoleError(
            f"role {membership.role.name} is below required {minimum_role.name}"
        )
    return membership


def delete_project(repo: MembershipRepository, user_id: str, tenant_id: str, project_id: str) -> None:
    # tenant_id must come from the project's own record, never a client-supplied
    # field the caller could tamper with.
    require_role(repo, user_id, tenant_id, minimum_role=Role.ADMIN)
    # ... proceed with deletion


# Usage: the same user, two different roles, in two different tenants.
repo = MembershipRepository()
repo.add(Membership(user_id="u-1", tenant_id="tenant-acme", role=Role.ADMIN))
repo.add(Membership(user_id="u-1", tenant_id="tenant-globex", role=Role.VIEWER))

delete_project(repo, "u-1", "tenant-acme", "proj-1")      # succeeds
delete_project(repo, "u-1", "tenant-globex", "proj-2")    # raises InsufficientRoleError
```

## Common Pitfalls
- **A single `role` column on the users table**: makes per-tenant roles structurally
  impossible; fix it with a membership table keyed on (user, tenant).
- **Deriving tenant context from unverified client input**: trusting a client-sent
  `tenant_id` instead of resolving it from the resource acted on lets a buggy or
  malicious client claim membership it doesn't have.
- **Caching role checks across tenant switches**: caching "this user is an admin"
  without qualifying the tenant leaks elevated permissions elsewhere.
- **Forgetting resource-level overrides**: retrofitting per-project exceptions onto a
  workspace-only role model is a much bigger migration than designing for it up front.

## Try It Yourself
Model a `Membership` table with three roles (viewer, editor, owner). Write a
`can_edit(user_id, tenant_id)` function, give one user different roles in two tenants,
and confirm the function's answer depends on which tenant is passed in.

## Further Reading
- Auth0/Okta documentation on multi-tenancy and role-based access control (RBAC)
- NIST RBAC standard documentation for the formal model behind role hierarchies
- AWS Well-Architected guidance on multi-tenant identity and access patterns

## Key Takeaways
- Model role as a property of a (user, tenant) pair, never a single user attribute.
- Every authorization check needs three inputs: the user, the tenant, and the required
  permission or role.
- Derive tenant context from the resource being acted on, not client-supplied fields.
- Design for resource-level overrides early if you might need them — retrofitting
  later is expensive.
