# The kernel and the application contract

**The kernel provides shared capabilities; an application provides a useful domain
workflow.** A package should be understandable from its purpose, requirements,
screens, tools, saved data and setup instructions before anyone reads its code.

## What a package contributes

| Declaration or artifact | Product responsibility |
| --- | --- |
| `oshal-app.yaml` | Package identity, supported declarations and runtime requirements. |
| Screens and resources | The application's visible controls and user-facing material. |
| Tools and bots | Domain operations and the specialists allowed to use them. |
| Dependencies and `uses` | Required/optional application components and kernel capabilities. |
| Authorization declarations | The roles and component mappings administrators may assign. |
| Schema and migrations | Package-owned saved records and their evolution. |
| Egress and connections | Declared transport needs and the person's setup prerequisites. |
| Product and setup guides | A first useful result, access requirements, failure recovery and evidence scope. |

The package owns its business workflow. Kernel identity, admission, shared
orchestration, storage and transport boundaries remain platform responsibilities.
An application requiring a database table does not mean it installs or owns the
server's database.

## Installation, access and execution are separate

![An application is reviewed and installed before a person's roles and current runtime prerequisites admit its calls; a refused replacement retains the prior version.](diagrams/package-lifecycle.svg)

The selected catalog revision establishes the candidate package. App Loader's
preview shows its requirements and installation impact. Required applications,
tools and bots must resolve to eligible providers; optional declarations do not
silently become required. The loader reports missing or invalid requirements.

Installing a dependency does not assign a person access. Named and composite
roles come from the declared authorization plan. Required component mappings must
be explicit; optional components enter only when selected. Connections are also
separate: a declared connector does not create someone's service account or
credential.

Checks continue at activation and runtime. If a dependency loses a required tool
or bot, a previously loaded consumer may refuse until the provider returns.
Read [the full dependency contract](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/reference/application-dependencies.md)
for source precedence, transitive requirements and namespace-sharing add-ons.

## Reloading packages

Hot loading updates package declarations and runtimes through the existing loader.
It does not mean every installed desktop program has an automatically supported
Orbit integration. Bulk reload uses the prerequisite order across configured
catalog sources, reports partial failures and preserves healthy serving versions
when replacement candidates are cyclic or otherwise refused.

Changes to package source or declarations can alter the admitted contract and
fingerprint. Review access and schedule reactivation requirements for that change.
Do not represent a manifest reload as proof that an application's complete
business workflow or external engine ran successfully.

## Editing and lifecycle of saved work

An application with an editor should document which record is visible, when it
saves, how assistant tools address that record, how conflicts are handled and
what removal preserves. The [document handoff contract](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/concierge-document-handoff.md)
defines the shared manual/assistant sequence and its current adapter coverage.
An application without an editor should explain its trigger and actual result.

Removing code, removing someone's grant and deleting saved data are distinct
operations. Review removal impact and dependency constraints in App Loader. Back
up valuable records before a migration or upgrade; read the application's
version-specific lifecycle notes rather than assuming removal erases its data.

## Authoring and publication

Start with [public application authoring](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/authoring.md), the
[application contract index](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/README.md) and a compatible package
example. The [catalog publication flow](processes/catalog-publication.md)
explains how maintained source becomes a reviewed application export. Catalog
publication and promotion of installer defaults are separate decisions.

Related: [choose and install applications](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/using-applications.md),
[application product pages](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/applications/catalog/README.md),
[security and data](security-and-data.md), [execution](execution.md).


---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/application-contract.md). See [mirror maintenance](MAINTENANCE.md).
