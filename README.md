<h1 align="center">Agentic SDLC Platform</h1>

<p align="center">
  <strong>Cloud-based AI engineering through secure, policy-controlled MCP integration.</strong>
</p>

<p align="center">
  <a href="#technology-stack">Technology Stack</a> ·
  <a href="#system-architecture">Architecture</a> ·
  <a href="#core-capabilities">Capabilities</a> ·
  <a href="#engineering-highlights">Engineering Highlights</a> ·
  <a href="#validation--evidence">Validation</a> ·
  <a href="#documentation">Documentation</a>
</p>

The platform connects conversational AI to a controlled cloud development environment through the **Model Context Protocol (MCP)**. It supports scoped source-code operations, isolated development jobs, a separately managed application runtime, and policy-restricted Git publishing. The goal is to support software engineering across the SDLC without granting the assistant unrestricted infrastructure access.

## Technology stack

| Area | Technologies |
| --- | --- |
| AI interface & protocol | ![Agentic AI](https://img.shields.io/badge/Agentic%20AI-30343B) ![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?logo=openai&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-5865A7) |
| Cloud & isolation | ![Oracle Cloud](https://img.shields.io/badge/Oracle%20Cloud-OCI-F80000?logo=oracle&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04.5%20LTS-E95420?logo=ubuntu&logoColor=white) ![Podman](https://img.shields.io/badge/Podman-3.4.4-892CA0?logo=podman&logoColor=white) |
| Exercised development runtimes | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-21-007396?logo=openjdk&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) |
| Potential toolchain / ecosystem extensions — **not yet validated** | ![C# / .NET](https://img.shields.io/badge/C%23%20%2F%20.NET-512BD4?logo=dotnet&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?logo=cplusplus&logoColor=white) ![SAP / ABAP](https://img.shields.io/badge/SAP%20%2F%20ABAP-0FAAFF?logo=sap&logoColor=white) |
| Testing & version control | ![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white) ![Git](https://img.shields.io/badge/Git-2.34.1-F05032?logo=git&logoColor=white) |

*Versions appear only where established in the platform's previously recorded deployment inventory. C#/.NET, C++, and SAP/ABAP are examples of possible extensions—not claims of installed runtimes, configured SAP connectivity, or tested execution.*

## System architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/system-architecture-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/system-architecture-light.png">
  <img alt="Agentic SDLC system architecture" src="docs/assets/system-architecture-light.png" width="700">
</picture>

The assistant **requests** operations through MCP; independently protected services **enforce** authorization, execution limits, and publishing restrictions. Short-lived development jobs are separated from application services that can persist across successive jobs.

## Core capabilities

| Capability | Reported evidence |
| --- | --- |
| Scoped MCP project discovery, inspection, and file operations | Acceptance scenario |
| Isolated Python, Java/Maven, and Node.js execution | Acceptance scenario |
| Browser-based and Linux desktop GUI testing | Acceptance scenario |
| Managed application runtime across independent jobs | Acceptance scenario |
| Restricted Git publication and rejection of disallowed operations | Acceptance scenario |

These are **previously reported scoped checks**, not proof of general unattended delivery of arbitrary software. See the [validation matrix](docs/validation.md) for precise limitations.

## Engineering highlights

| Design decision | Engineering significance |
| --- | --- |
| **Separate AI intent from authorization** | Protected control services enforce policy independently of AI-modifiable project files. |
| **Separate jobs from persistent services** | Builds and tests run in bounded jobs while an application can remain available for subsequent tests. |
| **Isolate execution and publication** | Project modification does not implicitly grant permission to publish to arbitrary Git repositories or branches. |
| **Return inspectable execution feedback** | Job status, errors, test results, and policy rejections support evidence-based iteration. |

Technical responsibilities and trade-offs are detailed in the [architecture documentation](docs/architecture.md) and [engineering case study](docs/case-study.md).

## Validation & evidence

The December 2026 implementation sessions recorded acceptance scenarios using disposable fixtures, including language-runtime jobs, browser and GUI interaction, managed services, and Git policy checks.

| Previously reported | Not yet established |
| --- | --- |
| Scoped tool access and isolated job execution | General unattended end-to-end software delivery |
| Persistent service interaction and test feedback | Production deployment and rollback |
| Authorized Git operations and policy rejection | Independently reproducible public end-to-end benchmark |

**Evidence boundary:** The reported checks were not independently rerun by this portfolio repository. No CI/build-passing badge is shown because this repository does not run its own validation workflow. Details: [Validation matrix](docs/validation.md).

## Documentation

| Engineering | Verification & scope |
| --- | --- |
| [Architecture](docs/architecture.md) — components and design choices | [Validation matrix](docs/validation.md) — acceptance results and open milestones |
| [Security architecture](docs/security.md) — trust boundaries and controls | [Demonstration plan](demo/README.md) — proposed reproducible scenario |
| [Engineering case study](docs/case-study.md) — trade-offs and engineering results | [Scope and limitations](#scope-and-limitations) — public portfolio boundaries |

## Scope and limitations

This public repository is a **sanitized engineering case study**, not a deployable copy of the privileged cloud infrastructure. It intentionally excludes credentials, private endpoints, privileged enforcement implementation, and sensitive configuration. Comprehensive autonomous SDLC execution and production-ready deployment remain **objectives rather than verified outcomes**.
