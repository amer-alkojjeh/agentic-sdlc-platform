# Agentic SDLC Platform

**A cloud-based Agentic AI platform for end-to-end software development workflows.**

![Agentic AI](https://img.shields.io/badge/Agentic_AI-30343b?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-5865a7?style=flat-square) ![ChatGPT](https://img.shields.io/badge/ChatGPT-10a37f?style=flat-square) ![Oracle Cloud](https://img.shields.io/badge/OCI-f80000?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square) ![Linux](https://img.shields.io/badge/Linux-343a40?style=flat-square) ![Podman](https://img.shields.io/badge/Podman-892ca0?style=flat-square) ![Git](https://img.shields.io/badge/Git-f05032?style=flat-square)

**Systems Architect & Engineer:** Amer Alkojjeh

The platform connects a conversational AI assistant to a controlled cloud development environment through the **Model Context Protocol (MCP)**. It combines scoped tool execution, isolated development jobs, a persistent application runtime, and policy-restricted Git operations.

The engineering objective is to support work across the **software development lifecycle (SDLC)**, from analysis and architecture to implementation, testing, release workflows, and maintenance. These are the platform's intended capabilities; the currently demonstrated acceptance scenarios are distinguished below from complete unattended delivery.

## System architecture

<table width="100%"><tr><td align="center">
<img src="https://api.iconify.design/lucide:bot.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>ChatGPT — Natural Language Interface</strong><br>
<sub>Requirements · Architecture · Development · Maintenance</sub>
</td></tr></table>

<p align="center">↓</p>

<table width="100%"><tr><td align="center">
<img src="https://api.iconify.design/lucide:network.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Secure MCP Integration</strong><br>
<sub>Controlled tools · Permission boundaries · Job orchestration</sub>
</td></tr></table>

<p align="center">↓</p>

<table width="100%">
<thead><tr><th align="center" colspan="2"><img src="https://api.iconify.design/lucide:cloud.svg?color=%23737373" width="24" height="24" alt=""><br>Oracle Cloud Infrastructure</th></tr></thead>
<tbody>
<tr>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:code-2.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Source Code</strong><br>
<sub>Inspect &amp; modify</sub>
</td>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:package.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Build &amp; Dependencies</strong><br>
<sub>Isolated execution</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:server.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Application Runtime</strong><br>
<sub>Persistent services</sub>
</td>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:check-circle.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Quality Assurance</strong><br>
<sub>Tests &amp; GUI validation</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:git-branch.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Git Integration</strong><br>
<sub>Controlled publishing</sub>
</td>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:shield-check.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Security</strong><br>
<sub>Restricted access</sub>
</td>
</tr>
</tbody></table>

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
