# Brief — A self-hosted, owner-controlled WinGet source

> **Reset 2026-12-19.** The 2026-08-29 draft of this brief carried a definition of done built for a
> multi-operator production service: proven rollback and backup restore, served-hash and signature
> verification, a publicly trusted certificate with renewal, failure drills, and a disposable-client
> run as a gate. The maintainer rejected that scale; the decision, with its rejected alternatives, is
> `design/90-decisions.md` § *The self-hosted source is `rewinged` plus a manifests directory*.
> This file is the smaller brief that decision produced. As before, a brief is the maintainer's
> document, not a model's: approving the pull request that carries it is the explicit approval.

This is a **second, parallel design sequence**. It does not amend, renumber, or weaken the active
v0.2 sequence in `design/00-brief.md` and its siblings, and it is authored by hand rather than
through the kit commands, because those commands hard-code the `design/*.md` paths and would
destroy the v0.2 documents (2026-08-29 decision *The parallel design sequence is hand-authored*).

## Problem

Distributing software to my own Windows machines has no owner-controlled path. The public `winget`
and `msstore` sources cannot carry anything of mine; manual installer copying has no version
metadata, no upgrade path, and no integrity check. The published guidance for a private WinGet source
assumes Azure Functions and Cosmos DB, which is a recurring cost and an operational surface out of
proportion to one maintainer.

I want my first-party installers, and a few curated copies of public packages, installable and
upgradable through `winget` like everything else, from a source I run myself.

## Who it is for

Me, only — my own Windows machines, enrolled in my own Entra tenant. Personal infrastructure, not a
product, not multi-tenant, not something a third party deploys. That framing is what licenses the
small scope below. It is **not** for consumers of the `SubZeroDev.WinGet` library; nothing here
changes what they get.

## The approach

Run [`rewinged`](https://github.com/jantari/rewinged), the existing self-hosted WinGet REST source
server, as it is. It already reads ordinary WinGet manifests from a directory, serves or internalizes
installers, serves HTTPS, and enforces Entra ID. This repository adds only what `rewinged` does not
come with: the manifests, one pinned-release configuration, the tenant step that makes Entra work with
the stock WinGet client, and the notes that keep those from being rediscovered.

Manifests are checked with WinGet's own `winget validate` before they are committed. WinGet itself
checks each installer's SHA-256 at install time, so this repository does not re-verify served bytes.
TLS is supplied by a fronting service such as Cloudflare in deployment and by a self-signed
certificate locally; no publicly trusted certificate, renewal procedure, or ACME arrangement is owned
here.

## Non-goals

The binding list. Everything here is out of scope for every agent until this file changes.

- **Any change to the `SubZeroDev.WinGet` public API surface.** The library gains no
  `AuthenticationArguments`, `AuthenticationMode`, or other Entra ID surface under this brief. The
  consequence is accepted and must be documented, not hidden: the library cannot connect to this
  source.
- **Any change to the service/client/COM layering**, or to the library's build, packaging, or release
  pipeline.
- **Owning, vendoring, forking, wrapping, or re-implementing `rewinged`.** It is external,
  independently deployed, and pinned by release. Its bugs are upstream.
- **Serving packages from the library.** The repository holds manifests, configuration, and notes —
  no service source and no runtime behaviour.
- **Installer binaries or private keys in Git.** Manifests belong in Git; binaries and secrets do not.
- **Anything in the v0.2 sequence.** `design/00-brief.md` through `30-slices.md`, the S-series
  numbering, and `design/state/` are untouched. A slice here never carries an `S<n>` id.
- **Multi-tenant, multi-user, or third-party-deployable operation.**
- **Backup, restore, rollback, and certificate-renewal machinery.** One user, rebuildable host,
  manifests in Git. If a first-party installer turns out not to be rebuildable from source, that
  reopens backup as its own decision; it is not designed in advance.
- **A verification layer over WinGet's.** No served-hash scripts, no signature-verification pipeline,
  no evidence records and gates beyond the CI manifest check.
- **Unattended or SYSTEM use of this source.** The WinGet client's authenticator refuses to run as
  SYSTEM; no host configuration changes that.
- **`winget configure`/DSC, `PackageManagerSettings`, and TLS certificate pinning** — out of scope per
  `SPECIFICATION.md` §10.
- **A CI-hosted or cloud-hosted feed.** The host is owned hardware or a home server behind a front.

## Definition of done

1. A pinned `rewinged` release runs from one checked-in configuration, locally first and then on the
   home server.
2. Manifests for at least one first-party package and one mirrored public package live in Git, and
   every manifest passes `winget validate` in CI.
3. The source is registered with WinGet as `Explicit`, and an unqualified `winget` operation does not
   consult it.
4. Entra ID is enforced, using the stock WinGet client's fixed client id pre-authorized on the
   resource app, as observed on 2026-12-19 (`observations/2026-12-19-fc25.md`). An unauthenticated
   request is refused.
5. Both packages install, upgrade, and uninstall through `winget` from the registered source.
6. The deployed endpoint works through the fronting service: the `Authorization` header reaches
   `rewinged`, and search responses are not served stale from a cache. **This is an assumption, not
   a verified fact, until the deployment slice observes it.**
7. `docs/` states that `SubZeroDev.WinGet` cannot connect to this source, and why.
8. *Optional, last, and not a gate:* a clean-client check — registration and one install in Windows
   Sandbox or a VM that has never seen the source.

## Environment

- Host: a home server or NAS, behind Cloudflare or an equivalent that terminates trusted TLS. Not a
  public cloud VM.
- Clients: my own Windows machines, in my own Entra tenant. Development is primarily on macOS; WinGet
  checks run on Windows.
- Runtime: `rewinged`, pre-1.0, so the release is pinned and options may change between releases.

## Assumptions to verify, not facts

- `winget validate` is the right validation command and is available where CI runs it.
- The fronting service passes `Authorization` unchanged and does not cache authenticated `POST`
  responses such as `/manifestSearch`.
- `rewinged` validates tokens as well as accepting them; its README does not say how. The 2026-12-19
  observation used an endpoint that decodes claims without verifying signatures.
- A first-party installer can be rebuilt from source, which is the only reason backup is out.

## Lifespan

Lives as long as the maintainer wants a private source. Retired by deleting the repository assets;
nothing compiles against them and no published contract references them.
