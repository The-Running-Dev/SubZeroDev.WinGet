# Slices — A self-hosted, owner-controlled WinGet source

Slices for the self-hosted-source sequence, derived from [`20-contract.md`](20-contract.md). This is
the second, parallel sequence: ids carry an `F` prefix (`FS<n>`), no slice here carries an `S<n>` id,
and nothing in `design/30-slices.md` or `design/state/` is touched. `/track` does not read this file;
it is hand-authored (2026-08-29 decision *The parallel design sequence is hand-authored*).

The riskiest assumption is that the pieces compose through a front the maintainer does not control:
Entra authentication passing through Cloudflare or equivalent to a pre-1.0 server, using the stock
client. The cheap way to learn it is to prove the source locally first (FS3, FS4) and only then put a
front in the way (FS6). FS1 and FS2 are the scaffolding both need; FS5 is independent documentation.

## How this document is kept

`## Outstanding` is the authoritative specification for work that has not landed. A slice's state
lives in its `Status:` line (`pending`, `in-progress`, `landed`). New slices append at the next unused
number; slice and criterion ids are never renumbered or reused. A criterion a later decision makes
unsatisfiable is struck from `Acceptance:` and named on a `Retired:` line pointing at the decision.
When a slice lands, its body may retire to a `## Landed` table with the commit.

Slices that need the maintainer's hands — trusting a certificate in the machine store, creating or
changing a tenant app registration, a download of `rewinged`, deploying to the home server — say so
under `Needs:`; an agent prepares everything else and stops at that line.

## Outstanding

### FS1 — The manifest tree and the pinned runtime configuration exist

Status: pending
Covers: FC2, FC3, FC4, FC14
Depends on: nothing

Create the directory layout and the single configuration, with no running service.

Acceptance:
- FS1.1 — A manifest directory exists with `first-party/` and `mirror/` subtrees and a short README
  stating the rules (identifier verbatim for mirrors, no installers in Git).
- FS1.2 — One checked-in `rewinged` configuration names a specific pinned release identity (not a
  floating tag) and every setting the design lists: manifest path, listen address, TLS files, Entra
  authority and resource, installer path. Secret values are named, not present.
- FS1.3 — `.gitignore` excludes the installers directory and key/cert patterns; a CI check fails a
  diff that adds a binary installer payload or key material (FC3).
- FS1.4 — The two package manifests (one first-party pilot, one mirror) are authored at manifest
  version 1.10.0 or higher.

### FS2 — Every manifest passes `winget validate` in CI

Status: pending
Covers: FC17, FC7
Depends on: FS1

Acceptance:
- FS2.1 — A local command validates the whole manifest tree with `winget validate` and exits non-zero
  on any failure.
- FS2.2 — A CI job runs it on every pull request that touches the tree; a deliberately broken manifest
  makes it fail (the check is not trusted until removing the guard makes it fail).
- FS2.3 — If `winget` is not available on the hosted runner, the slice states the fallback it chose
  (installing it in the job, or a schema validator) rather than silently skipping the check.
- FS2.4 — The CI job stores no tenant credential.

### FS3 — The source works locally over a self-signed certificate

Status: pending
Covers: FC18, FC2
Depends on: FS1, FS2
Needs: the maintainer downloads the pinned `rewinged` release, trusts the self-signed certificate on
the local machine, and runs the registration (a machine-level change an agent does not make).

Acceptance:
- FS3.1 — `rewinged` runs from the FS1 configuration with Entra off, serving the two manifests, with an
  installer for the first-party pilot reachable at the manifest's URL.
- FS3.2 — The source is registered `Explicit`; `winget search` and `show --source <name>` return both
  packages.
- FS3.3 — Both packages install, upgrade (publish a second version), and uninstall through `winget`.
- FS3.4 — An unqualified `winget search`/`upgrade` over a package the source carries is observed **not**
  to consult the source (FC18), with the package named.
- FS3.5 — Whether WinGet accepted the self-signed certificate, and what had to be trusted for it to,
  is recorded in the operations notes.

### FS4 — Entra is enforced locally, with the WinGet client pre-authorized

Status: pending
Covers: FC20, FC25
Depends on: FS3
Needs: the maintainer creates or changes the resource app registration in their tenant (the tenant
step is written down, not executed, by an agent).

Acceptance:
- FS4.1 — The operations notes give the tenant steps in order: create the resource app, expose a
  delegated scope, add the fixed WinGet client id as a pre-authorized client **after** the scope
  exists, and the `rewinged` Entra settings that match.
- FS4.2 — With Entra on, a signed-in `winget` install from the source succeeds, and an unauthenticated
  request is refused, observed from a client with no cached account (FC20).
- FS4.3 — Whether `rewinged` verifies token signature, issuer and audience is answered from its source
  or upstream and recorded; if it does not, that is stated as a limit of the guard.
- FS4.4 — The existing harness under `harness/` is either reduced to what this slice needs or left
  clearly marked as FC25 observation tooling; the cleanup the 2026-12-19 run owes (remove the
  harness app and `observer` user, re-enable Security Defaults, remove the cached account) is listed
  as the maintainer's, not done by an agent.

### FS5 — `docs/` states the library cannot connect

Status: pending
Covers: FC22
Depends on: nothing

Acceptance:
- FS5.1 — One consumer-facing page or section in `docs/` states that `SubZeroDev.WinGet` cannot connect
  to an Entra-guarded REST source and gives the reason (the COM IDL's authentication types are not
  exposed by the library), at strength `contract-checked`.
- FS5.2 — The statement is the only one of its kind; no other `docs/` page contradicts or restates it.
- FS5.3 — The docs build or link check the repository already runs passes; if none covers `docs/`
  content, the slice says the statement is unpoliced.

### FS6 — The deployed source works through the front

Status: pending
Covers: FC26, FC20
Depends on: FS4
Needs: the maintainer deploys to the home server and configures Cloudflare (or equivalent) and its DNS.

Acceptance:
- FS6.1 — The pinned release runs on the home server from the FS1 configuration against a checkout of
  the manifest tree; the endpoint is reachable over the front's trusted HTTPS.
- FS6.2 — A signed-in `winget` search, show, and install through the front succeeds, which shows the
  `Authorization` header reaches `rewinged` (FC26).
- FS6.3 — Two identical searches after a manifest change show the change is not served stale from a
  cache; the front's relevant cache settings are recorded.
- FS6.4 — The unauthenticated refusal is re-observed through the front.

### FS7 — A clean client can register and install (optional)

Status: pending
Covers: FC24
Depends on: FS6
Needs: the maintainer runs it in Windows Sandbox or a VM; an agent does not.

Acceptance:
- FS7.1 — In an environment that has never seen the source, registration and one install complete, or
  the failure and its cause are recorded.
- FS7.2 — A negative result is recorded as an observation note and does not reopen the brief.

Skipping this slice leaves nothing else unsatisfied.

## Landed

| Slice | Issue | Landed at |
|---|---|---|
