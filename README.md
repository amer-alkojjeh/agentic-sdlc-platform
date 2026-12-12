# Agentic SDLC Platform

**A cloud-based Agentic AI platform for end-to-end software development workflows.**

![Agentic AI](https://img.shields.io/badge/Agentic_AI-30343b?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-5865a7?style=flat-square) ![ChatGPT](https://img.shields.io/badge/ChatGPT-10a37f?style=flat-square) ![Oracle Cloud](https://img.shields.io/badge/OCI-f80000?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-343a40?style=flat-square) ![Podman](https://img.shields.io/badge/Podman-892ca0?style=flat-square) ![Git](https://img.shields.io/badge/Git-f05032?style=flat-square)

**Systems Architect & Engineer:** Amer Alkojjeh

The platform connects a conversational AI assistant to a controlled cloud development environment through the **Model Context Protocol (MCP)**. It combines scoped tool execution, isolated development jobs, a persistent application runtime, and policy-restricted Git operations.

The engineering objective is to support work across the **software development lifecycle (SDLC)**, from analysis and architecture to implementation, testing, release workflows, and maintenance. These are the platform's intended capabilities; the currently demonstrated acceptance scenarios are distinguished below from complete unattended delivery.

## System architecture

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#171717", "primaryTextColor": "#f5f5f5", "primaryBorderColor": "#c2c2c2", "lineColor": "#b2b2b2", "secondaryColor": "#171717", "tertiaryColor": "#111111"}}}%%
flowchart TB
    H["Engineer / approval authority"] <--> A["AI assistant<br/>Natural-language development"]
    A <--> M["MCP tool interface<br/>Scoped engineering operations"]
    M --> C["Policy-enforcing control services"]
    subgraph D["Bounded development environment"]
        direction LR
        J["Isolated development jobs<br/>Dependencies · Builds · Tests"]
        P["Managed application runtime<br/>Persists across successive jobs"]
        G["Restricted Git publisher<br/>Approved branches"]
    end
    C --> J
    C --> P
    C --> G
    J --> E["Validation feedback<br/>Results · Logs · Exit codes"]
    P --> E
    E --> A
    G --> R["Authorized Git repository"]
    S["Protected infrastructure policy"] -.-> C
```

The AI assistant **requests** operations; separately protected controls **enforce** authorization, execution limits, and publishing restrictions. Long-running applications are managed independently of short-lived development jobs.

## Capabilities

| Capability | Evidence level |
|---|---|
| MCP project discovery and file operations | ✓ Scoped acceptance |
| Isolated Python, Java/Maven, and Node.js jobs | ✓ Scoped acceptance |
| Browser and Linux GUI testing | ✓ Scoped acceptance |
| Persistent application service between jobs | ✓ Scoped acceptance |
| Authorized Git publishing and policy rejection | ✓ Scoped acceptance |
| General unattended real-project SDLC execution | ○ Not yet demonstrated |
| Production deployment and rollback | ○ Not yet demonstrated |

*✓ Previously reported integration/acceptance check · ○ Further verification required. The checks were recorded during December 2026 development sessions, not rerun by this portfolio repository.*

## Development workflow

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#171717", "primaryTextColor": "#f5f5f5", "primaryBorderColor": "#c2c2c2", "lineColor": "#b2b2b2", "secondaryColor": "#171717", "tertiaryColor": "#111111"}}}%%
flowchart LR
    A["Inspect"] --> B["Design"] --> C["Implement"] --> D["Build"]
    D --> E["Run"] --> F["Validate"]
    F --> G{"Accepted?"}
    G -- "Revise" --> C
    G -- "Approved" --> H["Publish"]
```

This workflow describes the platform's architectural scope. The intended feedback loop is broader than any single successful test run; full unattended operation remains a separate validation objective.

## Engineering principles

| Concern | Design approach |
|---|---|
| Least privilege | Purpose-built MCP tools and policy enforcement outside AI-writable code |
| Execution isolation | Rootless, bounded development environments |
| Runtime continuity | Managed application processes across successive jobs |
| Observability | Job output, failures, application status, and test evidence |
| Controlled delivery | Restricted Git publisher and branch-level safeguards |
| Human oversight | Explicit authorization for protected operations |

## Documentation

- [Architecture & workflow](docs/architecture.md) — components, execution sequence, and trade-offs.
- [Security & trust boundaries](docs/security.md) — privilege separation and policy controls.
- [Engineering case study](docs/case-study.md) — objectives, decisions, observed results, and remaining work.
- [Validation matrix](docs/validation.md) — reported checks versus open milestones.
- [Demonstration plan](demo/README.md) — a proposed recording script for a verifiable multi-step scenario.

## Public portfolio scope

This repository publishes a **sanitized engineering case study**, not a deployable copy of the privileged infrastructure. Credentials, endpoints, sensitive configuration, and protected implementation details are not public. General unattended SDLC completion and production deployment are **goals**, not claimed verified results.
