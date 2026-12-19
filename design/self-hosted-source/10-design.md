# Design — A self-hosted, owner-controlled WinGet source

Designed against [`00-brief.md`](00-brief.md), as reset on 2026-12-19. The earlier, much larger design
(data model, thirteen failure modes, ordering and concurrency rules, evidence vocabulary) was retired
by the decision in `design/90-decisions.md` § *The self-hosted source is `rewinged` plus a manifests
directory*; it is recoverable from history at the commit before that decision. This sequence is
hand-authored in parallel with the v0.2 sequence and changes nothing in it.

## External facts this design rests on

Verified in `winget-cli` at `5c88b96f` and in `rewinged`'s README (read 2026-12-19). Everything else
about `rewinged` is an assumption until a slice observes it.

1. **`Explicit` sources are skipped by unqualified operations.** Registering the source `Explicit`
   is what stops it competing with the built-in sources. The consequence is that an unqualified
   `winget upgrade` never consults it; callers name the source.
2. **WAM authentication uses the fixed Microsoft-owned client id** `7b8ea11a-7f45-4b3a-ab51-794d5863af15`
   under authority `organizations`, and the authenticator refuses outright when the process runs as
   SYSTEM (`ERROR_NOT_SUPPORTED`). Unattended use of this source is therefore not available.
3. **`/information` is cached client-side for 60 seconds** when the response carries no
   `Cache-Control`; only `no-store` yields no caching. This design accepts the 60 seconds.
4. **`rewinged` serves unmodified WinGet manifests from a directory, serves or internalizes
   installers, terminates HTTPS itself or sits behind a proxy, and supports Entra ID** with an app
   registration whose own sample script pre-authorizes the same fixed client id. New and changed
   manifests are picked up live; removals need a restart. With auth enabled, every manifest must be
   manifest version 1.10.0 or higher. It is pre-1.0.
5. **FC25, observed 2026-12-19:** the maintainer's tenant issues a token for a resource app it owns to
   the fixed client id, provided that client is pre-authorized for the resource's delegated scope
   (Expose an API → Authorized client applications; the scope must exist before the pre-authorization
   is added). Without pre-authorization the sign-in stops at "Need admin approval".

## Shape

Three things, none of them code:

- **The manifest tree** — WinGet YAML manifests in Git under one directory, with a `first-party/` and a
  `mirror/` subtree so the origin of a package is visible from where it sits. A mirrored package keeps
  the upstream `PackageIdentifier` verbatim; the `Explicit` registration is what stops that from
  colliding with the public source.
- **One configuration** — the pinned `rewinged` release and its settings (manifest path, listen
  address, TLS, Entra authority and resource, installer path), checked in as a single file. Secrets
  (the TLS private key locally, anything in the tenant) are named, not stored.
- **A manifest check** — `winget validate` over the tree, as a CI job and as a local command.

The host runs `rewinged` against a checkout of the manifest tree and an installers directory outside
Git. Nothing on the host is a source of truth: the tree is Git, the installers are rebuildable or
re-downloadable, and the runtime is a pinned release.

## Control flow

**Publish.** Add or change a manifest on a branch; `winget validate` runs; merge; update the host's
checkout and, for a first-party package, place the installer where the manifest's URL points.
`rewinged` picks the change up live. A removal is a deletion plus a service restart.

**Client install and upgrade.** `winget source add` once, as `Explicit`, with the Entra authentication
type the source advertises; thereafter `winget search/show/install/upgrade --source <name>`. The first
request triggers WAM sign-in as the user.

## Failure handling

Deliberately minimal; this is a single-maintainer source and none of these is designed around.

- A bad manifest is caught by `winget validate` before merge; one that slips through fails one package,
  not the source.
- A missing installer fails that install with WinGet's own error; fix by placing the file.
- A stopped service or unreachable host fails every operation against the source and nothing else;
  built-in sources are unaffected because the source is `Explicit`.
- A client with no valid sign-in is refused; this is the guard working.

What is **not** designed for, on purpose: certificate renewal (the front owns it), backup and restore,
rollback of a bad publish (revert the commit and update the host), and served-hash or signature
re-verification (WinGet checks the hash at install time).

## Risks that remain

These are the real unknowns, each assigned to the slice that observes it:

- The front may strip `Authorization`, cache `/manifestSearch`, or mishandle the request body (FS6).
- `rewinged`'s token validation is unstated in its README (FS4 asks; the answer may change what the
  Entra step is worth).
- Whether a self-signed local certificate, once trusted in the machine store, is accepted by WinGet
  for a REST source (FS3).
- Whether a clean client can complete WAM sign-in in a disposable environment (FS7, optional).

## Alternatives considered

- **Run `rewinged` with no repository assets at all.** Rejected: the pre-authorization step, the
  `Explicit` registration, and the library limitation are exactly what would be rediscovered.
- **The earlier full design.** Rejected by the maintainer as over-engineered for one user; see the
  decision.
- **Azure Functions and Cosmos DB, the published private-source guidance.** Rejected in the brief for
  cost and operational surface.

## Open questions

None gate slicing. FC24 (clean-client sign-in) is optional and last; FC25 is observed.
