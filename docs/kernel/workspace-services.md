# Shared workspace services

**Applications use more than chat and storage.** The native workspace also supplies
workflow authoring, personal jobs, knowledge, memory, settings, budgets and
notification controls. These are shared services with their own setup and access
boundaries; an application's presence does not automatically configure them.

This chapter describes maintained native contracts. Availability depends on the
installed image and eligible application access. Check [release compatibility](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/releases-and-compatibility.md)
and the relevant setup before treating a newer contract as installed behavior.

## Workflow Studio: from a draft to a real run

Workflow Studio lets an admitted author create and edit definitions, inspect
templates and saved versions, validate/compile a draft and publish an eligible
definition. A saved draft, a compiled preview, a published definition and a run
are distinct results. Inspect validation and publication outcomes before running
the work; then inspect the actual run record.

Natural-language assistance can help draft a workflow. n8n import supplies a
reviewable native outline; it does not establish that every foreign node,
credential or side effect can execute unchanged. Review the resulting steps,
required capabilities and approval placement. The [execution guide](execution.md)
and [workflow process](processes/workflow-execution.md) explain what happens
after eligible work becomes a ticket.

## Personal jobs and schedules

Personal job controls let a person inspect and manage their own scheduled work.
Creating a schedule and running it successfully are separate facts. Its declared
workflow/tools, current authority, required provider and any connected computer
must still be eligible at execution time. Inspect the run result and actual
artifact rather than relying on the saved schedule's presence.

Package source changes can require schedule reactivation. Administrators have
separate scheduler status/pause controls; an administrative pause is not the same
as deleting someone's saved job. Use [runtime logs](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/runtime-logging.md),
the [application lifecycle](application-contract.md) and actual job history when
diagnosing a missed run.

## Knowledge and personal memory

**Knowledge collections** accept documents for scoped retrieval. The native
knowledge boundary retains the admitted documents and indexes their passages.
Retrieval uses the caller's scope. A query result is relevant material for a task,
not permission to disclose another person's information or execute instructions
found inside a document.

**Personal memory** has a different purpose: what the workspace remembers for the
person. Its current screen and API let the person inspect held information,
correct or forget items, review consent/receipts and export or delete their data.
The maintained memory boundary requires the person's own session, including for
reads; an administrator acting as that person, a bot or a service principal is
not admitted to those personal controls. Keeping new information also depends on
the installation policy and the person's Remember setting.

These are distinct from an application's domain records and from a general
conversation history. Review [authority and data](security-and-data.md) for the
storage and ownership model. Avoid treating a document upload, a memory switch
and an application's record deletion as interchangeable operations.

## Settings, budgets and notifications

| Service | What to inspect | Practical boundary |
| --- | --- | --- |
| Settings | The effective configuration for the intended installation/person and capability. | A saved value does not establish a working provider or connection. |
| Budgets | The person's ceiling and spend; administrators have a separate installation view. | Measured and executor-reported cost remain separate; request admission can refuse work. |
| Notifications | The person's topic/channel preferences and the configured sender/channel. | Saving a preference is not proof of external delivery; use an intended confirmed test. |
| Voice | Available providers, selected preferences and the requested synthesis/transcription result. | Input permission, provider availability and actual audio operation are separate prerequisites. |
| People and access | Invitations, current membership and application role plans. | A workspace invitation is not permission to use every package or another person's service account. |

For configuration, start with [the configuration guide](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/configuration.md).
For access, read [application use](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md) and
[OIDC](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/oidc.md). For a failed service operation, follow
[troubleshooting](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/troubleshooting.md) and include the relevant version and
sanitized failure code in [support](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/support.md).

## Find the right public interface

The [API navigator](kernel-api.md) identifies entry points for these
services and the core lifecycle. It is a navigation reference, not an instruction
to bypass the workspace's review, approval or setup flow. Operators do not need
to read private kernel source to understand the product or operate it.

Related: [kernel architecture](native-kernel.md), [feature map](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/reference/feature-catalog.md),
[operating model](operating-model.md), [documentation standard](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/maintaining-documentation.md).


---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/workspace-services.md). See [mirror maintenance](MAINTENANCE.md).
