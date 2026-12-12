# Architecture and workflow

## Architectural intent

The Agentic SDLC Platform makes cloud-hosted engineering capabilities accessible through a natural-language assistant without giving that assistant unrestricted administrative control of the host.

The platform separates **intent and orchestration** (AI assistant) from **execution and enforcement** (MCP services, job executor, managed runtime, publisher and privileged infrastructure). Privilege boundaries are system-enforced rather than relying solely on assistant instructions.

## Logical components

| Component | Responsibility |
|---|---|
| AI assistant | Interprets engineer instructions, chooses permitted operations, examines results and proposes subsequent work |
| MCP integration | Typed tool surface exposing narrowly scoped, auditable operations |
| Privileged control plane | Enforces approved resources, tool scope, quotas and command restrictions |
| Development workspace | Stores approved project sources and job outputs within an allocated working area |
| Isolated job runner | Executes development tasks in bounded, disposable, non-privileged environments |
| Managed application runtime | Starts, maintains and stops an application independently of individual development jobs |
| Validation channel | Returns exit status, test results, logs and UI evidence for analysis |
| Git publisher | Performs only authorized branch-oriented version-control operations |
| Human approval boundary | Reserves sensitive publishing, policy changes and production decisions for the engineer |

## Example workflow

```mermaid
sequenceDiagram
    participant H as Engineer
    participant A as AI assistant
    participant M as MCP tools
    participant J as Job runner
    participant P as Application service
    participant G as Git publisher
    H->>A: Request change to an approved project
    A->>M: Read scoped project files
    M-->>A: Sources and metadata
    A->>M: Apply approved code changes
    A->>M: Start or inspect application service
    M->>P: Manage app lifecycle
    P-->>M: Application status
    A->>M: Run build and tests
    M->>J: Execute isolated job
    J-->>M: Logs, exit code and results
    M-->>A: Validation evidence
    A->>M: Request authorized publication
    M->>G: Check repository and branch policy
    G-->>M: Commit outcome or policy rejection
    M-->>A: Result
    A-->>H: Summary, evidence, remaining risks
```

## Important architectural decisions

### Scoped tools instead of general administrator access
Tool access can be granted for specific development operations; it does not entail control of VM security policy or privileged infrastructure.

### Job/runtime separation
A conventional job ends when its command finishes. A separate service manager enables an application process to remain available for subsequent development or testing jobs. This decoupling supports iterative engineering and realistic application interaction.

### Git publication is a distinct capability
Development jobs can modify project workspace files, while a restricted publisher mediates what reaches a remote Git repository. This supports branch restrictions and review.

### Resource limits as a design constraint
The workspace and execution environment are bounded to prevent an individual task from exhausting host resources. Resource values are operational configuration, not part of the public interface contract.

## Deployment and implementation visibility

This is a **logical architecture**, not a reproduction of private deployment details. Specific endpoint addresses, credentials, policy scripts, instance identifiers, and privileged enforcement mechanisms are deliberately excluded.

## Boundaries of validation

The logical components have been exercised through scoped fixtures and acceptance flows. Full integration against arbitrary external repositories, general production deployment, and unattended maintenance must be verified separately before being presented as operational capabilities.
