# Contract — A self-hosted, owner-controlled WinGet source

Derived from [`10-design.md`](10-design.md), which is designed against [`00-brief.md`](00-brief.md),
both as reset on 2026-12-19. This is the second, parallel sequence those documents describe; it does
not amend, renumber, or weaken the v0.2 sequence in `design/00-brief.md` and its siblings, and it is
hand-authored rather than produced by `/contract` (2026-08-29 decision *The parallel design sequence
is hand-authored*).

**Nothing in this sequence is implemented.** Every row below is `authored` (held by prose and review)
or `planned` (names a check nobody has written). There are no `enforced` rows, and a later revision
that has not moved one there has moved none.

## Identifier space

Ids carry an `F` prefix — `FC<n>` for a contract row, `FS<n>` for a slice in `30-slices.md` — so they
cannot be confused with the v0.2 `C<n>` and `S<n>` ids. Ids are never renumbered or reused; a retired
row leaves a gap and is listed under *Retired* with the decision that struck it.

## Invariants

| Id | Assertion | Owner | Enforcement |
|---|---|---|---|
| FC1 | No module in this sequence depends on `SubZeroDev.WinGet`, and the library depends on none of them. Nothing here adds public library API, alters the service/client/COM dependency direction, or changes the library's build, packaging, or release pipeline. | Repository boundary | `authored` — holds because no file in this sequence references the library; reviewed per slice. |
| FC2 | The runtime is external and adopted by one pinned release identity, named in one checked-in configuration. This repository does not vendor, fork, wrap, or re-implement it. *Amended 2026-12-19:* no artifact-verification or rollback-retention obligation. | Deployment configuration | `planned` — a check that the configuration names a release identity, not a floating tag. |
| FC3 | Installer binaries and private keys never enter Git. Manifests always do. | Manifest store | `planned` — `.gitignore` entries for installer and key patterns, plus a CI check rejecting binary payloads and key material. Blocks rather than warns. |
| FC4 | A package's identity is WinGet's own `(PackageIdentifier, PackageVersion)`. A mirrored package carries the upstream `PackageIdentifier` verbatim. The identifier collision this creates is answered by FC18, not by renaming. | Manifest store | `authored` — review. |
| FC7 | Every installer carries a SHA-256 in its manifest, which WinGet itself checks at install time. *Amended 2026-12-19:* this sequence adds no served-hash re-check and no signature-verification pipeline. | Manifest store | `planned` — `winget validate` under FC17 enforces the manifest shape, including the hash field. |
| FC14 | The host holds no source of truth: the manifest tree is a Git checkout, installers are rebuildable or re-downloadable, and the runtime is a pinned release. The only host state outside Git is the TLS private key (local only) and the Entra registration in the tenant; both are named in the configuration so their absence is visible. *Amended 2026-12-19:* no atomic-advance, ordering, or rollback obligation. | Deployment configuration | `authored` — review. |
| FC17 | Every manifest in the tree passes `winget validate`, as a CI gate. No tenant credential is stored in CI. *Amended 2026-12-19:* no maintainer-invoked host checks writing dated records; observations are recorded as ordinary dated notes under `observations/` when the maintainer chooses to. | Validation | `planned` — one CI job over the manifest tree. Whether `winget` is available where CI runs is an assumption FS2 verifies. |
| FC18 | The source is registered with WinGet's `Explicit` property, so an unqualified operation never consults it. Non-competition is demonstrated once — an unqualified operation over a package the source carries, shown not to consult it — and the accepted consequence is that an unqualified `winget upgrade` never consults this source. | Client registration | `planned` — the FS3 observation, which must name a package the source actually carries; naming one it does not carry licenses nothing. |
| FC20 | Entra ID is enforced at `rewinged`, with the stock WinGet client's fixed client id pre-authorized on the resource app (FC25). An unauthenticated request is refused, observed once from a client with no cached account. | Deployment configuration and operations notes | `planned` — the FS4 observation. A refusal seen from an already signed-in session licenses nothing. |
| FC21 | Unattended use of this source is not provided. The WinGet client's authenticator refuses to run as SYSTEM, so no host configuration makes unattended upgrade available, and no document may present it as available or as a later improvement. | Operations notes | `authored` — review. |
| FC22 | Exactly one consumer-facing statement in `docs/` records that `SubZeroDev.WinGet` cannot connect to this source, with its reason: the COM IDL's authentication types are not exposed by the library. Its strength is `contract-checked` (it rests on the IDL), not on an execution. | Documentation | `planned` — FS5. The v0.2 documentation gate does not cover it, and that cost was accepted on 2026-08-30. |
| FC24 | A clean-client check — source registration and one install, in Windows Sandbox or a VM that has never seen the source — is the **last, optional** slice. *Amended 2026-12-19:* it is no longer a stop condition and does not gate slicing or any other slice. A negative result is recorded, not escalated. | Optional check | `authored` — satisfied by an observation note, or never. |
| FC25 | **Observed positive on 2026-12-19** (`observations/2026-12-19-fc25.md`): the tenant admits the fixed WinGet client id for a resource the maintainer owns, with the client pre-authorized for the resource's delegated scope. It is a configuration requirement carried by FC20, no longer a stop condition. | Tenant configuration | `authored` — the observation record; reopened only if the tenant policy changes. |
| FC26 | **The front must not break the source.** Behind Cloudflare or an equivalent, the `Authorization` header reaches `rewinged` unchanged, and authenticated or search responses are not served from a shared cache. Until observed, this is an assumption. | Deployment configuration | `planned` — the FS6 observation through the real front. |

## Retired

Struck by the 2026-12-19 decision *The self-hosted source is `rewinged` plus a manifests directory*;
each id stays a gap and is never reused. The rows are recoverable from history at the preceding commit.

| Id | What it asserted | Why it went |
|---|---|---|
| FC5 | Provenance derived solely from tree position, with a sidecar fallback | The `first-party/` and `mirror/` subtrees remain a layout convention in the design, not a contract row; no fallback is worth carrying. |
| FC6 | Artifact SHA-256 verified against the served bytes | WinGet checks the hash at install time; a second check was a ceremony. |
| FC8 | First-party bytes backed up before the manifest merges | Backup is out; reopened only if a first-party installer is found not to be rebuildable. |
| FC9 | No recovery objective in time | Its subject, a backup, is out. |
| FC10 | Ordered publication, bytes last on withdrawal | A single-user source tolerates a brief inconsistent window; revert and redeploy. |
| FC11 | Atomic served-set advance | Same; `rewinged` reloads manifests live. |
| FC12 | Roll back by publishing forward | Kept as ordinary practice (revert the commit); not a contract row. |
| FC13 | Publication ends at an observed refresh | A ceremony over `rewinged`'s live reload. |
| FC15 | Reuse of the Claim/Evidence/Gate/Environment vocabulary | No evidence machinery remains to share a vocabulary with. |
| FC16 | Evidence bounded by environment | Same. |
| FC19 | `/information` served `no-store`, with a named fallback | The front may not let the origin set it, and the client's 60-second default is an acceptable bound for one user. |
| FC23 | Certificate evidence is the served validity | The front owns the public certificate; locally it is self-signed. |

## Public surface

**Library: none.** This is the sequence's first non-goal and FC1's assertion. `SubZeroDev.WinGet`
gains no `AuthenticationArguments`, no `AuthenticationMode`, no Entra ID surface, and no new member of
any kind. The accepted consequence is that the library cannot connect to this source, and a consumer
that registers it through the library fails at the first authenticated request. FC22 requires that be
stated with its reason, because an unexplained limitation reads as a bug and gets reported as one.

## Unresolved

- Whether `rewinged` validates token signatures, issuer, and audience (its README does not say).
  FS4 reads the source or asks upstream; the answer is recorded in the operations notes.
- FC26 and the local self-signed-certificate behavior are assumptions until FS6 and FS3 observe them.
