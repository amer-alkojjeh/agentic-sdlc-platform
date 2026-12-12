# Security and trust boundaries

Security is a core engineering requirement: an AI assistant can request an allowed operation, but cannot independently expand the set of operations it is authorized to perform.

## Trust model

1. **User / engineer:** Establishes intent, approves sensitive operations and owns project policies.
2. **Assistant:** Untrusted with respect to infrastructure privilege. Generates requests but does not define host-enforced policy.
3. **MCP service:** Exposes a constrained interface for workspace, build, test, service management and publication tasks.
4. **Job executor:** Runs tasks in a lower-privileged, bounded environment; cannot rewrite the privileged control plane.
5. **Privileged control plane:** Owns protected configuration, authorization, scope and host resource boundaries.
6. **Publisher:** Validates remote repository and branch operations separately from development execution.

## Design controls

| Control | Reason |
|---|---|
| Explicit tool surface | Avoid exposing a general-purpose privileged shell |
| Rootless container execution | Reduce privilege of development workloads |
| Workspace confinement | Prevent writes outside approved project areas |
| Execution quotas | Bound memory, storage, runtime and concurrent work |
| Protected configuration ownership | Prevent AI-editable code from changing its own restrictions |
| Git branch policy | Constrain publication and reject protected operations |
| Human authorization | Reserve high-impact decisions for the engineer |
| Status and audit evidence | Make execution and rejection outcomes inspectable |

## Verification themes

Acceptance exercises included allowed operations and deliberately forbidden operations, including protected Git actions. A temporary administrative SSH route used for maintenance was removed, followed by a fresh connector acceptance check.

This is evidence of selected policy outcomes, **not** a comprehensive penetration test or a formal security certification.

## Public repository policy

Never publish:
- Cloud tenancy identifiers, instance addresses, public/private keys, tokens or passwords.
- Exact firewall/routing policy, SSH details or privileged daemon source.
- Production credentials, private project code, unpublished logs containing secrets.
- Internal account identifiers or complete platform configuration exports.

Safe portfolio materials include sanitized architecture diagrams, interface descriptions, high-level policy reasoning and synthetic test fixtures.

## Threats and limitations

A bounded job environment still executes model-selected code and should be treated as potentially hostile. Containerization alone is not a security guarantee. Defense-in-depth is provided by privilege separation, authorization, network and filesystem restrictions, resource quotas, controlled publication and human review.

Future improvements should include independently repeatable threat-model tests, artifact provenance, immutable audit records, workload egress policy verification and disaster recovery drills.
