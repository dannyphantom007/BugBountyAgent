---
name: graphql
description: Analyze GraphQL schema, resolver authorization, and execution behavior.
---

Map endpoints, operations, types, fields, arguments, mutations, aliases, fragments, and batching behavior.

Review:
- Object-level authorization in resolvers.
- Field-level sensitive data exposure.
- Mutation authorization and ownership.
- Nested relationship access.
- Excessive data exposure and pagination limits.
- Introspection policy in context.
- Query complexity and resource controls.
- Differences between UI operations and API operations.

Do not use resource-exhaustion queries or high-volume batching. Introspection availability alone is not automatically a vulnerability.
