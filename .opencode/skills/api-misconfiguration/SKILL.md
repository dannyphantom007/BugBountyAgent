---
name: api-misconfiguration
description: Analyze API security configuration and unintended exposure.
---

Review:
- CORS policy and credentialed cross-origin access.
- HTTP methods and content types.
- Debug and diagnostic endpoints.
- Error messages and stack traces.
- Cache behavior for authenticated responses.
- Versioning and deprecated endpoints.
- Rate and resource limits.
- Security headers where relevant.
- Unintended documentation or schema exposure.

Evaluate exploitability and impact in context. A missing header or verbose error alone is not automatically reportable. Do not probe internal infrastructure or cloud metadata without explicit program authorization.
