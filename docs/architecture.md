# Architecture and workflow

The platform connects natural-language engineering requests to a controlled cloud development environment through **Model Context Protocol (MCP)**. It separates **AI decisions**, **tool-mediated execution**, and **independently protected authorization**.

## Logical architecture

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#171717", "primaryTextColor": "#f5f5f5", "primaryBorderColor": "#c2c2c2", "lineColor": "#b2b2b2", "secondaryColor": "#171717", "tertiaryColor": "#111111"}}}%%
flowchart TB
    H["Engineer / approval authority"] <--> A["AI assistant"]
    A <--> M["Scoped MCP tools"]
    M --> C["Policy-enforcing control services"]
    subgraph ENV["Bounded development environment"]
        direction LR
        J["Isolated jobs"]
        P["Managed application runtime"]
        G["Restricted Git publisher"]
    end
    C --> J
    C --> P
    C --> G
    J --> V["Build / test evidence"]
    P --> V
    V --> A
    G --> R["Authorized repository / branch"]
    S["Protected infrastructure configuration"] -.-> C
```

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

## Representative engineering workflow

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#171717", "primaryTextColor": "#f5f5f5", "primaryBorderColor": "#c2c2c2", "lineColor": "#b2b2b2", "secondaryColor": "#171717", "tertiaryColor": "#111111"}}}%%
sequenceDiagram
    participant H as Engineer
    participant A as AI assistant
    participant M as MCP control
    participant J as Job runner
    participant P as Application service
    participant G as Git publisher
    H->>A: Request change to approved project
    A->>M: Read scoped project files
    M-->>A: Source and metadata
    A->>M: Apply approved code changes
    A->>M: Start or inspect application
    M->>P: Manage application lifecycle
    P-->>M: Application status
    A->>M: Run build and tests
    M->>J: Execute isolated job
    J-->>M: Exit code, logs, test results
    M-->>A: Validation feedback
    A->>M: Request authorized publication
    M->>G: Check branch and repository policy
    G-->>M: Commit outcome or policy rejection
    M-->>A: Publication result
    A-->>H: Evidence and remaining risks
```

## Design decisions

**Scoped operations, not administrator access.** The assistant invokes defined tools; protected policy cannot be rewritten through those tools.

**Separate jobs from persistent services.** An isolated job finishes after its command. A managed application process can remain available during later independent jobs.

**Separate execution from publication.** Workspace modification does not automatically grant the ability to publish to arbitrary repositories or protected branches.

**Bounded resources.** CPU, RAM, storage and permitted paths are operational controls, not user-editable agent instructions.

## Scope of verification

Scoped acceptance scenarios tested tool-mediated file operations, language/runtime jobs, browser/GUI fixtures, persistent services, Git policy restrictions and connectivity after temporary SSH cleanup. General unattended SDLC execution and production deployment require their own end-to-end verification.

This public document intentionally omits infrastructure identifiers, privileged implementation code, credentials and enforcement configuration.
