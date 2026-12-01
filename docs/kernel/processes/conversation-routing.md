# Conversation and background work

**Jarvis keeps interactive work in the conversation and uses the specialist of an admitted owning application. Requested background work has a separate durable lifecycle.**

![The person's intent, admitted application ownership and available execution determine the next step.](../diagrams/conversation-routing.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Admit the request | Resolve the person and their current application authority. |
| Respect intent | The person's request for background work governs queuing; complexity or a model's flag alone does not establish that intent. |
| Use the owner | An eligible application's declared specialist answers its interactive handoff within the conversation. |
| Handle unowned work | Keep complex unowned work with Jarvis; the simple unowned lookup uses the request lane. |
| Report the outcome | Show the actual answer, completed operation or approval card; queued work is followed through its ticket. |

## When the flow stops

An unmounted application, unavailable provider or refused tool must remain visible. An acknowledgement that work was queued is not evidence it completed. Runtime and admission failures should not be disguised as a successful specialist answer.

## Scope and related reading

This is the maintained native routing contract. Deployed behavior depends on the installed image. The detailed policy's code/test references identify maintenance locations without requiring a private checkout to understand this flow.

- [Execution guide](../execution.md)
- [Conversation contract](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/jarvis-conversation-policy.md)
- [Application access](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md)
- [Release boundaries](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/releases-and-compatibility.md)

[All process flows](README.md) · [Diagram source](../diagrams/conversation-routing.mmd) · [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/conversation-routing.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
flowchart TB
  turn["A signed-in person asks Jarvis"]
  admit{"Current access admitted?"}
  refuse["Return a visible refusal"]
  background{"Background request or explicit queue?"}
  queue["Create a ticket<br/>Use the declared workflow when eligible"]
  owner{"An admitted application owns the request?"}
  specialist["Its declared specialist answers<br/>Within the conversation"]
  unowned{"Unowned complex handoff?"}
  continue["Continue with Jarvis here"]
  request["Simple unowned lookup<br/>Return through the request lane"]
  result["Show actual answer, result or approval"]
  turn --> admit
  admit -->|no| refuse
  admit -->|yes| background
  background -->|yes| queue
  background -->|no| owner
  owner -->|yes| specialist --> result
  owner -->|no| unowned
  unowned -->|yes| continue --> result
  unowned -->|no| request --> result
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/conversation-routing.md). See [mirror maintenance](../MAINTENANCE.md).
