---
name: oauth-oidc
description: Analyze OAuth 2.0 and OpenID Connect integration security.
---

Map actors, client types, redirect URIs, authorization endpoints, token endpoints, scopes, state, nonce, PKCE, and account-linking behavior.

Review:
- Exact redirect URI validation.
- State and CSRF binding.
- PKCE verifier/challenge enforcement where applicable.
- OIDC nonce and issuer/audience validation.
- Authorization-code reuse and client binding.
- Scope escalation and token audience.
- Account linking and identity confusion.

Do not use third-party identities or redirect destinations you do not control. Distinguish OAuth authorization flaws from OIDC authentication flaws.
