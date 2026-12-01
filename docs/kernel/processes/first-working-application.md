# From installation to a useful result

**Turn a working installation into a small, inspectable application result. Installation prepares the workspace; provider connections, package requirements and personal access complete it.**

![Install, sign in, configure inference, review a package, assign access and verify a saved result.](../diagrams/first-working-application.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Install | Use a supported published installer and retain its printed workspace address. |
| Check readiness | Confirm the server and database before diagnosing an application or provider. |
| Connect inference | Sign in, configure your AI connection and select an intended model. |
| Review a package | Select a catalog revision, read its requirements and inspect App Loader's preview. |
| Assign access | Install, review the declared role plan and assign the intended people. |
| Verify usefulness | Complete application-specific connections, try a small manual task, then ask its specialist or Jarvis and inspect the saved result. |

## When the flow stops

Resolve the exact reported missing prerequisite. A missing package, denied role, disconnected service and unavailable AI provider are different stops; repeated installation is not a substitute for identifying which one failed.

## Scope and related reading

The diagram is a setup reading path. The named release acceptance records which installer, image, catalog and companion operations were actually exercised.

- [Getting started](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/getting-started.md)
- [Installation](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/installation.md)
- [Using applications](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md)
- [Release acceptance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/release-validation-2026-11-30.md)

[All process flows](README.md) · [Diagram source](../diagrams/first-working-application.mmd) · [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/first-working-application.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
flowchart TB
  start["Choose a supported installation"]
  install["Run the published installer<br/>Pinned image and reviewed catalog"]
  ready{"Server and database ready?"}
  repair["Read status and logs<br/>Resolve the reported failure"]
  login["Sign in with your account"]
  inference["Connect an AI provider<br/>Choose the intended model"]
  preview["Choose an application<br/>Review requirements and install preview"]
  requirements{"Requirements satisfied?"}
  resolve["Resolve missing dependencies<br/>Or choose a compatible revision"]
  access["Install and assign application roles"]
  connect["Complete application connections"]
  manual["Try a small manual workflow"]
  assistant["Ask its specialist or Jarvis<br/>Inspect the saved result"]
  start --> install --> ready
  ready -->|no| repair --> ready
  ready -->|yes| login --> inference --> preview --> requirements
  requirements -->|no| resolve --> preview
  requirements -->|yes| access --> connect --> manual --> assistant
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/first-working-application.md). See [mirror maintenance](../MAINTENANCE.md).
