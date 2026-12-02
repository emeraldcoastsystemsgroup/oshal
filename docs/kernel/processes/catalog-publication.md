# Private source to reviewed application catalog

**Publish approved application artifacts without publishing private development history. The host job, the owner's public-visibility decision and promotion of installer defaults are distinct steps.**

![A host job exports approved content through privacy gates into an independent catalog; owner publication and installer promotion are separate decisions.](../diagrams/catalog-publication.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Merge maintained source | Application implementation, tests and product/setup guides pass the source delivery process. |
| Run the host job | The serialized hourly job reads merged source and cuts only content admitted by the export policy. |
| Apply privacy gates | Check allowed packages, reviewed assets, excluded content, final text and the destination's full catalog history. |
| Fence the destination | Verify the exact repository, expected visibility and disabled Actions before and after publication. |
| Verify the snapshot | Append an independent catalog commit for changed input; preserve the existing snapshot on unchanged input. Verify remote state and keep private receipts. |
| Publish and promote deliberately | The owner reviews the private catalog and controls visibility. Match the job's expected visibility after that change. Installer promotion separately requires release acceptance and reviewed pins. |

## When the flow stops

Any failed policy, secret, destination or visibility check stops publication and preserves the last successful checkpoint. The job never makes a repository public, force-pushes private history or changes installer selections. Private receipts and credential-helper state stay outside the export.

## Scope and related reading

The [native application catalog](https://github.com/emeraldcoastsystemsgroup/oswarm-apps) is public. The hourly host job now verifies public
visibility before each push. Installers can continue to select their reviewed
commits from the historical catalog.

- [Git and catalog strategy](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/git-and-catalog-strategy.md)
- [Repository and release roles](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/releases-and-compatibility.md)
- [Application authoring](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/authoring.md)
- [Release acceptance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/release-validation-2026-11-30.md)

[All process flows](README.md) · [Diagram source](../diagrams/catalog-publication.mmd) · [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/catalog-publication.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
flowchart TB
  source["Merged authoritative application source"]
  job["Hourly host publishing job<br/>Serialized; no Actions runner"]
  cut["Export approved package content<br/>Independent catalog history"]
  gates{"Export policy, asset review<br/>and secret checks pass?"}
  hold["Stop and preserve last successful publication"]
  fence{"Exact destination, expected visibility<br/>and Actions-disabled checks pass?"}
  push["Append catalog snapshot<br/>Or retain unchanged snapshot"]
  verify["Verify remote commit and catalog history"]
  owner["Owner reviews private catalog<br/>Owner decides public visibility"]
  config["Explicitly update expected visibility<br/>After owner publication"]
  release["Separate release acceptance<br/>Then reviewed installer-pin promotion"]
  source --> job --> cut --> gates
  gates -->|no| hold
  gates -->|yes| fence
  fence -->|no| hold
  fence -->|yes| push --> verify
  verify -->|failure| hold
  verify -->|verified| owner --> config
  verify -->|release candidate| release
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/catalog-publication.md). See [mirror maintenance](../MAINTENANCE.md).
