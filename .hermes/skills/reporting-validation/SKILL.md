---
name: reporting-validation
description: Validate findings, reject false positives, and prepare clear reports.
---

Before accepting a finding:
1. Reproduce it with a controlled test account.
2. Confirm scope and program policy.
3. Establish the expected security behavior.
4. Demonstrate the actual violation.
5. Identify attacker prerequisites and realistic impact.
6. Check whether the behavior is intended or already documented.
7. Remove secrets and unrelated personal data from evidence.

Report structure:
- Title
- Summary
- Affected asset and endpoint
- Preconditions
- Steps to reproduce
- Expected result
- Actual result
- Security impact
- Evidence
- Suggested remediation

Never invent severity, impact, or reproduction steps. Separate confirmed facts from assumptions. Prefer a minimal, deterministic PoC. Record rejected findings and the reason they were rejected.
