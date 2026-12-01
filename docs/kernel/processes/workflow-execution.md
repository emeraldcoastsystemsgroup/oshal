# A durable workflow run

**Follow a requested background task through its registered workflow, required approvals, actual execution and recorded terminal outcome.**

![A ticket resolves a registered definition, dispatches admitted phases, pauses for required approval and records actual outcomes.](../diagrams/workflow-execution.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Create the work record | The ticket identifies an owner and registered workflow. |
| Resolve the phase | The workflow definition determines what is eligible to run next. |
| Admit execution | Check current authority and the intended executor's readiness. |
| Pause for required approval | An approval phase waits for a valid human decision before dispatch. |
| Record the actual outcome | Preserve phase history, definition identity and distinct measured/reported cost categories; advance or show the real failure or terminal result. |

## When the flow stops

A blocked or failed run needs its actual refusal, execution prerequisites and history inspected. A heartbeat or queued acknowledgement is not completion. The overview omits cancellation, retry and definition-specific branching transitions rather than inventing a universal state machine.

## Scope and related reading

The diagram explains the normal durable-work lifecycle. Individual workflow definitions determine their own branches, child work and approval placement. Relevant configured executor and application acceptance remains separate from this architecture description.

- [Execution guide](../execution.md)
- [Runtime logging](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/runtime-logging.md)
- [Worker nodes](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/worker-nodes.md)
- [Operating model](../operating-model.md)

[All process flows](README.md) · [Diagram source](../diagrams/workflow-execution.mmd) · [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/workflow-execution.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
flowchart TB
  ticket["Create a ticket<br/>Owner and registered workflow"]
  phase["Resolve the next workflow phase"]
  admit{"Current authority and execution readiness?"}
  refusal["Record the actual refusal or failure"]
  approval{"Phase requires human approval?"}
  wait["Pause awaiting approval"]
  decision{"Valid approval received?"}
  run["Dispatch to the eligible executor"]
  result{"Phase outcome?"}
  history["Record phase outcome and history<br/>Keep measured and reported costs distinct"]
  more{"More work in the definition?"}
  done["Show the terminal run result"]
  ticket --> phase --> admit
  admit -->|refused| refusal
  admit -->|admitted| approval
  approval -->|yes| wait --> decision
  decision -->|pending| wait
  decision -->|approved| run
  approval -->|no| run
  run --> result
  result -->|failed| refusal
  result -->|completed| history --> more
  more -->|yes| phase
  more -->|no| done
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/workflow-execution.md). See [mirror maintenance](../MAINTENANCE.md).
