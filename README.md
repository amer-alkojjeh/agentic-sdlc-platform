# Agentic SDLC Platform

**A cloud-based Agentic AI platform for end-to-end software development workflows.**

![Agentic AI](https://img.shields.io/badge/Agentic%20AI-30343B) ![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?logo=openai&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-5865A7) ![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-OCI-F80000?logo=oracle&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04.5%20LTS-E95420?logo=ubuntu&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-3.4.4-892CA0?logo=podman&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white) ![Git](https://img.shields.io/badge/Git-2.34.1-F05032?logo=git&logoColor=white)

**Systems Architect & Engineer:** Amer Alkojjeh

The platform connects a conversational AI assistant to a controlled cloud development environment through the **Model Context Protocol (MCP)**. It combines scoped tool execution, isolated development jobs, a persistent application runtime, and policy-restricted Git operations.

The engineering objective is to support work across the **software development lifecycle (SDLC)**, from analysis and architecture to implementation, testing, release workflows, and maintenance. These are the platform's intended capabilities; the currently demonstrated acceptance scenarios are distinguished below from complete unattended delivery.

## System architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/system-architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/system-architecture-light.png">
  <img alt="Agentic SDLC system architecture" src="docs/assets/system-architecture-light.png" width="700">
</picture>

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

- [Architecture](docs/architecture.md) — components, responsibilities, and engineering trade-offs.
- [Security architecture](docs/security.md) — trust boundaries, privilege separation, and policy controls.
- [Engineering case study](docs/case-study.md) — objectives, decisions, observed results, and remaining work.
- [Validation matrix](docs/validation.md) — reported checks versus open milestones.
- [Demonstration plan](demo/README.md) — a proposed recording script for a verifiable multi-step scenario.

## Public portfolio scope

This repository publishes a **sanitized engineering case study**, not a deployable copy of the privileged infrastructure. Credentials, endpoints, sensitive configuration, and protected implementation details are not public. General unattended SDLC completion and production deployment are **goals**, not claimed verified results.
