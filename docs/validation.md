# Validation matrix

This page distinguishes **reported acceptance evidence** from **future verification work**. The checks below were discussed and recorded in the December 2026 implementation conversations. They have not been independently rerun from this public portfolio repository.

| Scenario | Previously reported result | Evidence level |
|---|---|---|
| MCP project discovery and file operations | Connected tool could work with an approved test project | Scoped acceptance scenario |
| Python tests | Execution completed and results returned | Scoped acceptance scenario |
| Java/Maven and Node.js jobs | Language/runtime fixtures exercised | Scoped acceptance scenario |
| Browser/GUI interaction | Chromium/Selenium and Linux GUI fixtures exercised | Scoped acceptance scenario |
| Managed application service | Application remained running across successive jobs and could be stopped | Scoped acceptance scenario |
| Branch-constrained publishing | Permitted publishing accepted, protected actions rejected | Policy acceptance scenario |
| Temporary administrative SSH cleanup | Subsequent MCP acceptance test reported success | Security regression check |
| Complete autonomous development of arbitrary software | Not demonstrated | Open milestone |
| Production deployment and rollback | Not demonstrated | Open milestone |

## OCI Dev Automation tool discovery in normal Chat

On 13 December 2026, OCI Dev Automation worked in ChatGPT Work, but normal Chat exposed none of its tools. The older read-only connector continued to work in normal Chat. Direct MCP discovery listed 23 tools, and calling `project_list` returned the approved test project `smoke`. These checks established that the VM and MCP service were reachable.

Two changes were made to the existing integration:

1. The MCP server was updated to advertise `project_list` as read-only. Direct MCP discovery confirmed the annotation, but normal Chat still exposed no tools after a refresh of the per-connection catalog.
2. The existing app was switched from dynamic per-connection discovery to the shared workspace tool catalog. This matched the older connector's discovery configuration. The Admin Console fetched all 23 tools and showed `project_list` enabled under **Read tools**. The app retained its existing identity, Secure MCP Tunnel, authentication, and action permissions.

The backend and Work returned `smoke` after the catalog change. The operator then confirmed that the connector worked in normal Chat. This was an acceptance check for the connector in this workspace. The configuration change did not establish the behavior of every tool or other workspaces.

To reproduce the acceptance check, start a normal Chat in the intended workspace, select **@OCI Dev Automation**, and request exactly `project_list`. The test environment should return `smoke`. A successful call in Work alone does not verify normal Chat tool discovery.

See [Manage dynamic tools](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors#manage-dynamic-tools) for how shared and per-connection catalogs are populated.

## What a convincing public demo should prove

A reproducible demonstration should capture:
1. Discovery of an approved project and relevant source files.
2. A small, clearly defined functionality change.
3. Successful execution of a build and automated tests.
4. Starting an application via its managed service interface.
5. Two or more independent job calls interacting with the **same running application**.
6. A deliberate failed test and subsequent repair, with terminal/log evidence.
7. A controlled Git branch publication request, including approved outcome and separately exercised rejection behavior.
8. Application shutdown and a concise final report.

Record timestamps, command or job identifiers (sanitized), exit codes, test counts, and before/after evidence. Avoid relying on narration alone.

## Claim discipline

- **Implemented:** a component exists and has been integrated.
- **Validated:** a specific behavior has supporting test output.
- **Operational:** a defined real use case works reliably under stated conditions.
- **Autonomous:** a complete objective is executed without intermediate human prompting, subject to approval boundaries.

These categories are not interchangeable. No synthetic demo output in this repository is represented as an actual execution trace.
