# Authority, data and external connections

**Self-hosting gives you an installation to operate. Access decisions and configured
connections determine what its work may read, change or send elsewhere.** The
kernel establishes those boundaries; applications describe their own domain needs.

## Follow the authority

| Boundary | What it establishes | What it does not establish |
| --- | --- | --- |
| Sign-in | The requesting identity and its installation/workspace context. | Permission to use every application. |
| Application admission | Current access to a declared package capability. | A connected external account or a healthy engine. |
| Confirmation | A fresh approval for the operation that requires it. | General future permission or a reusable credential. |
| Package runtime | The admitted application code and permitted host calls. | Unrestricted host filesystem or network access. |
| Connected account | The intended person's selected service connection. | Another person's account or authority to perform any remote operation. |
| Computer permission | Allowed control on a particular connected computer. | Support for every program, add-on or shortcut on it. |

Dependencies make required components available; application roles determine who
may use them. An explicit denial remains meaningful when another grant exists.
Revoked or changed access must be evaluated by the current admission path. The
[application dependency reference](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/reference/application-dependencies.md)
describes composite roles, required mappings and optional components.

## Where information belongs

| Information | Storage responsibility | Operating consequence |
| --- | --- | --- |
| Accounts, settings, tickets and scoped records | Kernel-managed PostgreSQL state. | Retain and back up the database. |
| Package-owned records and declared schema | The application's namespace within admitted storage. | Review migrations and retained-data behavior before changes. |
| Uploads, application files and persistent package data | Persistent installation storage and the package's own writable data area. | Preserve files as well as database rows. |
| Service/provider credentials | Installation credential management and its vault key. | Protect the key and credential-bearing configuration; include necessary secrets in a protected recovery plan. |
| Connected-computer identity | Orbit's private local connection state. | Treat each computer's setup and permissions as its own trust boundary. |

Person and tenant scope are established from admitted identity. Database row
security and package namespaces enforce relevant storage boundaries together with
the roles, policies and adapters that use them. A scope identifier or hash alone
is not proof of isolation. File handling has its own ownership and sandbox rules;
a database policy does not automatically protect an arbitrary host file.

An add-on that explicitly `extends` a required base application shares that base's
data namespace within the caller's scope. An ordinary dependency retains its own
namespace. Review that deliberate sharing in the [add-on contract](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/reference/application-dependencies.md#add-ons-extends-shares-the-base-applications-data).

## Connected service actions

![A confirmed service action checks authority and account binding, resolves a kernel-held credential, calls the selected service and returns its actual outcome.](diagrams/governed-service-action.svg)

The selected HTTP service path executes a named operation with reviewed arguments.
The kernel checks current authority, account binding and the required fresh
confirmation, then resolves the bound connection. Credential material stays in
that boundary rather than being supplied to a model or application as a general
secret. A missing or invalid prerequisite produces a refusal before the service
call. Read [the sequence and timeout behavior](processes/governed-service-action.md)
and [connector service contract](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/connector-http-services.md) for details.

Package HTTP egress is a related but distinct path. A process package declares
allowed hosts in its manifest and requests transport through the kernel. The
kernel enforces the host, request and response constraints and attaches any
declared connector credential. Packages have no independent unrestricted network
interface in that sandbox. [Package egress](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/package-egress.md) documents redirects,
limits and explicit operator-configured local service pins. A package's egress
declaration is not itself permission to execute arbitrary connected-account
Actions.

## Model and computer boundaries

A hosted AI provider processes the data sent in the admitted model request.
Choosing a self-hosted workspace does not move that provider onto your machine.
Local endpoints require explicit supported configuration and the same attention
to what information is supplied. Use [configuration](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/configuration.md) and
[sandbox/network guidance](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/security/sandbox.md) for the intended installation.

Orbit is installed on the computer it connects. Computer control and browser or
desktop integration setup remain separate from server sign-in. Disabling control
refuses further commands. Follow [Orbit setup](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/orbit.md) for the named release's
behavior and verification limits.

## Recovery and reporting

Preserve the database, persistent files, selected package versions and the secrets
needed to recover encrypted state. Verify a restore in an isolated destination
before relying on it. Logs and support reports should explain the failing step
without containing credentials or private document contents. Follow
[operations](operating-model.md), [backup and restore](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/operations/backup-and-restore.md),
and [security reporting](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/SECURITY.md).


---

Reviewed public kernel documentation. [Maintained distribution chapter](https://github.com/emeraldcoastsystemsgroup/oswarm/blob/main/docs/architecture/security-and-data.md). See [mirror maintenance](MAINTENANCE.md).
