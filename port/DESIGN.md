# Termux Firefox native sandbox port — maintenance model

## Goal

Keep Firefox's Linux sandbox enabled on Termux/Android while carrying the
smallest possible Termux/Bionic compatibility layer. The port is deliberately
**fail-closed**: a new upstream source shape is not granted broader access
silently.

## Single sources of truth

- `port.toml` owns the port version, validation state, X11 path translation and
  the final AudioIPC binary contract.
- `firefox_sandbox_port.py` owns Firefox-source compatibility changes.
- `prepare_recipe.py` owns Termux recipe changes only.
- The GitHub workflow is orchestration only. It must not contain C++ patches or
  embedded Python patchers.

A candidate is now raised for either a Firefox version change or a port version
change. This avoids the old blind spot where a new sandbox patch on the same
Firefox release looked "validated" merely because `last_validated_firefox`
matched.

## Upgrade behavior

A Termux Firefox version bump does **not** automatically fail just because the
version changed. `prepare_recipe.py` marks it as a candidate build. During
`termux_step_pre_configure`, the semantic source transformer locates the actual
C++ classes/functions and applies the known compatibility contract.

Three outcomes are expected:

1. `APPLIED` — known upstream/Termux form was found and the compatibility rule
   was added.
2. `ALREADY_PRESENT` — the source already has the expected form.
3. `PORT ERROR` — the source contract changed or is ambiguous. Stop and review.

Only after runtime regression passes should the current port be marked as the
validated port in `port.toml`.

## Broker policy mapping

Ordinary Linux policies give Content/RDD/Socket/Utility read-only access to
system runtime paths such as `/usr/lib`, `/etc`, and `/usr/share`. Termux keeps
those resources under `$TERMUX_PREFIX`.

The port defines one helper, `AddTermuxRuntimeReadPaths()`, and calls it from the
four known process policies. `/system/fonts` remains Content-only. `/proc` is
never opened by tree/prefix; only exact own-process files proven necessary are
added.

`AddLdconfigPaths()` becomes a global no-op on Termux because its
`/etc/ld.so.conf` model belongs to glibc. `libandroid-glob` remains linked for
now so this policy refactor does not also remove a build dependency.

## X11 socket mapping

Firefox desktop Linux uses `/tmp/.X11-unix/X*`. Termux:X11 exposes the same Unix
socket namespace under `$TERMUX_PREFIX/tmp/.X11-unix/X*`.

The port defines one `kX11SocketPrefix` and uses it in both
`AddX11Dependencies()` and the RDD X11/XWayland fallback. The verifier rejects
new direct `/tmp/.X11-unix/X` broker literals outside that central constant.
This is a path translation only; it does not add a new class of socket access.

## AudioIPC / PulseAudio model

Termux's stock Firefox patch `0008-fix-macros.patch` explicitly excludes
`__TERMUX__` from `MOZ_CUBEB_REMOTING`. That is compatible with the stock package
only because the content sandbox is disabled there. With content sandbox level
4 or higher, direct Content -> PulseAudio access is intentionally blocked by
Firefox's Linux sandbox.

The sandbox port therefore restores the upstream Linux cubeb remoting condition
instead of adding a direct PulseAudio `MAY_CONNECT` exception to Content:

```
Content -> AudioIPC -> parent cubeb server -> PulseAudio
```

The source transformer adds a Termux compile guard. Before the long build, its
verifier also checks the Rust side: Linux `gkrust` must still enable the
`cubeb-remoting` feature and that Cargo feature must still include both
`audioipc2-client` and `audioipc2-server`. CI then performs a final `libxul.so`
binary gate. The four binary marker strings live in `port.toml`, so future source
changes require updating one contract rather than duplicating the list across
workflow code.

Security rule: **do not add `$XDG_RUNTIME_DIR/pulse/native` or
`$PREFIX/tmp/pulse/native` MAY_CONNECT to Content as a workaround.** If AudioIPC
fails on Bionic, fix the exact AudioIPC/Bionic failure instead.

## Explicit over-grant guards

The verifier rejects:

- a new direct Linux X11 socket literal outside `kX11SocketPrefix`;
- broad `$PREFIX/tmp` read/write/create tree/prefix grants;
- broad Termux runtime-library access in `GMPSandboxPolicy`;
- a direct PulseAudio socket bypass in Content;
- broad `/proc` tree/prefix grants.

GMP/EME remains a separate, unvalidated boundary. It is not granted the ordinary
Content/RDD/Socket/Utility runtime path helper automatically.

## Syscall policy

Termux-only syscall exceptions remain argument- or syscall-specific. The known
Utility exception is exact `__NR_fstatfs`, matching observed AArch64 runtime
behavior. It does not add pathname permission.

Do not add `prctl`, `umask`, or other syscall exceptions merely because they
appear in logs. A new exception requires a reproducible functional failure and
an exact operation/argument contract.

## Regression gate

The candidate should not be marked validated until a real device confirms:

- seccomp-BPF + TSYNC active;
- Content effective level 6;
- no fatal SIGSYS / rejected-syscall regression;
- WebRender/Adreno unchanged;
- H.264, VP9, AV1, AAC and Opus capability;
- no real `$PREFIX/lib/libavcodec.so.*` broker EACCES;
- no Utility `fstatfs` violation;
- AudioIPC markers present in installed `libxul.so`;
- with a live PulseAudio daemon, AudioIPC is used and actual audio playback
  reaches the sink without a Content -> PulseAudio broker denial;
- YouTube playback;
- a separate level-4 diagnostic confirms the Termux:X11 socket mapping.

## Future policy discovery

The verifier scans for previously unknown `Get*Policy` broker functions that
carry Linux runtime-library paths. It never grants Termux runtime paths to a new
process type automatically. A new security boundary stops the candidate for
manual review.

## Package version lead

The published deb version is deliberately raised over the source version:
source `M.m.p` publishes as **`M.(m+1).p`** (trailing `.0` dropped — `156.0`
→ `156.1`, `156.0.1` → `156.1.1`), and `TERMUX_PKG_REVISION` becomes
`<upstream_rev+1>.<port_version>` (e.g. `156.1.1-1.2.4.6`).  This keeps a
device that has our sandbox build installed strictly ahead of every Termux
channel package of the same major series in dpkg ordering, so
`pkg upgrade firefox` can never silently replace the sandboxed browser with
the official sandbox-off build when Termux publishes a version or dot bump.
Carrying the real dot segment inside the lead makes our own dot-rebuilds
*apt-visible* (without it, a 156.0.1 rebuild reused the exact version string
of the shipped 156.0 build and users could never receive the security fix),
and the port_version revision suffix does the same for same-source port
rebuilds.  Prepared by `prepare_recipe.py`: the
`${TERMUX_PKG_VERSION#*really}`-interpolating SRCURL is materialized to the
real source version first, then `TERMUX_PKG_VERSION` is raised to the lead
form and the revision is composed.

Safety of the lead space: verified 2026-09-16 against the full
archive.mozilla.org release listing — Firefox >= 100 has never shipped a
second segment != 0 (167 releases at the time, all `N.0[.k]`, dots only in
segment 3, observed up to `N.0.6`).  The gate re-checks the invariant
fail-closed (`ci.sh check_upstream` aborts on an upstream `N.1`, forced
dispatches included), and a re-run over an already-prepared recipe recovers
the true source version from the materialized SRCURL.

Ordering rules (string comparison of versions is banned in this pipeline):

- Version ordering is decided only by `dpkg --compare-versions` semantics —
  e.g. `156.0.2 < 156.0.10` while a string sort would flip them.
- `port.version` in `port.toml` must be dot-separated digits (enforced at
  prepare time): Debian splits the version at the *last* hyphen, so an
  `-rcN` suffix would rank the candidate **above** the eventual final build;
  keep `-rcN` only in git tags.
- `port_version` must never decrease within one source-version window (the
  revision suffix is the only upgrade signal for same-source rebuilds).
  Not statelessly checkable; it is a release-checklist rule.

Consequences accepted by this policy:

- The scheduled upstream gate rebuilds only on minor (0.1-level) moves;
  same-version revision/source-hash drift is reported without scheduling a
  build from the schedule, because the version lead already protects
  installs through it.  Firefox dot releases carry security fixes: they
  reach users through the 3-hourly Renovate watcher, whose update PR against
  `port/upstream.renovate` is the human-approval surface — merging it
  triggers the build immediately (push trigger runs the gate forced).
  Manual forced dispatch remains the escape hatch.
- Between a Termux major bump (e.g. 157.0) and our first 157 build, Termux's
  new major temporarily outranks our stale `156.1.x` lead.  The daily gate /
  manual dispatch closes this window; `apt-mark hold firefox` removes it
  entirely for users who prefer no automatic replacement at all.
- Package managers and `about:support` show different numbers on purpose:
  deb version `156.1.1` (packaging) vs Firefox 156.0.1 (actual source).
  Metadata records both as `packaged_version` and `firefox_version`.

## apt channel (FIX-4, 2026-09-29)

Validated builds are published to a Debian-format apt channel hosted from
the `gh-pages` branch via GitHub Pages, so users get updates through
`pkg upgrade` instead of hand-downloading release debs:

    deb [trusted=yes arch=aarch64] https://ytoaa.github.io/termux-firefox-sandbox stable main

(the apt tree is at the gh-pages branch ROOT; an `/apt` suffix would 404 — the
publisher replaces dists/ and pool/ at the worktree root and Pages serves "/")

- The `release` CI job publishes it after a fully successful build+gates
  (`port/publish_apt.sh index` regenerates all indices from the complete
  pool — deterministic; then `publish` commits+pushes `gh-pages`).
- Selection safety comes from the packaging version lead (above): our deb
  strictly outranks the Termux channel's same-series build, so apt
  resolution prefers the sandbox port automatically.
- v1 trades: unsigned index (`[trusted=yes]`; the "No Hash entry" warning the
  first channel produced was our own non-canonical Release labels and is
  fixed — indices now emit MD5Sum/SHA1/SHA256/SHA512 as apt parses them, live-
  verified 2026-10-02 with a warning-free `apt-get update`).  Repo key +
  InRelease signing remains the planned hardening step if/when consumers
  demand it.
- Proven live on-device with apt `policy` against a file:// instance of the
  generator: candidate resolves to the channel version, installed stays
  untouched.  Harness scenarios [27]-[29] cover index/publish/idempotency.

## Release identity (2026-10-02)

Two publication surfaces, deliberately different lifetimes:

    GitHub Release  = immutable snapshot of ONE (port, Firefox-source) pair
    APT channel     = cumulative upgrade history (156, 157, future 158 ...)

A GitHub Release tag is `v<port>-ff<firefox-source>` (tag policy lives ONLY
in `port/make_release.sh`; the workflow never computes tags):

    GitHub Release:  v2.4.7-ff157.0        title: Firefox 157.0 — Sandbox Port 2.4.7
    its asset:       firefox_157.1-1.2.4.7_aarch64.deb

Why the numbers differ (three coordinates, one build):

- `157.0`  upstream Firefox SOURCE version (goes in the tag; dotted `N.0[.k]`)
- `157.1`  Debian package-version LEAD = `packaged_version(source)` — the
  M.(m+1).p lead that keeps our deb ahead of Termux's same-series build
- `2.4.7`  sandbox port version (revision tail `-1.2.4.7`)

`make_release.sh` cross-checks the deb against (firefox, port): a Firefox
build can only ever reconcile into its own pair's release (wrong-version
uploads fail closed, harness [18d]/[18e]).  Release bodies state the
validation level truthfully: CI-gate wording by default, a "Device level-6
validated" claim only when `port.toml`'s ledger names exactly that
(firefox, port) pair.  Legacy note: releases tagged plain `v<port>` predate
this scheme (`v2.4.7` stays as the historical Firefox 156.0.1 snapshot; its
body is historical evidence and is never edited).

### Release body truthfulness (2026-10-21)

A same-pair rebuild used to clobber the asset while the body kept citing the
previous build.  Observed on `v2.4.7-ff158.0`: body said sha256 `29fc95cd…`
from run `39284165643`, while the asset on GitHub was `2352363e…` uploaded by
run `39436744838` — a published checksum that cannot verify the deb it is
attached to.  Cause: `--clobber` on the reconcile path, with notes written
only by `gh release create`.

`make_release.sh` now enforces three invariants in the same run:

- **body refresh**: when the asset changes, the body is regenerated with the
  new digest/build-run and pushed with `gh release edit`; superseded builds
  are appended to a bounded, append-only "Rebuild history" section.
- **single asset**: a revision bump renames the deb, so the superseded asset
  is deleted — "its deb is the only build it carries" stays literally true.
- **read-back gate**: success requires asset digest == local, exactly one
  asset, and a body containing the published digest.  A stale body fails
  closed instead of publishing a false provenance record.

Idempotent re-runs (identical digest) stay write-free.  Legacy plain
`v<port>` tags are never touched; this script only constructs
`v<port>-ff<firefox>` tags.

### One body writer, and repair of pre-fix releases (2026-11-05)

The 2026-10-21 fix stops new drift but cannot repair releases published before
it.  Three bodies still cited a digest their attached deb never had, so the
published checksum could not verify the file next to it.  Hand-editing them
would break the "bodies are generated" invariant, and a second copy of the
template is exactly how the two paths drifted apart in the first place.

- `port/release_notes.sh` is now the single writer.  `make_release.sh`
  (create/refresh) and `port/repair_release_body.sh` both call
  `release_notes_body`, so header/package/sha/commit/run/validation/APT lines
  are byte-identical across the two paths; only the history section title
  differs ("Rebuild history" vs "Repair history").
- `repair_release_body.sh <tag> --run <id> --termux-commit <sha>` refuses to
  run without both verified facts (no inferred provenance), refuses tags
  outside the pair scheme, refuses multi-asset releases, is idempotent when
  the body already records the asset digest, and read-back-asserts the result.

Repaired 2026-11-05 — every body now records the attached asset's sha256:

| tag | producing run | termux-packages commit | asset sha256 |
|---|---|---|---|
| `v2.4.7-ff158.0` | 39436744838 | `400a7c78…` | `2352363e…` |
| `v2.4.7-ff158.0.1` | 40528432695 | `98d4ab55…` | `0af0d9a5…` |
| `v2.4.7-ff159.0` | 41678611578 | `18260f8d…` | `22c280a1…` |

Each run/commit pair was verified from that run's job log (`ref:` checkout
line) and each digest from the same run's `RELEASE OK` line; the superseded
values are preserved under "Repair history (append-only)" in the bodies.

### Actions tab truthfulness (2026-11-18)

Two red classes in the Actions tab were not pipeline regressions, and a
permanently red history is itself a hazard: it is how a real failure hides.

- **Phantom PR run.** Renovate's anchor PR is opened with this repo's
  `GITHUB_TOKEN`, so GitHub creates its `pull_request` run only as a zero-job
  approval artifact. The auto-merge gate merges the PR within a minute, the
  artifact resolves to `failure` with no logs, and the tab shows a red
  "Port test harness (pre-merge)" at every upstream bump (runs 41865549427,
  44013287701). The run never contained a result: the harness for those PRs is
  executed by `auto-merge-upstream.yml` BEFORE merge authority. `ci-tests.yml`
  now ignores exactly `port/upstream.renovate` on `pull_request`, which stops
  the artifact at dispatch. This is not a general paths filter — any PR that
  touches another file (including workflow-only changes) still runs the
  harness, and scenario [41] asserts both halves plus the chain harness.
- **Heartbeat killed by one HTTP 500.** Run 39993913201 (2026-10-23) failed the
  whole run on a single transient 500 in the report path, producing a red run
  that recorded no anomaly. Every heartbeat request now retries 5xx and
  transport faults with bounded backoff (3 attempts, 2s/4s) and never retries
  a 4xx. Scenario [45] proves the bound, the recovery, and the 4xx pass-through.

Genuine incident history (the 2026-10-22..11-04 watcher failures, one per
schedule until the PR-creation toggle was enabled) is deliberately left in the
tab: it is dated evidence for the fix described above, not noise to erase.

- **Tracker churn from platform lag.** GitHub frequently stretches these
  crons, so every heartbeat filed a needs-human "watchdog idle" tracker issue
  and the tracker almost never closed (issues #3-#6 in the 11-05..11-15
  window). A self-healed gap is not actionable, so liveness lines are now
  `FF-HEARTBEAT-NOTE:` entries: shown in the run summary and as `::notice`,
  never fed to the tracker or its dedup set, and promoted to a real anomaly
  only past a 24h/3x-limit hard bound (or when a re-dispatch fails). Scenario
  [46] pins that split.

### Firefox 161 upstream refactors (2026-12-06)

The daily build went red from 2026-11-19 through 2026-12-05 (17 runs) with
`PORT ERROR: RDD: policy construction anchor changed`. Root cause was upstream
drift, not a transient fault; the fail-closed anchor caught it exactly as
designed. Diffing the pinned 161.0.1 source against the last built 160.0.1:

- `MakeUnique<SandboxBroker::Policy>()` became
  `std::make_unique<SandboxBroker::Policy>()` in RDD/Utility/HWInference.
- The socket-process sandbox was **removed outright**: both
  `SandboxBrokerPolicyFactory::GetSocketProcessPolicy` and
  `class SocketProcessSandboxPolicy` are gone (no references remain in
  `security/`). `GetHWInferencePolicy` is still `#ifndef ANDROID`, so Android
  builds never compile it.
- `GetContentPolicy` now copies the cached common policy; `InitContentPolicy`
  still constructs it with `new` and is still the single insertion point.

Port changes:

- `POLICY_CONSTRUCTION_ANCHORS` accepts either spelling; a scope must resolve
  to exactly one construction statement or the build stops.
- `RETIRED_SCOPES` names scopes upstream deleted (currently `Socket`, with the
  release that removed it). A scope absent from the source is skipped **only**
  when it is listed there and the whole function/class is gone; it is logged as
  `RETIRED` in the build report and dropped from the implemented map. Every
  other disappearance, duplication, or partial removal still fails closed.
- `port.toml` keeps `Socket` declared (it is mapped on <=160) with the retirement
  note. Harness scenario [47] pins the 160/161 shapes, the retirement rule, and
  the renamed-anchor failure.

Verified locally against the real 161.0.1 tree (broker + filter patches apply
and both verifiers pass) before triggering the rebuild.
