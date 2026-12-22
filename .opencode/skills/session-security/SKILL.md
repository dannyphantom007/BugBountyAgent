---
name: session-security
description: Analyze session creation, rotation, storage, and invalidation.
---

Map session cookies, bearer tokens, refresh tokens, device sessions, and logout behavior.

Review:
- Secure cookie attributes and scope.
- Session rotation after login and privilege changes.
- Logout and server-side invalidation.
- Password reset and account recovery effects.
- Concurrent sessions and device revocation.
- Idle and absolute expiration.
- CSRF protections for cookie-authenticated actions.
- Session fixation and token binding.

Do not expose or store live session secrets. Cookie attributes alone do not establish session hijacking. Demonstrate the security impact using controlled accounts.
