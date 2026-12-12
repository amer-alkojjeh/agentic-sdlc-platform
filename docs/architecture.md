# Architecture

The platform connects natural-language engineering requests to a controlled cloud development environment through **Model Context Protocol (MCP)**. It separates **AI decisions**, **tool-mediated execution**, and **independently protected authorization**.

## Logical architecture

The main [system architecture](../README.md#system-architecture) shows the natural-language interface, secure MCP integration, and bounded cloud capabilities. The component responsibilities below describe the separation of intent, control, execution, runtime continuity, and authorized Git publication.

## Component responsibilities

| Component | Responsibility |
|---|---|
| Engineer | Defines intent and authorizes sensitive operations |
| AI assistant | Interprets requests, selects tools, evaluates feedback and plans subsequent actions |
| MCP integration | Exposes narrowly scoped operations for approved project work |
| Privileged control plane | Enforces approved resources, commands, policy and execution limits |
| Development workspace | Holds approved project files and bounded job output |
| Isolated job runner | Executes builds, dependencies, tests and other short-lived tasks |
| Managed application runtime | Maintains application processes across independent jobs |
| Validation channel | Returns exit status, logs, tests and UI evidence |
| Restricted Git publisher | Enforces repository and branch authorization |

## Design decisions

**Scoped operations, not administrator access.** The assistant invokes defined tools; protected policy cannot be rewritten through those tools.

**Separate jobs from persistent services.** An isolated job finishes after its command. A managed application process can remain available during later independent jobs.

**Separate execution from publication.** Workspace modification does not automatically grant the ability to publish to arbitrary repositories or protected branches.

**Bounded resources.** CPU, RAM, storage and permitted paths are operational controls, not user-editable agent instructions.

## Scope of verification

Scoped acceptance scenarios tested tool-mediated file operations, language/runtime jobs, browser/GUI fixtures, persistent services, Git policy restrictions and connectivity after temporary SSH cleanup. General unattended SDLC execution and production deployment require their own end-to-end verification.

This public document intentionally omits infrastructure identifiers, privileged implementation code, credentials and enforcement configuration.
