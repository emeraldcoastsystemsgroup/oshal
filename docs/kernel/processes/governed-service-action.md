# A connected service action

**Execute a named connected-service operation using the intended person's bound account and a fresh confirmation. The credential stays in the kernel's connection boundary.**

![The kernel admits an exact operation, consumes its required confirmation and resolves the person's connection outside model-visible work.](../diagrams/governed-service-action.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Select the operation | Use a reviewed connector service and its supported action schema. |
| Confirm the exact request | Obtain the required fresh confirmation and submit it with the action and arguments. |
| Admit authority and account | The kernel checks the current person, operation, confirmation and selected connection. |
| Call the service | Resolve the bound credential and execute through the governed transport. |
| Reconcile the result | Present the actual service outcome. Treat an ambiguous write timeout as uncertain until the remote record is read. |

## When the flow stops

Invalid authority, missing confirmation or an unusable bound connection refuses the call. Writes are not automatically retried. A timeout can mean a remote change already happened, so inspect that record before another attempt.

## Scope and related reading

This sequence describes selected HTTP connector Actions. Package egress has its own declared-host transport contract; it is not the same as a confirmed service Action. A paginated provider response is not the complete inventory unless its completeness is established.

- [HTTP connector contract](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/connector-http-services.md)
- [Package egress](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/package-egress.md)
- [Security and data](../security-and-data.md)
- [Configuration](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/configuration.md)

[All process flows](README.md) Â· [Diagram source](../diagrams/governed-service-action.mmd) Â· [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/governed-service-action.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
sequenceDiagram
  autonumber
  participant P as Person or application UI
  participant K as Native kernel
  participant V as Credential vault
  participant S as Selected external service
  P->>K: Request a fresh confirmation for an operation
  K-->>P: Single-use confirmation
  P->>K: Submit named action, arguments and confirmation
  K->>K: Check current authority, operation and account binding
  alt Authority, confirmation or connection invalid
    K-->>P: Refusal and do not call service
  else Admitted
    K->>V: Resolve the bound connection
    V-->>K: Credential for kernel use
    K->>S: Exact operation through fenced transport
    alt Remote outcome received
      S-->>K: Status and bounded result
      K-->>P: Actual result
    else Write times out
      K-->>P: Outcome uncertain and reconcile remote record before retry
    end
  end
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/governed-service-action.md). See [mirror maintenance](../MAINTENANCE.md).
