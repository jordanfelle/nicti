---
paths:
  - "deny.toml"
  - "docs/licensing.md"
  - "**/Cargo.toml"
  - "LICENSE"
---

# Licensing — Quick Reference

Full reasoning/history: `docs/decisions/licensing.md`.

- **Third-party license policy** — `docs/adr/0018` + full audit in `docs/licensing.md` (Rust crate
  allowlist, ML-model bundle-vs-download criteria, no Adobe DCP/LCP data). **Amended 2026-09-24**
  (load-bearing, not historical) — read the Amendments section, not just the original Decision
  text. Update `docs/licensing.md` in the same PR as any new dependency/model.
- **Outbound license: AGPL-3.0-or-later** — `docs/adr/0066`. Chosen over plain GPL-3.0 for the
  network-use clause (§13) — closes the hosted-service loophole, relevant to #58/#64. Un-excludes
  Ultralytics YOLO and exiv2/rexiv2 on license grounds. Removes the LGPL-cdylib-isolation
  requirement for `lensfun-rs` (its `LGPL-3.0-or-later OR GPL-3.0` dual license combines cleanly),
  and for `rawler`/LibRaw too: **LGPL-2.1 §§5-6 permit combining an LGPL-2.1 library into a differently-licensed
  larger work with no relicensing**, provided the work permits modification and reverse-engineering, which AGPL does. §6(a)'s source condition (for static linking: the *whole combined executable*,
  not just the library, in relinkable form) is satisfied via **§6(d)** instead (equivalent access
  from the *same place* the binary ships from — a GitHub Release does this naturally, since Nicti
  is itself AGPL-3.0-or-later open source), not automatically by vendoring or public-repo existence
  alone. See `docs/licensing.md`'s Flags §2 for the full citation trail (gnu.org primary sources).
  What's left is a real distribution-mechanics + notice checklist to verify per release (§6(d)'s
  same-place condition + prominent notice + LGPL license text in the shipped product), not a
  licensing blocker. Reopens RapidRAW (#69) as an adopt/fork
  candidate — but **#37 found RapidRAW doesn't actually decode HE/HE\* either** (its own rawler
  fork still rejects it, falling back to the embedded JPEG), so it isn't a shortcut past #37's own
  decoder work.
- **RapidRAW adopt/fork, resolved** — `docs/adr/0069`: **not adopted, study-only**. Checked its
  real ~583-crate dependency graph against `deny.toml`: 582 crates pass cleanly, one rejection
  (`rawler`'s bare `LGPL-2.1`, already resolved compatible per the bullet above) — real
  corroborating evidence, not a blocker either way. Architecturally incompatible regardless of
  licensing: no DAG/per-stage
  cache (opposite of Tapetum/#44's design), monolithic module structure (no Claw-style
  extension points), untyped JSON sidecar edit storage (no catalog DB). See
  `docs/research/stalk-prior-art.md` for the full RapidRAW/vkdt/Ansel findings and file:line
  citations.
