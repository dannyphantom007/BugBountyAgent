---
name: account-takeover
description: Analyze account takeover chains and their required conditions.
---

Model the full chain rather than labeling an isolated weakness as account takeover.

Inspect:
- Password reset and verification.
- OAuth/social account linking.
- Email or phone changes.
- Session and token invalidation.
- MFA enrollment and recovery.
- Invitation and organization membership flows.
- Cross-account identity binding.

For every chain record prerequisites, victim interaction if any, attacker-controlled input, security boundary crossed, and final demonstrated capability. Use only researcher-owned accounts. Do not claim ATO from a theoretical chain.
