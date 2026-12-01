# Operating the kernel and its applications

**Operate a versioned installation with recoverable state.** The server image,
catalog, installed packages and Orbit artifacts move independently. Preserve
their identities when updating, diagnosing or restoring a workspace.

## From install to a first useful result

The [first-application flow](processes/first-working-application.md) connects the
installer, sign-in, inference configuration, package preview, access assignment and
first saved result. Use it with [getting started](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/getting-started.md), rather
than expecting installation alone to supply external accounts or run a model.

The public Compose and Kubernetes procedures describe their own deployment
postures. The [deployment diagram](native-kernel.md#deployment-without-a-source-checkout)
shows Compose's persistence and sandbox boundaries. The source repository's old
multi-container TypeScript topology is historical documentation, not the topology
of the current published native image.

## Keep the version identities together

| Component | Record before a change |
| --- | --- |
| Server | Image tag and immutable digest, plus distribution revision. |
| Catalog | Exact source and selected commit. |
| Applications | Installed package versions and relevant requirements. |
| Orbit or add-on | Exact artifact/version, operating system and program version. |
| State | Backup date, database/files coverage and protected recovery configuration. |

An installer rerun retains a non-empty staged catalog. It does not automatically
promote the latest catalog branch. Read [release compatibility](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/releases-and-compatibility.md)
and [published acceptance results](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/release-validation-2026-11-30.md) before
choosing a new combination.

## Understand readiness in layers

| Layer | A useful check | Next guide |
| --- | --- | --- |
| Installation | Server responds and database is ready. | [Everyday operations](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/everyday.md) |
| Identity | Intended person can sign in and open their workspace. | [OIDC](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/oidc.md), [first run](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/getting-started.md) |
| Application | Required components are active and current access is assigned. | [Application use](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md) |
| Provider or engine | The configured dependency can perform the intended operation. | Package product/setup page and the actual refusal. |
| Computer | Intended Orbit node is connected, permitted and its integration is ready. | [Orbit](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/orbit.md) |
| Outcome | Saved record, artifact, remote state or ticket result exists. | The application and its actual execution history. |

A health endpoint, a bot declaration and a successful model reply answer different
questions. Verify the layer needed for the person's task. Use bounded runtime
logs and actual failure codes to locate the stop; see [runtime logging](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/runtime-logging.md)
and [troubleshooting](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/troubleshooting.md).

## Back up, restore and update

Back up database records, persistent application files and the protected keys and
configuration needed to recover them. Record the compatible image and package
versions. The kernel's administrative archive and its schema provenance are
described in [backup and restore](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/backup-and-restore.md); an archive
of database documents alone does not replace a complete installation recovery
plan for files and secrets.

Check restore behavior in a separate destination. For an update, retain a recovery
point, review migrations and requirements, then verify sign-in, retained data,
access and the affected workflows. A rollback must account for data/schema
compatibility as well as the prior image. Avoid destructive volume removal when
the intent is an ordinary restart or update.

## Publishing is another lifecycle

The host publishing job exports reviewed application content from merged source
into an independent catalog history after its privacy and destination gates pass.
It uses no billed Actions runner. It keeps the native catalog private until the
owner changes visibility; expected job visibility then needs an explicit matching
configuration. See [the publication process](processes/catalog-publication.md).

Publishing a catalog snapshot does not update an existing installation. Installer
promotion requires a named combination and relevant release acceptance, followed
by a reviewed pin change. Operational checks and documentation checks retain
their scope; neither certifies every application.

Related: [operations index](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/README.md), [support](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/support.md),
[Git strategy](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/git-and-catalog-strategy.md), [architecture](native-kernel.md).


---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/operating-model.md). See [mirror maintenance](MAINTENANCE.md).
