# Security and trust boundaries

The primary boundary separates **what an AI assistant can request** from **what the independently protected control services authorize**. The assistant does not manage its own security policy.

## Security architecture

<table width="100%"><tr><td align="center">
<img src="https://api.iconify.design/lucide:bot.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>AI Assistant</strong><br>
<sub>Requests permitted operations · Receives results</sub>
</td></tr></table>

<p align="center">↓</p>

<table width="100%"><tr><td align="center">
<img src="https://api.iconify.design/lucide:shield-check.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Protected Control Plane</strong><br>
<sub>Authorization · Policy enforcement · Resource limits</sub>
</td></tr></table>

<p align="center">↓</p>

<table width="100%">
<thead><tr><th align="center" colspan="2"><img src="https://api.iconify.design/lucide:lock-keyhole.svg?color=%23737373" width="24" height="24" alt=""><br>Restricted Execution Environment</th></tr></thead>
<tbody>
<tr>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:folder-lock.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Workspace</strong><br>
<sub>Approved project files</sub>
</td>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:box.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Job Isolation</strong><br>
<sub>Rootless containers</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:gauge.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Resource Control</strong><br>
<sub>Execution limits</sub>
</td>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:server-cog.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Runtime Services</strong><br>
<sub>Managed processes</sub>
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:git-branch.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Git Protection</strong><br>
<sub>Restricted publishing</sub>
</td>
<td align="center" width="50%">
<img src="https://api.iconify.design/lucide:clipboard-check.svg?color=%23737373" width="24" height="24" alt=""><br>
<strong>Audit &amp; Evidence</strong><br>
<sub>Logs and test results</sub>
</td>
</tr>
</tbody></table>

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
