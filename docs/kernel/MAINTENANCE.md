# Maintaining the public kernel manual

This section is public product documentation for the current native kernel.
It is maintained alongside the distribution manual. The source repository's
private documentation, internal deployment topology and development history are
not import inputs. Historical docs outside this section keep their own context.

Follow the distribution's [documentation standard](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/maintaining-documentation.md):
as-built descriptions, no invented counts, explicit release/evidence scope,
topic indexes, readable graphics and related-document reconciliation.

## Reviewed source mapping

| Public distribution path | Path in this repository |
| --- | --- |
| `diagrams/catalog-publication.mmd` | `docs/kernel/diagrams/catalog-publication.mmd` |
| `diagrams/catalog-publication.svg` | `docs/kernel/diagrams/catalog-publication.svg` |
| `diagrams/conversation-routing.mmd` | `docs/kernel/diagrams/conversation-routing.mmd` |
| `diagrams/conversation-routing.svg` | `docs/kernel/diagrams/conversation-routing.svg` |
| `diagrams/deployment-boundaries.mmd` | `docs/kernel/diagrams/deployment-boundaries.mmd` |
| `diagrams/deployment-boundaries.svg` | `docs/kernel/diagrams/deployment-boundaries.svg` |
| `diagrams/document-round-trip.mmd` | `docs/kernel/diagrams/document-round-trip.mmd` |
| `diagrams/document-round-trip.svg` | `docs/kernel/diagrams/document-round-trip.svg` |
| `diagrams/first-working-application.mmd` | `docs/kernel/diagrams/first-working-application.mmd` |
| `diagrams/first-working-application.svg` | `docs/kernel/diagrams/first-working-application.svg` |
| `diagrams/governed-service-action.mmd` | `docs/kernel/diagrams/governed-service-action.mmd` |
| `diagrams/governed-service-action.svg` | `docs/kernel/diagrams/governed-service-action.svg` |
| `diagrams/orbit-control.mmd` | `docs/kernel/diagrams/orbit-control.mmd` |
| `diagrams/orbit-control.svg` | `docs/kernel/diagrams/orbit-control.svg` |
| `diagrams/package-lifecycle.mmd` | `docs/kernel/diagrams/package-lifecycle.mmd` |
| `diagrams/package-lifecycle.svg` | `docs/kernel/diagrams/package-lifecycle.svg` |
| `diagrams/workflow-execution.mmd` | `docs/kernel/diagrams/workflow-execution.mmd` |
| `diagrams/workflow-execution.svg` | `docs/kernel/diagrams/workflow-execution.svg` |
| `diagrams/workspace-architecture.mmd` | `docs/kernel/diagrams/workspace-architecture.mmd` |
| `diagrams/workspace-architecture.svg` | `docs/kernel/diagrams/workspace-architecture.svg` |
| `docs/architecture/application-contract.md` | `docs/kernel/application-contract.md` |
| `docs/architecture/execution.md` | `docs/kernel/execution.md` |
| `docs/architecture/native-kernel.md` | `docs/kernel/native-kernel.md` |
| `docs/architecture/operating-model.md` | `docs/kernel/operating-model.md` |
| `docs/architecture/security-and-data.md` | `docs/kernel/security-and-data.md` |
| `docs/architecture/workspace-services.md` | `docs/kernel/workspace-services.md` |
| `docs/assets/workspace-at-a-glance.svg` | `docs/kernel/assets/workspace-at-a-glance.svg` |
| `docs/processes/README.md` | `docs/kernel/processes/README.md` |
| `docs/processes/catalog-publication.md` | `docs/kernel/processes/catalog-publication.md` |
| `docs/processes/conversation-routing.md` | `docs/kernel/processes/conversation-routing.md` |
| `docs/processes/document-round-trip.md` | `docs/kernel/processes/document-round-trip.md` |
| `docs/processes/first-working-application.md` | `docs/kernel/processes/first-working-application.md` |
| `docs/processes/governed-service-action.md` | `docs/kernel/processes/governed-service-action.md` |
| `docs/processes/orbit-control.md` | `docs/kernel/processes/orbit-control.md` |
| `docs/processes/package-lifecycle.md` | `docs/kernel/processes/package-lifecycle.md` |
| `docs/processes/workflow-execution.md` | `docs/kernel/processes/workflow-execution.md` |
| `docs/reference/kernel-api.md` | `docs/kernel/kernel-api.md` |

## Update procedure

1. Change the maintained public distribution chapter, its linked contracts and
   visual sources as required. Do not bulk-copy any private source tree.
2. Refresh the mapped chapters here in the same delivery. Rewrite relative links
   to mapped local chapters/assets, and other links to their public distribution
   targets. Keep explanatory body text and embedded Mermaid aligned.
3. Copy the reviewed public SVG/Mermaid assets byte-for-byte. Retain accessible
   titles/descriptions and check static rendering. Interactive HTML and its
   rendering dependency remain in the distribution gallery.
4. Check links/anchors, master/mirror parity and historical/current navigation.
   Run both repositories' unchanged publish gates and land scoped documentation
   PRs. Do not touch runtime code or merge unrelated source PRs for a docs refresh.
5. Verify the merged GitHub entry points. State the documentation checks and
   retain the named product acceptance limits.

This is a documentation mirror, not another kernel source trunk. The existing
repository licence remains unchanged. Original distribution text and diagrams
retain their [upstream licence](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/LICENSE).
No new licence terms are applied to the native binary or historical source.
