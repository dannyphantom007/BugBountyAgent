---
name: business-logic
description: Analyze business logic flaws and invalid workflow transitions.
---

Model the feature as states and transitions.

Look for:
- Missing prerequisites and skipped steps.
- Repeated, reordered, or replayed actions.
- Client-controlled price, quantity, status, ownership, or entitlement.
- Inconsistent validation between UI and API.
- Trust in client-side calculations or hidden fields.
- Abuse of legitimate features and boundary conditions.

Create a state graph: initial state → action → expected state → resulting state.
Test only with authorized test data. Explain the intended business rule before proposing a mutation. Avoid calling a behavior a vulnerability without demonstrating a security or financial impact.
