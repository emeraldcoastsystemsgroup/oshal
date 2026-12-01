# How work executes

**A conversation, a saved edit and a background workflow have different lifecycles.**
The kernel preserves the requesting person's authority across them. The result to
look for is the actual answer, saved application record or workflow outcome.

## Conversation and application ownership

Jarvis is the workspace conversation. An installed application's declared
specialist can answer an owned request within it, using the application's tools
under the person's admitted authority. Complexity alone is not a reason to turn
the person's request into background work.

The [conversation process](processes/conversation-routing.md) shows the choices.
Explicitly requested background work can become a ticket. An owned interactive
handoff is answered by its specialist. Unowned complex work stays in the
conversation; the simple unowned lookup path uses the request lane. Current access,
an available runtime and required connections still govern actual execution.

An application's embedded concierge is another entry to its declared specialist.
It is useful when the person wants to stay with the application's screen and
context. The [conversation policy](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/jarvis-conversation-policy.md) describes the
public response and routing contracts in more detail.

## From a visible document to a saved change

The person may edit manually, ask the concierge to make a change, inspect the
result and continue editing. Participating applications save the current draft
before the assistant reads it. The handoff carries the document identity,
revision and selection; application tools read and save in that original owner's
scope. A required approval is shown as an actual approval card.

A successful edit returns to the same open document. A failed save stops the
handoff. A concurrent browser draft is preserved and a conflict explained rather
than silently overwritten. Editable text, layers and filters should retain their
structure through the declared document operations. The [round-trip diagram](processes/document-round-trip.md)
and [adapter coverage](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/concierge-document-handoff.md#verification-and-rollout)
make the sequence and its present verification scope explicit.

## Durable background workflows

![A workflow resolves its next phase, admits execution, pauses for required approval and records the actual result.](diagrams/workflow-execution.svg)

A ticket identifies an owner and a registered workflow. Its current position is
the phase it reached; its status describes what is happening. The native status
vocabulary is `draft`, `queued`, `running`, `awaiting_approval`, `blocked`, `done`,
`failed` and `cancelled`. This diagram is the normal phase-processing path, not an
exhaustive state-transition specification.

Before dispatch, the kernel checks the authority and execution prerequisites for
that work. Approval phases pause for a valid human decision. An unavailable
executor or refused operation is an explicit outcome, never fabricated success.
Completed phases advance according to the registered definition; branching and
child work retain their own recorded outcomes where used.

Run history records actual transitions. Definition identity lets operators
distinguish which workflow ran. Measured cost and executor-reported cost are
separate categories; adding them as if they were independent expenditure can
double-count the same work. A conversational acknowledgement is not a terminal
run result.

## Execution beyond the server

An application may require an engine, an external service or a connected computer.
Installing its manifest does not certify those dependencies. A live connection or
worker heartbeat also does not prove its executor can perform the requested task.
Use the application's requirements and [worker-node guidance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/worker-nodes.md)
to establish the intended executor, then verify the concrete operation.

For computer work, follow the [Orbit control flow](processes/orbit-control.md).
A desktop application's keyboard shortcuts do not automatically become an
implemented integration. For service work, follow the [confirmed action sequence](processes/governed-service-action.md).

## Diagnose the stage that stopped

| What the person sees | What to inspect |
| --- | --- |
| No answer from a specialist | Current app access, installed bot declaration, provider/model connection and reported runtime refusal. |
| An approval card | The exact proposed operation and arguments; approve only the intended action, then inspect its result. |
| A blocked or failed ticket | Its actual status/history, registered workflow and executor readiness. |
| An edit appeared in chat but not in the document | The application's saved revision, handoff result and conflict/refusal message. |
| A remote write timed out | Read the remote record before another attempt; its outcome may be uncertain. |

Related: [architecture](native-kernel.md), [security and data](security-and-data.md),
[application contract](application-contract.md), [runtime logs](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/runtime-logging.md),
[support](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/support.md).


---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/execution.md). See [mirror maintenance](MAINTENANCE.md).
