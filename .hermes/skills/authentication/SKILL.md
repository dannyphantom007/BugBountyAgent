---
name: authentication
description: Analyze authentication flows and identity verification weaknesses.
---

Map registration, login, password reset, email/phone verification, MFA, account recovery, and identity linking.

Review:
- Identity binding and account enumeration signals.
- Verification state enforcement.
- Recovery token lifecycle and binding.
- MFA enforcement across alternate flows.
- Authentication rate controls and lockout behavior.
- Consistency across web and API flows.

Do not brute-force, spam users, or attempt credential stuffing. Use only accounts and addresses controlled by the researcher. Assess whether a weakness actually bypasses an authentication requirement.
