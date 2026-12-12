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
