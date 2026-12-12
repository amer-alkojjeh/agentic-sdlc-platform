# Demonstration walkthrough

This page defines a **proposed recording script**, not a claim that the recording has already been produced. The goal is to show a compact, verifiable sequence using the deployed platform, while keeping private endpoints and authorization configuration out of the video.

## Scenario: multi-step application development

Use a disposable, approved example application with a simple API and automated tests. The assistant should perform a coherent engineering task across several MCP calls.

1. **Inspect:** list the approved project and summarize its architecture.
2. **Change:** implement a small behavior change and add a focused regression test.
3. **Build:** install approved dependencies and run the test suite.
4. **Start:** launch the application as a separately managed service.
5. **Interact:** run two successive, isolated jobs against the same application instance.
6. **Diagnose:** demonstrate an intentional failure, interpret test evidence, apply a correction and rerun.
7. **Publish:** request publication to an allowed development branch; verify policy enforcement.
8. **Stop:** shut down the managed application and retrieve final job/service statuses.

## Evidence capture checklist

- [ ] Screens or sanitized command transcripts demonstrate the actual user request and tool operations.
- [ ] Test results include exit codes and pass/fail counts.
- [ ] Service identity/state is shown between separate jobs.
- [ ] A failure and its resolution are visible.
- [ ] Git branch is shown, with no change to the protected/default branch.
- [ ] No credential, IP address, account identifier, private code or internal token is visible.
- [ ] Video is under a few minutes or includes clear chapter markers.

## Suggested narration (short)

> The agent receives a development objective in natural language. Instead of having unrestricted infrastructure access, it invokes an MCP tool interface backed by policy-controlled execution services. It can inspect and modify approved source code, run jobs, keep an application alive between test iterations, and request Git publication within the allowed branch policy. The demonstration distinguishes results returned by execution tools from claims made by the model.

## Publication

Once recorded and reviewed for secrets, place an edited video or hosted link here and update the main README. Do not upload unredacted cloud-console or access-control footage.
