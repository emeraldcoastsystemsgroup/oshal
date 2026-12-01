# Connected computer permissions

**Connect the intended computer, grant its control permission and establish the integration needed for the requested action. Server applications and desktop programs have separate lifecycles.**

![Enrollment and connection precede control permission, a supported bridge, command execution and inspection of the result.](../diagrams/orbit-control.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Enroll the computer | Install the intended Orbit artifact, connect to the workspace and sign in as yourself. |
| Check connection | Verify this computer is online; diagnose enrollment or connectivity first if it is absent. |
| Enable control | Allow control only when you intend its supported tools to operate the computer. |
| Complete integration setup | Prepare the browser helper, desktop bridge or program add-on required by that workflow. |
| Verify the action | Perform a small supported request and inspect its actual effect on the computer. |

## When the flow stops

Disabling control refuses further commands. An online computer can still lack a working program bridge or browser installation. A mapped window and an application's collection of hotkeys do not establish implemented action coverage.

## Scope and related reading

The Orbit guide separates named artifact checks from Electron, browser-store installation and desktop-control acceptance. This is a permission and setup flow, not a claim that all desktop programs or Blender operations have passed.

- [Orbit release and setup guide](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/orbit.md)
- [Computer troubleshooting](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/troubleshooting.md#orbit-connects-but-a-browser-or-desktop-action-fails)
- [Applications and sidecars](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md#applications-and-desktop-sidecars)
- [Public release checks](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/release-validation-2026-11-30.md)

[All process flows](README.md) · [Diagram source](../diagrams/orbit-control.mmd) · [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/orbit-control.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
flowchart TB
  setup["Install Orbit on the intended computer"]
  signin["Connect to the workspace<br/>Sign in as yourself"]
  online{"Computer connected?"}
  reconnect["Resolve connection or enrollment"]
  permission{"Control enabled?"}
  stop["Refuse further control"]
  bridge{"Required bridge or add-on ready?"}
  fix["Complete the named integration's setup"]
  action["Execute the supported requested action"]
  inspect["Inspect actual computer or browser result"]
  setup --> signin --> online
  online -->|no| reconnect --> online
  online -->|yes| permission
  permission -->|no| stop
  permission -->|yes| bridge
  bridge -->|no| fix --> bridge
  bridge -->|yes| action --> inspect
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/orbit-control.md). See [mirror maintenance](../MAINTENANCE.md).
