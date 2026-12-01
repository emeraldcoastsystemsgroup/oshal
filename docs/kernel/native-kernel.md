# The native kernel

**A shared foundation for applications, assistants and connected computers.** The
kernel runs the workspace, establishes who is asking, admits the work they may do,
and keeps its results and history. Applications supply the domain: an editor, a
lesson, a calendar, a specialist or a business workflow.

![Workspace architecture: a browser reaches the kernel; applications use scoped storage and governed external connections.](diagrams/workspace-architecture.svg)

*Read the diagram from the person into their installation, then toward optional
external systems. Dashed outlines identify components outside that installation.*

## What this gives a person

| Product capability | Why it matters | Explore it |
| --- | --- | --- |
| One workspace | Open applications and work with Jarvis without operating a separate server for each application. | [Product tour](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/product.md) |
| Application specialists | Work with the assistant declared by the application that owns the task. | [Conversation flow](processes/conversation-routing.md) |
| Visible, editable work | In participating editors, move between manual work and assistant changes to the same saved document. | [Document round trip](processes/document-round-trip.md) |
| Managed access | Installing a package and giving someone permission remain explicit decisions. | [Application contract](application-contract.md) |
| Durable background work | Follow a requested workflow through its actual status, approvals and result. | [Execution](execution.md) |
| Connected computers | Use Orbit with the intended computer's permissions and supported integration. | [Computer flow](processes/orbit-control.md) |

## The responsibilities

The **native daemon**, identified technically as `oshald`, serves the workspace
and public APIs. Identity, current application grants, confirmation requirements
and execution admission belong here. A browser button, a declared bot or an
assistant's proposal does not supply authority by itself.

**Applications** declare their screens, tools, bots, dependencies and access
contracts in `oshal-app.yaml`. The kernel loads those declarations and dispatches
admitted work to the appropriate runtime. Application business logic and UI belong
to the package. A package does not replace the installation's identity, storage or
orchestration services.

**PostgreSQL and persistent files** retain different parts of the workspace.
Records and workflow state belong in the database; application files, uploads and
runtime state also need their persistent volume. Credentials are managed through
the installation's credential boundary. A useful backup includes the database,
files and the secrets needed to read them. [Data and security](security-and-data.md)
explains these boundaries.

**AI providers, connected services and Orbit** are separate integrations. Model
reasoning uses the selected provider. Service operations use the configured
connection and admitted operation. Computer commands need an online, authorized
computer and its supported control path. These routes have different requirements
and should be diagnosed separately.

## Deployment without a source checkout

![Published Compose deployment: the kernel and its sandboxes use a read-only catalog, persistent state and a separate PostgreSQL service.](diagrams/deployment-boundaries.svg)

The published Compose template runs the kernel and PostgreSQL. Application engines
run in their own sandboxes within the kernel container. The catalog mount is
read-only; package state and database rows have separate persistent volumes. The
kernel container runs with a read-only root filesystem and restricted privileges.
The diagram represents [that Compose template](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/install/docker/compose.yaml),
not a requirement to deploy each logical box as a container. Kubernetes has its
own [installation procedure and templates](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/install/kubernetes/README.md).

The kernel ships as a published image under the [binary licence](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/BINARY-LICENSE.md).
Its source is maintained privately. Public documentation describes the product's
contracts and operation without requiring or distributing that source. The public
[`oshal` kernel manual](https://github.com/emeraldcoastsystemsgroup/oshal/tree/main/docs/kernel)
also carries these reviewed guides; older source documentation in that repository
retains its historical context and licence.

## Reading and release scope

This manual describes the native product and its public contracts. A diagram is a
map of responsibilities, not evidence that every application, provider or desktop
integration passed acceptance. The default public image, reviewed catalog and
Orbit assets have separate identities. Use [release compatibility](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/releases-and-compatibility.md)
and [measured acceptance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/release-validation-2026-11-30.md) to select a tested
combination. The document handoff guide names its participating editors and
remaining whole-product coverage explicitly.

Continue with [execution](execution.md), [security and data](security-and-data.md),
[application contracts](application-contract.md), [operations](operating-model.md),
or the [visual process library](processes/README.md).


---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/native-kernel.md). See [mirror maintenance](MAINTENANCE.md).
