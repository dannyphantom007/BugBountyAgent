---
name: idor-bola
description: Analyze insecure direct object references and broken object-level authorization.
---

Focus on ownership and object-level access control.

Map:
- Object identifiers in paths, query parameters, JSON, GraphQL variables, and nested objects.
- Owner, creator, member, tenant, organization, and sharing relationships.
- Read, update, delete, export, download, and administrative actions.

Build a matrix across researcher-controlled accounts and roles:
- Own object versus another test account's object.
- Same tenant versus a separate authorized test tenant.
- Direct endpoint versus nested or indirect access.
- Object ID mutation versus parent/child ID consistency.

Check whether the server authorizes the requested action against the authenticated principal and object relationship. Do not assume unguessable IDs provide authorization. Distinguish BOLA from function-level authorization and ordinary enumeration. Never access real third-party records.
