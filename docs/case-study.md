# Engineering case study: Agentic SDLC Platform

## Problem

Conversational AI can review code and suggest changes, but a useful development platform needs to perform engineering work in a real environment: inspect sources, manage dependencies, execute builds, run applications, capture errors, verify fixes and publish approved changes.

Granting the assistant administrator access to a cloud VM would make the workflow flexible but excessively risky. Requiring a separate human step for every build, run and test would eliminate much of the benefit of tool integration.

## Design objective

Engineer a cloud-hosted development environment that bridges conversational AI and repeatable software development operations through **Model Context Protocol (MCP)**, with persistent application state where needed and enforceable restrictions outside the assistant's control.

The long-term scope is the entire software development lifecycle. **AI-assisted execution across many stages is demonstrated in fixtures; general unattended end-to-end software delivery is not yet a validated result.**

## Engineering approach

**1. Split decision-making from authorization.** The assistant chooses among narrowly defined tools, while privileged services determine whether an action is permitted.

**2. Isolate development jobs.** Run commands in bounded, lower-privileged environments, so builds and dependency installations do not require unrestricted host access.

**3. Introduce persistent runtime management.** Maintain an application process across independently executed jobs, enabling test-and-fix loops without restarting the application for every operation.

**4. Separate development from Git publication.** A restricted publisher protects repository and branch policy; successful local tests do not automatically grant permission to publish.

**5. Validate both success and rejection paths.** Acceptance work included file operations, cross-language jobs, GUI fixtures, persistent services, Git policy checks and connector operation following administrative-access cleanup.

## Key trade-offs

| Decision | Advantage | Cost / limitation |
|---|---|---|
| Purpose-built MCP tools | Smaller, auditable attack surface | Additional service maintenance and integration work |
| Ephemeral development jobs | Isolation and reproducibility | State must be explicitly persisted where needed |
| Separate managed runtime | Enables iterative live-app workflows | Lifecycle, ownership and cleanup require supervision |
| Restricted Git publisher | Limits unintended publication | Some repository operations require separate authorization |
| Cloud execution | Decouples development from a local laptop | Cloud cost, quota, network and reliability concerns |

## Results and evidence

Scoped December 2026 acceptance scenarios demonstrated the operating principles of the platform:
- MCP-mediated access to approved project files.
- Python, Java/Maven and Node.js development/test job execution.
- Browser and Linux GUI testing fixtures.
- A managed application process remaining available between successive jobs.
- Approved Git publication and rejection of disallowed operations.
- Fresh connector acceptance following removal of temporary administrative SSH access.

These observations are from prior implementation and verification discussions; this portfolio does not substitute invented production telemetry or an unrecorded live benchmark.

## What remains

- Integrate the complete analysis → coding → build → test → review → publish workflow on an approved real repository.
- Establish repeatable evaluation metrics for success, cost, duration and failure recovery.
- Integrate and validate deployment strategies and rollback.
- Test authorization and workload boundaries under adversarial conditions.
- Capture a sanitized video of a fresh end-to-end multi-step run and attach the corresponding evidence.

## Relevance

The project connects **agentic AI integration**, **cloud systems engineering**, **secure tool orchestration**, **workflow automation**, **application lifecycle management**, **software architecture**, and **quality engineering**. It does not claim expertise in model training or a production AWS Bedrock deployment.
