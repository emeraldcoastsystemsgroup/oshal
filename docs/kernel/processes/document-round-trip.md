# Manual work and assistant editing

**Move from a manual edit to a concierge change and back to manual work in the same document. The application remains the owner of the visible, editable result.**

![A participating editor saves before assistant reads, then refreshes the same document while protecting concurrent drafts.](../diagrams/document-round-trip.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Save first | The participating application saves the visible draft before the assistant reads it. |
| Bind context | The handoff carries the document identity, saved revision and selection. |
| Edit through application tools | The concierge, directly or through Jarvis, reads and edits under the original owner's admitted authority. |
| Approve when required | Show the actual tool's approval card and execute only the intended operation after valid approval. |
| Return to the editor | Refresh the same still-open document after a successful save; preserve a conflicting browser draft. |

## When the flow stops

A failed save prevents the assistant read. A replaced workspace is not refreshed by a stale handoff. A concurrent draft must be preserved with a visible conflict explanation. A refused or unsuccessful edit is not a successful hand-back.

## Scope and related reading

This shared contract is implemented and tested by named participating editors, with coverage recorded in the handoff reference. It does not certify every editor or the installed release as a whole. Editable text, layers and adjustable effects should remain structured through their application operations.

- [Document contract and adapter coverage](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/concierge-document-handoff.md)
- [Execution](../execution.md)
- [Application product pages](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/catalog/README.md)
- [Troubleshooting](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/troubleshooting.md)

[All process flows](README.md) Â· [Diagram source](../diagrams/document-round-trip.mmd) Â· [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/document-round-trip.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
sequenceDiagram
  autonumber
  participant P as Person
  participant E as Application editor
  participant H as Document handoff
  participant A as Concierge or Jarvis
  participant T as Original-owner application tools
  P->>E: Edit the visible document
  P->>H: Ask for an assistant edit
  H->>E: Prepare and save current draft
  alt Save fails
    E-->>H: Failure
    H-->>P: Explain failure and stop handoff
  else Save succeeds
    E-->>H: Document identity, revision and selection
    H->>A: Request with bounded document context
    A->>T: Read and propose or perform admitted edit
    opt Tool requires approval
      T-->>P: Actual approval card
      P->>T: Approve the exact operation
    end
    T-->>H: Successful saved result
    H->>E: Refresh the same open document
    alt A conflicting browser draft exists
      E-->>P: Preserve draft and explain conflict
    else No conflicting draft
      E-->>P: Show saved editable result
    end
  end
```

</details>




---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/document-round-trip.md). See [mirror maintenance](../MAINTENANCE.md).
