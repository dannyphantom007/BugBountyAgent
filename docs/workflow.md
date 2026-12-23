# BugBountyAgent — Research Workflow

## Overview

This document describes the practical security research workflow used by BugBountyAgent.

The framework follows a human-in-the-loop approach in which OpenCode explores the target application, Hermes Agent analyzes the collected traffic and generates vulnerability hypotheses, and the security researcher manually validates potential findings.

## Phase 1 — Target Preparation

Before starting exploration:

- Identify the authorized target and its scope.
- Review the program rules and restrictions.
- Prepare the required test accounts and roles.
- Identify relevant application features and user workflows.
- Configure the required browser and testing tools.
- Ensure that Burp Suite Proxy is correctly configured if traffic capture is required.

All testing must remain within the authorized scope.

## Phase 2 — Deep Site Exploration (OpenCode)

OpenCode performs browser-based exploration to discover application functionality and generate HTTP traffic.

Typical activities:

- Navigate application pages.
- Discover application features.
- Explore user workflows.
- Inspect authenticated functionality.
- Interact with application components.
- Generate HTTP requests through normal application interactions.

### Exploration Output

The exploration stage produces:

- Discovered application functionality.
- Relevant user workflows.
- HTTP traffic for subsequent analysis.
- Exploration notes and supporting context.

### Traffic Verification

When Burp Suite Proxy is used, verify that generated requests appear in Burp HTTP history.

Do not assume traffic has been captured without checking.

Exploration should be performed in manageable chunks, allowing the researcher to review captured traffic before continuing.

## Phase 3 — Traffic Analysis (Hermes Agent)

Hermes Agent reviews the available HTTP traffic and exploration context.

Analysis activities:

- Identify endpoints and HTTP methods.
- Examine request parameters and response behavior.
- Identify authentication and authorization boundaries.
- Examine session-related behavior.
- Identify sensitive operations and application trust boundaries.
- Detect potentially interesting security patterns.

### Vulnerability Hypotheses

Hermes generates structured hypotheses based on observed behavior.

Each hypothesis should include:

- Hypothesis title and vulnerability category.
- Relevant endpoint and functionality.
- Supporting traffic references.
- Security rationale.
- Preconditions and required accounts or roles.
- Expected secure behavior.
- Proposed manual test scenarios.
- Expected evidence.
- Stop conditions.
- Priority and testing rationale.

Hypotheses must remain distinguishable from confirmed findings.

## Phase 4 — Prioritization

Prioritize hypotheses according to potential security impact, evidence quality, and testing value.

Suggested priority categories:

| Priority | Description |
|---|---|
| Critical | Strong indication of severe security impact. |
| High | Potentially significant authentication, authorization, or data exposure issue. |
| Medium | Meaningful security weakness requiring further validation. |
| Low | Limited impact or lower-confidence behavior. |

High-value authorization and access-control hypotheses should receive attention when supported by the available evidence.

Only one hypothesis should be actively tested at a time to keep validation focused and traceable.

## Phase 5 — Manual Security Validation

The security researcher reviews the proposed scenarios and performs controlled tests using Burp Suite.

Typical activities:

- Locate the original request in Burp HTTP history.
- Send the request to Repeater.
- Record the original baseline without modifications.
- Identify relevant parameters, headers, cookies, and identifiers.
- Apply controlled request mutations.
- Compare responses and application behavior.
- Verify whether the observed behavior violates a security boundary.
- Collect reproducible evidence.

### Validation Principles

- Preserve the original request as a baseline.
- Change one relevant variable at a time where practical.
- Avoid destructive operations.
- Do not access other users' data without explicit authorization.
- Stop when testing reaches program restrictions or unexpected impact.
- Reject hypotheses that cannot be supported by reproducible evidence.

## Phase 6 — Finding Documentation

A hypothesis becomes a confirmed finding only after manual validation.

Document validated findings using the project's finding template.

A finding should include:

- Title and severity.
- Affected endpoint or functionality.
- Vulnerability description.
- Preconditions.
- Reproduction steps.
- Supporting evidence.
- Demonstrated impact.
- Remediation recommendations.

False positives and unconfirmed hypotheses must not be presented as verified vulnerabilities.

## Phase 7 — Iterative Exploration

When manual testing reveals missing application context or additional functionality worth investigating, the researcher can provide feedback for another OpenCode exploration cycle.

The resulting traffic can then be reviewed by Hermes Agent.

This feedback loop supports iterative research without changing the primary workflow.

## Workflow Summary

```text
Target Preparation
       |
       v
OpenCode
Deep Site Exploration
       |
       v
HTTP Traffic Collection
       |
       v
Hermes Agent
Traffic Analysis
       |
       v
Prioritized Vulnerability Hypotheses
       |
       v
Security Researcher
Manual Testing & Validation
       |
       v
Validated Security Findings
       |
       v
Technical Documentation
```

## Important Limitations

- AI-generated hypotheses are not confirmed vulnerabilities.
- Traffic capture depends on correct proxy configuration.
- Manual validation remains the responsibility of the researcher.
- The framework does not guarantee vulnerability discovery.
- All testing requires explicit authorization.
