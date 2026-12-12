# Security and trust boundaries

The primary boundary separates **what an AI assistant can request** from **what the independently protected control services authorize**. The assistant does not manage its own security policy.

## Trust zones

```mermaid
%%{init: {"theme": "dark", "themeVariables": {"primaryColor": "#171717", "primaryTextColor": "#f5f5f5", "primaryBorderColor": "#c2c2c2", "lineColor": "#b2b2b2", "secondaryColor": "#171717", "tertiaryColor": "#111111"}}}%%
flowchart LR
    subgraph I["AI and intent"]
        A["AI assistant"]
        H["Human approval"]
    end
    subgraph X["Bounded execution"]
        M["Scoped MCP interface"]
        J["Isolated job runner"]
        P["Managed application service"]
    end
    subgraph C["Protected enforcement"]
        E["Authorization and resource policy"]
        G["Restricted Git publisher"]
        F["Protected infrastructure configuration"]
    end
    A --> M
    H --> E
    M --> E
    E --> J
    E --> P
    E --> G
    F -.-> E
```

## Controls

| Control | Purpose |
|---|---|
| Scoped tool interface | No unrestricted privileged shell exposed to the assistant |
| Rootless container execution | Lower the privilege of development workloads |
| Workspace confinement | Prevent writes outside the approved project area |
| Execution quotas | Bound resource consumption |
| Protected configuration ownership | Prevent AI-writable code from changing enforcement policy |
| Branch-constrained publishing | Require authorized repository and branch operations |
| Human authorization | Reserve sensitive actions for the engineer |
| Traceable results | Expose execution and rejection outcomes for review |

## Validation and limitations

Previous acceptance scenarios exercised both permitted operations and rejected operations, including protected Git actions. After removing a temporary administrative SSH route, a fresh connector acceptance test was reported successful.

These are selected integration checks, **not** a comprehensive penetration test or security certification. Containers alone do not guarantee isolation; defense in depth also depends on host permissions, networking, resource limits, authorization and independent policy ownership.

## Public portfolio policy

Do not publish private credentials, instance addresses, account identifiers, firewall policy, unpublished project source, sensitive logs or privileged control implementation. These diagrams show **logical trust zones**, not operational network topology.

Future work includes repeatable adversarial authorization tests, audit integrity, workload egress verification, artifact provenance and recovery drills.
