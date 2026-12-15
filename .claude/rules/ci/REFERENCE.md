---
paths:
  - ".github/**"
---

# CI — Quick Reference

GitHub Actions, GitHub-hosted runners (`ubuntu-latest`/`windows-latest`) — this project has no
self-hosted runner infrastructure of its own; don't add a `runs-on: [self-hosted, ...]` job here.
See `.github/workflows/ci.yml`. A `cargo-deny` job checks Rust crate
licenses against `deny.toml` (the allowlist from `docs/adr/0018-third-party-license-policy.md`) —
it only covers Cargo dependencies, not native libraries, ML models, or data files, which still
rely on `docs/licensing.md` being updated at review time.

**Windows is the required (blocking) platform (#17)**, not Linux: `cargo fmt`, `cargo clippy
(windows)`, `cargo test (windows)`, and `cargo build (windows, v1 target)` are the
branch-protection-required checks, matching the actual v1 target (README's Scope section).
`cargo clippy (linux)`/`cargo test (linux)` still run on every PR (Linux stays CI-only, catches
platform-specific bugs early) but aren't required to merge.

`spikes/**` is excluded from Renovate (`renovate.json`): every spike is throwaway. If a spike ever gets a
`save-if: false` cache setting again, measure it: dropping `den`'s cache once took a job from 2-3min to 25-33min (#154).

**No CodeQL (#281)**: removed as the slowest job on every PR with no findings. Re-add only as a scheduled scan if
a real need appears (it needs `submodules: true`).

**A duration watcher (#160) files a `ci-slow` GitHub issue when a `CI` job
runs over its budget in `.github/ci-budgets.json` on two consecutive main-branch runs** (one slow
run alone is treated as noise) — a run whose head commit changed `Cargo.lock` is **excused** (#522): the rust-cache
key includes the lockfile hash, so it partial-restores and rebuilds (10-15m on `build-windows`, 3-5m warm), and two
lockfile commits in a row (a dependency change then a Renovate bump) used to look like a real streak. The confirming
run is the nearest earlier main run that did *not* change the lockfile (10 back at most), and a commit lookup that
fails or is cut off is not an excuse; its tests run in `script-tests.yml` — see
`.github/scripts/ci_duration_watch.py` and `.github/workflows/ci-duration-watch.yml`. A PR that
legitimately makes a job slower raises that job's budget in `ci-budgets.json` in the same PR,
rather than leaving the watcher to keep re-filing against a budget everyone's already accepted
missing.

**`nicti-pelt`/`nicti` unconditionally build LibRaw's C++ now (#31 phase 1)** — `nicti-pelt`
depends on `nicti-cornea` with the `libraw` feature always on (the shipped app must actually
decode real NEFs), unlike `nicti-cornea`/`retina`/`knead` themselves, which stay path-gated
research/optional targets. Every job whose graph includes `nicti-pelt`/`nicti` needs
`submodules: true` as a result: `clippy`/`test` (linux+windows), `build-windows`,
and `release.yml`'s Windows build. `decode-linux`/`decode-windows` still exist for their own
direct-target coverage of `nicti-cornea`/`retina`/`knead` (excluded as direct targets elsewhere),
but no longer avoid the LibRaw C++ compile itself — a decode-path-touching PR now pays that cost
twice per platform (once transitively via `nicti-pelt` in the always-on jobs, once directly here).
