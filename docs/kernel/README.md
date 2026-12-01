# Current native kernel documentation

**Understand the kernel without its private source.** The native kernel runs
the workspace, establishes who is asking, admits application work and retains
its results. Applications bring their domain records, tools, screens and
specialists. Orbit connects permitted supported computers.

![Product concept map: applications, specialists and computers share the kernel's admitted execution and persistent state.](assets/workspace-at-a-glance.svg)

## Read the manual

| Chapter | What it explains |
| --- | --- |
| [Architecture and deployment](native-kernel.md) | Responsibilities, optional integrations, storage and published Compose topology. |
| [How work executes](execution.md) | Conversation, specialists, document edits, durable workflows and actual outcomes. |
| [Authority, data and external connections](security-and-data.md) | Identity, access, confirmation, namespaces, credentials and transport. |
| [Kernel and application contract](application-contract.md) | Package declarations, dependencies, roles, reload and saved work. |
| [Operating model](operating-model.md) | First use, layered readiness, version identities, recovery and updates. |
| [Shared workspace services](workspace-services.md) | Studio, schedules, knowledge, memory, settings, budgets, voice and notifications. |
| [API navigator](kernel-api.md) | Public entry points grouped by product task and linked to their operating contracts. |
| [Process library](processes/README.md) | Setup, conversation, document round trip, packages, services, computers, workflows and publication. |
| [Diagram gallery](diagrams/README.md) | Directly readable vector graphics and editable sources. |

## Current kernel and historical source

This section documents the native product distributed as **oswarm**. Its source
is maintained privately and its published image uses the
[binary terms](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/BINARY-LICENSE.md).
Public documentation does not publish or relicense that source.

The older TypeScript/JavaScript source, architecture notes and build instructions
elsewhere in this repository remain historical material for their own versions,
under their existing licence. In particular, the older numeric/WASM compilation
track and clean-kernel design drafts are not acceptance evidence for today's
published native workspace. Follow the native manual for current responsibilities
and the named release guidance for installed behavior.

## Install, use and extend

- [Product and useful workflows](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/product.md).
- [Current installation and first use](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/getting-started.md).
- [Application product pages](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/catalog/README.md).
- [Public application authoring](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/authoring.md).
- [Release compatibility and repository roles](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/releases-and-compatibility.md).
- [Measured public release acceptance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/release-validation-2026-11-30.md).

The server, selected catalog and Orbit have separate versions. A process graphic
explains a contract; it does not certify every application or external integration.
These chapters are a reviewed public mirror of the distribution's kernel manual;
[maintenance](MAINTENANCE.md) defines how they stay aligned.
