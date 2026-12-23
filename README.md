# BugBountyAgent

### AI-Assisted Framework for Web & API Security Research

BugBountyAgent is an AI-assisted security research framework designed to support structured vulnerability research, hypothesis-driven testing, and manual security validation.

It combines specialized security skills, research prompts, and reusable documentation templates to help security researchers organize and conduct web application and API security assessments.

**Project Status:** Early Development  
**Focus:** Web Application Security · API Security · Bug Bounty Research

![License](https://img.shields.io/github/license/dannyphantom007/BugBountyAgent)
![Documentation](https://img.shields.io/badge/Documentation-Available-blue)
![Architecture](https://img.shields.io/badge/Architecture-Documented-purple)
![Status](https://img.shields.io/badge/Status-Early%20Development-orange)


---

## Overview

BugBountyAgent aims to improve the security research workflow by combining AI-assisted analysis with researcher-led testing and validation.

Instead of relying solely on automated vulnerability scanners, the framework encourages a structured approach:

- Understand application functionality and trust boundaries.
- Identify potential attack surfaces.
- Develop and prioritize vulnerability hypotheses.
- Design targeted manual test scenarios.
- Validate security weaknesses using reproducible evidence.
- Document findings with clear technical impact.

The researcher remains responsible for testing decisions, execution, and vulnerability validation.

## Architecture

![BugBountyAgent Architecture](docs/images/architecture.png)

BugBountyAgent follows a human-in-the-loop workflow:

1. **OpenCode:** Explores the target application and generates HTTP traffic.
2. **Hermes Agent:** Analyzes collected traffic and generates prioritized vulnerability hypotheses.
3. **Security Researcher:** Performs manual testing and validates potential vulnerabilities.
4. **Validated Findings:** Produces reproducible evidence and technical security reports.

For a detailed explanation, see [Architecture Documentation](docs/architecture.md).

## Documentation

| Document | Description |
|---|---|
| [Architecture](docs/architecture.md) | System architecture, components, and their responsibilities. |
| [Research Workflow](docs/workflow.md) | Step-by-step security research workflow, from exploration to manual validation. |


## Key Features

### Specialized Security Skills

A collection of reusable security research skills covering:

- Authentication and Session Security
- Authorization and Access Control
- IDOR / BOLA
- JWT Security
- OAuth 2.0 / OpenID Connect
- GraphQL Security
- Cross-Site Scripting (XSS)
- Business Logic Vulnerabilities
- API Misconfiguration
- Race Conditions
- Account Takeover
- Vulnerability Reporting and Validation

### AI-Assisted Research Prompts

Dedicated prompts designed to support:

- Vulnerability hypothesis generation.
- Structured security research.
- Deep site exploration workflows.
- Research continuity across testing sessions.

### Reusable Documentation Templates

Structured Markdown templates for:

- Vulnerability hypotheses.
- Endpoint documentation.
- Test sessions.
- Security findings.
- Research checkpoints.

### Human-in-the-Loop Workflow

BugBountyAgent is designed around researcher supervision.

AI-assisted analysis helps organize research and identify potential testing directions, while manual verification determines whether a vulnerability actually exists.

---

## Architecture

The framework uses two primary AI-assisted components:

| Component | Responsibility |
|---|---|
| Hermes Agent | Security research analysis, hypothesis development, and structured research workflows |
| OpenCode | Development and execution of supported research workflows through configured skills and prompts |

Burp Suite can be used by the researcher for HTTP traffic inspection, request manipulation, and manual security testing.

The framework does not treat AI-generated hypotheses as confirmed vulnerabilities.

---

## Security Research Workflow

1. **Reconnaissance:** Understand the target application's functionality and exposed attack surface.
2. **Traffic Analysis:** Examine HTTP requests, API endpoints, and application behavior.
3. **Hypothesis Development:** Identify potential security weaknesses and define test scenarios.
4. **Prioritization:** Focus on high-value authentication, authorization, and business-logic issues.
5. **Manual Validation:** Test hypotheses under researcher supervision.
6. **Evidence Collection:** Record reproducible requests, responses, and security impact.
7. **Reporting:** Document validated findings using structured templates.

---

## Repository Structure

```text
BugBountyAgent/
├── .hermes/
│   └── skills/
├── .opencode/
│   ├── opencode.json
│   └── skills/
├── prompts/
├── templates/
├── .gitignore
└── README.md
```

- `.hermes/skills/` — Reusable security research skills for Hermes Agent.
- `.opencode/skills/` — Corresponding security skills for OpenCode.
- `.opencode/opencode.json` — OpenCode project configuration.
- `prompts/` — Specialized research and exploration prompts.
- `templates/` — Structured Markdown documentation templates.

---

## Requirements

The framework is intended to be used with:

- Hermes Agent.
- OpenCode.
- Burp Suite for manual HTTP traffic analysis and testing.
- A Linux environment or another compatible development environment.

Individual component requirements may vary depending on the selected workflow and configuration.

---

## Intended Use

BugBountyAgent is intended for authorized security research, including:

- Bug bounty programs.
- Vulnerability Disclosure Programs (VDPs).
- Authorized web application security assessments.
- API security testing in permitted environments.

Always follow the target program's scope, rules, and testing restrictions.

---

## Limitations

- AI-generated hypotheses are not proof of vulnerabilities.
- Manual verification is required before reporting security findings.
- The framework does not guarantee vulnerability discovery.
- Results depend on the quality of application traffic, research context, and testing methodology.
- It is not intended to replace professional security judgment.

---

## Project Goals

- Improve structured vulnerability research.
- Develop reusable AI-assisted security workflows.
- Encourage hypothesis-driven manual testing.
- Improve the quality and reproducibility of vulnerability reports.
- Support web application and API security researchers.

---

## Author

**Mohamed Gamal**

Independent Security Researcher | Web & API Security

- GitHub: [@dannyphantom007](https://github.com/dannyphantom007)

---

*Built to support security researchers, not replace them.*
