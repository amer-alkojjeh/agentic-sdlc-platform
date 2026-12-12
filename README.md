# Agentic SDLC Platform

**Cloud-based Agentic AI engineering platform for tool-mediated software development.**

**Systems architect & engineer:** Amer Alkojjeh  
**Technologies:** Agentic AI · MCP · ChatGPT · OCI · Python · Linux · Podman · Git · CI/CD

A cloud-hosted development environment connecting a conversational AI assistant to explicitly permitted engineering operations through the **Model Context Protocol (MCP)**. The system combines controlled tool orchestration, isolated development jobs, a managed application runtime that persists across successive jobs, test execution, and restricted Git publication.

The architectural objective is **end-to-end software development lifecycle (SDLC) automation**—from requirements and design through implementation, validation, deployment workflows, and maintenance. End-to-end scope does not imply that fully autonomous unattended delivery has already been demonstrated.

> **Portfolio showcase:** This public repository contains sanitized design documentation, a reproducible demonstration script, and a technical case study. The privileged services, live configuration, authentication material, and infrastructure implementation are kept private.

## System architecture

```mermaid
flowchart TB
    H["Engineer / approval authority"] <--> A["ChatGPT<br/>Natural-language development interface"]
    A <--> M["MCP tool interface<br/>Scoped operations"]
    M --> C["Policy-enforcing control services"]
    C --> J["Isolated development jobs<br/>Source, dependencies, builds, tests"]
    C --> P["Managed application runtime<br/>Persists across successive jobs"]
    C --> G["Restricted Git publisher"]
    J --> E["Job results and test evidence"]
    P --> E
    E --> A
    G --> R["Approved repository / branch"]
    S["Protected infrastructure configuration"] -. "enforces boundaries" .-> C
```

The AI assistant operates through a defined, limited interface—not through unrestricted privileged VM access.

## Demonstrated components

Previously recorded acceptance checks covered MCP-based file operations, isolated Python/Java/Node.js development jobs, browser/GUI testing scenarios, persistent application execution across successive jobs, Git publishing restrictions, and successful connector operation after removal of temporary administrative SSH access.

These are scoped infrastructure and integration tests, **not** a claim that arbitrary applications can already complete an unattended production release.

## Documentation

- [Architecture and workflow](docs/architecture.md) — components, trust boundaries, sequence and design decisions.
- [Security model](docs/security.md) — privilege separation, isolation and protected publishing.
- [Engineering case study](docs/case-study.md) — motivation, design trade-offs, results and limitations.
- [Validation matrix](docs/validation.md) — demonstrated behavior versus work in progress.
- [Demo walkthrough](demo/README.md) — a repeatable, sanitized multi-step scenario and recording guidance.

## Engineering principles

**Least privilege:** The model may request operations, while a separate privileged service applies policy.  
**Isolation:** Development jobs run in bounded, disposable environments.  
**Continuity:** Long-running applications are explicitly managed independently of individual jobs.  
**Traceability:** Command outcomes, test failures and policy rejections are exposed through tool results.  
**Version control:** Publishing uses restricted, authorized repository and branch operations.  
**Human oversight:** Approval and protected operations remain separate from normal AI execution.

## Project scope

| Area | State |
|---|---|
| MCP-connected engineering operations | Demonstrated with acceptance fixtures |
| Bounded development/test execution | Demonstrated |
| Persistent application service between jobs | Demonstrated |
| Controlled Git publication and policy rejection | Demonstrated in scoped tests |
| Cross-language and GUI acceptance scenarios | Demonstrated in scoped tests |
| General end-to-end execution against arbitrary real projects | Not yet established |
| Autonomous production deployment and maintenance | Intended scope; not claimed as validated |

No privileged credentials, host endpoints, access keys, or internal policy-enforcement source code are published.

---

*This repository is a technical portfolio, not a public service endpoint.*
