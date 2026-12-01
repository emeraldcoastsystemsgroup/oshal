# Application installation and reload

**A package moves from a reviewed catalog candidate to an installed capability. Permission, connection readiness and runtime admission remain explicit throughout.**

![Manifest review, dependencies, lifecycle admission and access remain distinct; a refused replacement preserves the prior version.](../diagrams/package-lifecycle.svg)

*Read the main path and the explicit refusal or recovery branches separately. This is a logical process, not a deployment topology.*

## What happens

| Step | What it means |
| --- | --- |
| Select and review | Read the package at the intended catalog revision and inspect its manifest and install preview. |
| Resolve requirements | Check required providers, exported tools and bots; optional declarations remain optional. |
| Install and grant | Install or activate the package, then apply the person's declared role plan. |
| Admit actual calls | Recheck current access and dependencies before dispatching work. |
| Review replacement | A reload or update must pass its current contract; invalid replacements preserve the previous serving version and report the failure. |

## When the flow stops

A loaded consumer can become unavailable when its required provider withdraws an export or becomes inactive. Restore the dependency or choose compatible revisions. Bulk reload reports partial failure rather than pretending the whole batch succeeded.

## Scope and related reading

This is the native package lifecycle contract, including source precedence and retained healthy versions. Removing package code, withdrawing grants and deleting saved data are separate operations; review the loader's actual impact before removal.

- [Application contract](../application-contract.md)
- [Dependency and reload reference](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/reference/application-dependencies.md)
- [Install and update guidance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md)
- [Authoring](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/authoring.md)

[All process flows](README.md) Â· [Diagram source](../diagrams/package-lifecycle.mmd) Â· [Offline interactive viewer](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/diagrams/package-lifecycle.html)

<details>
<summary>GitHub-rendered diagram</summary>

```mermaid
flowchart TB
  catalog["Select a catalog revision"]
  manifest["Read manifest and package requirements"]
  preview["Preview dependencies and install impact"]
  valid{"Declarations and dependencies valid?"}
  refused["Report refusal<br/>Keep prior lifecycle state"]
  install["Install or activate package"]
  grant["Assign the person's declared roles"]
  admission{"Current access and dependencies admitted?"}
  execute["Dispatch to the application's runtime"]
  update["Select a replacement or reload"]
  replacement{"Replacement admissible?"}
  retain["Report partial failure<br/>Preserve prior serving version"]
  catalog --> manifest --> preview --> valid
  valid -->|no| refused
  valid -->|yes| install --> grant --> admission
  admission -->|no| refused
  admission -->|yes| execute
  execute -->|update requested| update --> replacement
  replacement -->|yes| install
  replacement -->|no| retain
```

</details>



---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/processes/package-lifecycle.md). See [mirror maintenance](../MAINTENANCE.md).
