---
name: race-conditions
description: Analyze concurrency and time-of-check/time-of-use flaws.
---

Identify operations where concurrent state changes may violate an invariant:
- One-time actions and redemption.
- Balance, quota, inventory, and limits.
- Invitations and role changes.
- Coupon or credit usage.
- Duplicate creation or state transitions.

Define the invariant and expected atomic behavior first. Propose a low-impact, bounded test using researcher-owned resources. Do not execute concurrent requests without explicit approval. Record request ordering, timing, state before/after, and repeatability. A timing anomaly alone is not proof.
