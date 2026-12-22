---
name: jwt
description: Analyze JSON Web Token validation and lifecycle.
---

Identify token type, issuer, audience, subject, expiry, not-before, key ID, algorithm, and signing-key source.

Review:
- Algorithm and key-type enforcement.
- Signature verification.
- Issuer and audience validation.
- Expiration and clock handling.
- Key rotation and key selection.
- Token type confusion and access/refresh token separation.
- Sensitive claims and authorization decisions.

Decoding a JWT is not proof of a vulnerability. Do not claim forgery unless signature validation failure is demonstrated safely with authorized test tokens. Never publish live tokens.
