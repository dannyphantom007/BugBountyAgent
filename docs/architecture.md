# BugBountyAgent Architecture

## Overview

BugBountyAgent is a human-in-the-loop security research framework
that combines AI-assisted website exploration, HTTP traffic analysis,
vulnerability hypothesis generation, and manual security validation.

The workflow is designed around three main stages:

1. OpenCode — Deep site exploration and HTTP traffic generation.
2. Hermes Agent — Traffic analysis and vulnerability hypothesis generation.
3. Security Researcher — Manual testing and validation.

The final output is a set of validated security findings supported
by reproducible evidence.

## High-Level Architecture

```mermaid
flowchart TB
    O["1. OpenCode<br/>Deep Site Exploration<br/>Navigation · Feature Discovery<br/>User Interaction · HTTP Traffic Generation"]

    B["Burp Suite Proxy<br/>HTTP Traffic Collection<br/>(When correctly configured)"]

    H["2. Hermes Agent<br/>Traffic Analysis<br/>Endpoint & Parameter Analysis<br/>Trust Boundary Identification<br/>Vulnerability Hypothesis Generation"]

    P["Prioritized Hypotheses<br/>Test Scenarios · Testing Instructions"]

    R["3. Security Researcher<br/>Manual Testing & Validation<br/>Burp Repeater · Evidence Collection"]

    F["Validated Security Findings<br/>Reproduction Steps · Impact<br/>Technical Security Reports"]

    subgraph SHARED["Shared Research Resources"]
        S["Security Skills"]
        PR["Research Prompts"]
        T["Documentation Templates"]
    end

    O --> B
    B --> H
    H --> P
    P --> R
    R --> F

    S -.-> O
    S -.-> H
    PR -.-> O
    PR -.-> H
    T -.-> H
    T -.-> R

    R -.->|Further exploration feedback| O

## 1. OpenCode — Deep Site Exploration

OpenCode explores the target application and generates HTTP traffic
through browser-based interactions.

Responsibilities:

- Navigate application pages and workflows.
- Discover application features and functionality.
- Interact with user-facing components.
- Explore authorized authenticated areas.
- Generate HTTP requests through application interactions.
- Organize exploration output for subsequent analysis.

### Traffic Collection

Burp Suite Proxy can capture HTTP traffic generated during exploration
when the browser and proxy are correctly configured.

Traffic visibility must be verified in Burp Suite before assuming
that requests have been captured.

OpenCode is responsible for exploration and traffic generation,
not final vulnerability validation.

## 2. Hermes Agent — Traffic Analysis & Hypothesis Generation

Hermes Agent analyzes collected HTTP traffic and exploration context
to identify potentially interesting security behaviors.

Responsibilities:

- Review HTTP requests and responses.
- Identify endpoints, parameters, and application behavior.
- Examine authentication and authorization boundaries.
- Identify sensitive operations and trust boundaries.
- Generate vulnerability hypotheses.
- Prioritize hypotheses by potential impact and testing value.
- Provide structured manual testing scenarios.

A generated hypothesis is not a confirmed vulnerability.

## 3. Security Researcher — Manual Testing & Validation

The security researcher reviews Hermes hypotheses and performs
controlled manual security testing.

Responsibilities:

- Review proposed test scenarios.
- Reproduce relevant requests in Burp Suite.
- Modify requests to test security assumptions.
- Compare expected and observed application behavior.
- Collect reproducible evidence.
- Confirm security impact.
- Reject false positives and unsupported hypotheses.

The researcher remains responsible for final security determinations.

## 4. Validated Security Findings

Only manually validated issues should be treated as confirmed findings.

A validated finding should contain:

- A clear vulnerability description.
- The affected endpoint or functionality.
- Reproduction steps.
- Supporting HTTP evidence or other relevant proof.
- Demonstrated security impact.
- Suggested remediation where applicable.

## Shared Research Resources

Reusable resources support the OpenCode and Hermes stages and
standardize research output.

| Resource | Purpose |
|---|---|
| Security Skills | Vulnerability-specific knowledge and testing guidance. |
| Research Prompts | Reusable instructions for exploration and traffic analysis. |
| Documentation Templates | Consistent formats for hypotheses, endpoints, sessions, and findings. |

## Human-in-the-Loop Design

BugBountyAgent assists security researchers rather than replacing
manual security testing.

AI-assisted exploration and analysis help organize research and
identify promising testing opportunities. The researcher performs
the validation and determines whether a vulnerability exists.

## Scope and Authorization

All testing must be performed against applications and environments
for which the researcher has explicit authorization.

Testing must remain within the applicable program scope and rules.

## Design Principles

- Human-controlled vulnerability validation.
- Structured and prioritized research.
- Reusable security knowledge.
- Evidence-based reporting.
- Clear separation between hypotheses and confirmed findings.
- No assumption that generated traffic or AI analysis proves a vulnerability.
