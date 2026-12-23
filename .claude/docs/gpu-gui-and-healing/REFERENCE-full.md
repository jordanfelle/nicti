<!-- Full text of .claude/rules/gpu-gui-and-healing/REFERENCE.md before it was split into an index. NOT auto-loaded. -->

# GPU, GUI, and Healing — Quick Reference

Full reasoning/history: `docs/decisions/gpu-gui-and-healing.md`.

- **Agent control channel (#434, ADR-0434, Proposed)** -- pelt-local command table + tokened 127.0.0.1 JSON-lines socket + MCP shim; 4 slices; slice 1 (#542) built: `nicti-pelt/src/cmd.rs` (table, `CommandHost` trait, risk gate, request queue drained in `ui` and `logic`; `ui.inspect`, `view.set`, `grid.select`, `photo.rate`, `develop.get/set`, `export.open`); slice 2a (#543) built: `control.rs`, opt-in `--control[=PORT]`/`NICTI_CONTROL_PORT`, tokened 127.0.0.1 JSON-lines socket (token file `$XDG_RUNTIME_DIR/nicti-control-<pid>.json`); #647: `export.run` (Mutate into the operator's `--control-export-dir`, Destructive for a caller `destination` or `overwrite`; per-params `Command::risk_for`; collision forced to `-2`, no GPS, plain-relative `subfolder` only) + `export.status`, `develop.set` must name its `asset` (Develop's loaded photo); #649: `widgets.rs` registry (`reg`/`reg_destructive`, only when the channel is on) + `ui.widgets/click/key/drag/settle` (real egui events via `raw_input_hook`, named widgets only, no text entry, deferred settle with a deadline); destructive confirms are unnameable and ALL injected input is refused/discarded/scrubbed while the delete/Export dialog or a Copy/Sync/Save-preset/Straighten prompt is open unless `--control-allow-destructive` (#717: Enter/Space are also dropped while egui focus is on a widget the channel did not register); #649 3a: `ui.screenshot` (Read, deferred reply, PNG base64, `max_width`, no `path`); #649 3b: `crates/nicti-vibrissa` (layer 0, no GUI) = shared `wire` (handshake `mac`, token file; pelt's server uses it), `client::Session` (mutual handshake, lazy reconnect, 64 MiB reply cap) and the `nicti-mcp` stdio MCP bin (tools generated from the app's `commands`); guide `docs/agent-control.md`; #556: `develop_controls.rs` typed registry (panel `SliderSpec` + `Draft` round trip; `develop.set` writes through it, `develop.controls` lists it; #721: Basic + tone curve, HSL, grading, calibration, defringe, sharpen, NR = 74 controls, dotted field paths). #719: Ctrl+K command palette (`palette.rs`: fixed-parameter table actions + Develop control resets, fuzzy label match, greyed unavailable rows). Detail: ADR-0434.

- **GPU compute API** — `docs/adr/0016`: `wgpu` (WGSL), Vulkan backend on Windows (not Dx12 — no
  `SHADER_F16` there, Tapetum's cache tiers need f16). Measured on RTX 5080: within 2x of CUDA at
  4K/45MP. **Always dispatch as a 2D grid** (`gpu.rs::workgroup_grid`) — naive 1D overflows wgpu's
  65535-per-dimension workgroup limit. **Never a full-frame host↔device round-trip in the hot
  path** (0.8–1.5s, confirmed expensive) — baked stage output stays GPU-resident.
- **Production `GpuContext` landed in #45** (`crates/nicti-tapetum::gpu`), adapted from
  `spikes/glint`'s: one shared `wgpu::Device`/`Queue` per ADR-0016, requesting `adapter.limits()`
  (not the 256MB default) and `TIMESTAMP_QUERY`/`SHADER_F16` when the adapter supports them. Frame
  storage is `Rgba16Float` **textures** (`crates/nicti-tapetum::frame::FrameTexture`), not the
  `array<vec4<f32>>` storage **buffers** `spikes/glint`/`spikes/loaf` use — a texture format needs
  no `SHADER_F16` feature at all, so it works identically on Vulkan, Dx12, WARP and lavapipe.
- **GUI framework** — `docs/adr/0068`: **Accepted — egui** (2026-09-27, #90), on hard-gate evidence
  alone; the reference-machine benchmark pass was waived, see the ADR's Amendments. **Correction
  (2026-09-26)**: Prior-art section wrongly claimed RapidRAW uses egui/eframe — it's Tauri+React;
  doesn't change the Decision. GPUI eliminated (Windows backend has no wgpu/Vulkan path). egui wins
  (wgpu 30.0.0 match, MIT/Apache-2.0). Iced pins wgpu 27 (compat cost). Slint's GPU integration is
  cleanest but its license (`GPL-3.0-only OR LicenseRef-Slint-*`) needs its own ADR-0018 amendment
  to ship. `spikes/pelt*`/`bench/pelt/` deleted in #232; real perf validation against the actual UI
  crate tracked in #233.
- **Production UI crate: `crates/nicti-pelt`** (#241, landed) — device sharing implemented as
  `nicti_tapetum::gpu::device_descriptor_for` passed to eframe's `WgpuSetup::CreateNew` (so
  eframe's own device gets Tapetum's own limits/features, not `wgpu::Limits::default()`'s
  conservative 8192px/no-optional-features default), then `GpuContext::from_device(adapter,
  device, queue)` wraps the resulting `cc.wgpu_render_state`'s device — one real device shared
  between egui's render pass and every Tapetum compute dispatch, exactly ADR-0016's "one shared
  device" rule. Displaying a `FrameTexture` (linear ProPhoto RGB, `Rgba16Float`) needs its own
  small fragment shader (`nicti-pelt/shaders/display.wgsl`, `viewport.rs`'s `ViewportCallback`) —
  calico's `OutputSpace::Srgb.from_working_f32()` matrix + sRGB OETF (#318: the single source;
  `geometry::output_encode`'s CPU reference and export use the same matrix), with the OETF skipped when the render
  target itself is an `*Srgb` format (hardware already applies it on write then — applying it
  twice double-gammas the image).
- **Healing/removal** — `docs/adr/0050`: **Accepted** (2026-09-26, #97's reference-machine pass).
  Ships both classic clone/heal (CPU Poisson-Jacobi + `wgpu` compute-shader twin) and AI removal
  (MobileSAM+LaMa via `ort`/`load-dynamic`) as two `SpotKind` variants of one `HealStage`.
  **GPU Poisson-solve validated on real RTX 5080 hardware: 0.386ms p50 (Vulkan) vs. the <16ms/
  update target** — ~40x headroom; see #97's WSL-has-no-NVIDIA-Vulkan-ICD gotcha below. **(State
  as of #50/#97 -- #51 has since measured AI removal and resolved the LaMa question by owner
  sign-off; see the "Built in #51" bullet below.)** At the time, AI removal latency/quality was
  TBD and LaMa's Places2 license status unresolved (unreachable primary source); MI-GAN was
  investigated as an alternative and found not cleaner (same exposure). Proposed stage order for #44: after lens correction, before global
  tone, in linear space. **Model loading must follow ADR-0218**: offline inference by default, no
  telemetry, no hosted API; weight fetch only as an explicit user-initiated + checksummed
  download, never a silent auto-fetch.
  - **Built in #51 (`docs/adr/0051`)**: `spikes/groom` deleted/promoted. Classic heal = real baked
    stage `nicti-tapetum::heal` (`HealStage`/`HealKernel`/`HealExec`, `shaders/heal.wgsl`,
    `coat::HealParams`); AI removal = `nicti-groom` (`remove::RemovalEngine` → `RemovalPatch`);
    model store = `nicti-stalk::models`. **RTX 5080 (noisy shared GPU, ranges): 1 heal r=24 ≈ 1.2-2.2 ms, r=100 ≈ 3-6 ms, r=300 ≈ 8-28 ms, 10 heals ≈ 7-18 ms** (end to end) — big/many heals reach the 16 ms budget.
    **AI removal on the CPU ORT build ≈ 3-4 s — misses the <2 s CUDA-EP target**; quality checked
    on synthetic scenes only. **LaMa = on-demand download only, owner sign-off 2026-09-29.**
  - **Gotcha (#51, real hardware only)**: the heal suite passed on lavapipe + Vulkan and **failed on
    the RTX 5080 under Dx12** (Jacobi chain garbage from sweep 3; CI's Windows job is WARP/Dx12, so
    it would have failed the required check). Fixes: read inputs as sampled `texture_2d` +
    `textureLoad` (NOT `texture_storage_2d<.., read>`), write-only storage outputs, reset scratch by
    copy from a zero texture per spot, and copy each Jacobi sweep back instead of swapping roles.
    Mechanism inferred, not confirmed. **Always run new GPU kernels on the reference machine under
    BOTH backends** (`NICTI_WGPU_BACKEND=vulkan|dx12` with the cross-built `.exe`); `detail_blur`/`live_suffix`/`detail_combine` were converted in #49 (it found
    `stages::tests::full_pipeline_end_to_end...` already failing on the RTX 5080 under Dx12 **on `main`**; whole
    tapetum suite now passes there on Vulkan and Dx12), and #355 audited the rest: `present_sample` (crop) was the only other read-mode storage texture, now `texture_2d` + `textureLoad`; no `texture_storage_2d<.., read>` remains in any shader (only `heal.wgsl`'s comment). Dx12 re-run of the crop pass on the RTX 5080 still owed.
  - **Gotcha (#51)**: **Jacobi must not start from the destination** — it needs ~side² sweeps to
    smooth a blemish and we run 50-400, so a blemish over ~half the spot survived (Heal was a
    near no-op). `boundary_mean`+`init_heal` start at source + mean ring offset. GPU-vs-CPU parity
    tests can't catch this (reference shares the algorithm): keep `heal_actually_removes_the_blemish`
    (asserts the outcome, mutation-checked). Also: bound per-render work (`MAX_SPOTS`,
    `MAX_JACOBI_PASSES`) and clamp document coordinates (`COORD_LIMIT`) — documents are untrusted.
  - **Gotcha (#51)**: a finished patch isn't a params change, so `heal::stamp_removal_state` stamps
    `"removals": {spot key → patch hash}` into the heal entry the *render* sees (never the stored
    one) — that is how a patch arriving rebakes the stage; overriding `own_hash` after
    `apply_document` would thrash the memo (it resets the hash every render).
  - **Gotcha (#51)**: `RemoveJob`/`InstallModelsJob` must return `Ok(Step::Done)` on a *removal or
    download* failure and resolve their slot with the error — a `step()` `Err` makes Pounce drop
    the job without touching the slot, leaving the UI waiting forever (same rule as `DecodeJob`).
  - **Gotcha (#51)**: egui's `drag_started` fires *after* the pointer crosses the drag threshold, so
    hit-test and anchor a drag at `ui.input(|i| i.pointer.press_origin())`, not
    `interact_pointer_pos()`.
  - **Dev/test**: models can be dropped in by hand at `$NICTI_MODELS_DIR/<id>/<file>` (exact
    pinned size) with `NICTI_ORT_DYLIB` set; the real-weight tests are `#[ignore]`d in
    `crates/nicti-groom/tests/real_models.rs` (env vars listed in its header); the heal
    benchmark is `cargo test -p nicti-tapetum --release heal::tests::throughput -- --ignored`.
  - **Gotcha (#97)**: this WSL sandbox has no NVIDIA Vulkan ICD registered at all — `wgpu` here
    only reaches the software `llvmpipe` adapter (88ms p50, not real hardware), even though
    `libcuda.so`/D3D12 interop libs under `/usr/lib/wsl/lib/` give real CUDA/D3D12 access.
    `mesa-vulkan-drivers` on this distro also has no `dzn` (D3D12-translation) ICD. Fix: cross-
    compile for `x86_64-pc-windows-gnu` (`rustup target add`, needs `x86_64-w64-mingw32-gcc` for
    the linker — **and must use the rustup-managed `cargo`/`rustc`, not a Homebrew-installed one
    that shadows it on `PATH` first and has no Windows target installed**) and run the real `.exe`
    directly on the reference machine's Windows side via WSL interop
    (`powershell.exe -Command "& '<unc-path-from-wslpath--w>' --ignored --nocapture"`) — same
    pattern `spikes/retina`/`spikes/sniff` already used for their own real-hardware passes.

## #437: justified grid / GridStats (ADR-0437)

- `ViewState.stats` (`GridStats { frames, cells_built }`) pins grid frame cost to the viewport: swat test seeds 5000 photos, asserts <30 cells/frame at top and end (mutation-proved). Justified rows and date headers: no-go for now (O(n) layout vs 1M target; `cols`-based index math and `show_rows` assume fixed columns; asset width/height orientation unverified); design = chunked Pounce-built row-offset index. Detail: `docs/decisions/gpu-gui-and-healing.md`.

## Package contents

- **`spikes/glint`** (#16/ADR-0016) — wgpu-vs-CUDA measured comparison: correctness, feature/limit
  availability, throughput, dispatch overhead, host↔device interop cost.
- **`spikes/pelt` + `spikes/pelt-egui`/`pelt-iced`/`pelt-slint`** (#68/ADR-0068, deleted in #232) —
  GUI-framework research. `pelt` was the toolkit-agnostic shared fixture/math crate; each `pelt-*`
  was one candidate's virtualized-grid + loupe + custom-wgpu-viewport spike. No `spikes/pelt-gpui`
  ever existed (ADR-0068's Hard-gate-1 early exit).
- **`crates/nicti-pelt`** (#241, landed) — the production app shell: `lib.rs` (`run`, the
  `WgpuSetup::CreateNew` device-descriptor wiring), `app.rs` (`PeltApp`, view routing), `render.rs`
  (`DevelopView` — wires a `LinearFrame` through the real Tapetum pipeline; #46: owns a real
  in-memory `nicti_pawprint::EditDocument` + `StageRegistry`, `histogram`/`apply_auto_tone`
  methods, `show_before` toggle), `develop_panel.rs` (#46: the Develop view's right-side edit
  panel — Basic/Tone Curve/HSL/Detail sections, live histogram, Auto + before/after buttons; see
  `render-graph`'s own "#46 completion" bullet), `viewport.rs` (`ViewportResources`/
  `ViewportCallback`, the `egui_wgpu::CallbackTrait` display pass) and `catalog.rs` (opens a
  `nicti-lair` `SqliteCatalog`). Supersedes `spikes/pelt-egui` as the real, non-throwaway crate
  ADR-0068 points to.
  - **#31 (loupe, landed) module breakdown**: `decode_job.rs`'s `DecodeJob` — a single-chunk
    Pounce CPU-lane job (new `JobKind::Decode`) wrapping `RawDecoder::decode_linear`, generic over
    the decoder trait (not hard-coded to `LibRawDecoder`) so tests use a fake decoder rather than
    needing a real NEF file — always resolves its `ReportSlot` even on decode failure, matching
    `BackupJob`'s own established fix for the same "a poller must never wait on a slot that never
    resolves" failure mode. `loupe.rs`'s `LoupeSession` — an ordered asset-id list + cursor, a
    `nicti_tapetum::cache::Tier<Arc<LinearFrame>>` RAM cache keyed by `asset_cache_key`
    (fingerprint, falling back to `id:mtime_unix`), submits `DecodeJob`s for the cursor +/- 1 on
    every `set_cursor` and reprioritizes Pounce's background queue by distance-from-cursor; errors
    are tracked as `(identity, message)` pairs so a stale error from a since-superseded revision
    (a re-ingest fixing/replacing the file) doesn't keep blocking the new one; `cancel_all` clears
    `inflight` immediately rather than waiting on a cancelled-while-queued job's slot, which would
    never resolve at all. `render.rs`'s `DevelopView::load_real_frame(frame: Arc<LinearFrame>,
    identity)` swaps in a real decode and calls `RenderGraph::set_own_hash(DECODE, identity)` so
    Tapetum's baked-output cache doesn't collide across different real photos at the same pixel
    extent; `has_edits()` lets a caller check for a real in-memory edit before swapping (`app.rs`'s
    Loupe view blocks the swap behind an explicit confirmation if Develop has unsaved edits open
    for a *different* photo, since `develop` is one instance shared between the Develop and Loupe
    tabs — an adversarial review caught an earlier version silently discarding them). `app.rs`'s
    "Open in Loupe" button (Library view) builds a session over a folder's assets (`id`-ordered —
    real grid/filter-driven selection is #30/#242's job); the Loupe view polls every frame, shows
    the T0 embedded JPEG preview (decoded via the `image` crate, cached per asset id) while a real
    decode is still in flight — the actual mechanism behind the ticket's "< 50ms next/prev" target,
    since the RAW decode itself never hits that number (`raw-decoder` topic's own 1-2.4s/file
    measurement) — Left/Right navigate, Space toggles Fit/100% zoom (reset on every cursor move),
    drag pans while zoomed. `viewport.rs`/`display.wgsl` gained `view_scale`/`view_offset` uniform
    fields and a real bilinear `wgpu::Sampler` (replacing the old `textureLoad`, which had no
    resampling at all) so the same shader serves both Fit (aspect-correct, `fit_scale`) and 100%
    (`one_to_one_scale`) zoom; `ViewportCallback::identity(frame)` keeps the Develop tab's 1:1 mapping, now painted into
    `viewport::fit_rect` (#272: aspect-correct, the frame is the crop rect while idle) rather than stretched. The 100% pan is clamped to the image (#294, `viewport::pan_after_drag`/`clamp_pan`). `fit_scale`/`one_to_one_scale` return the identity for a zero/negative/non-finite
    extent or an overflowing ratio (#296). #295: when the frame cache has evicted a decode `develop`
    already holds (same id + identity, `loaded_revision_matches`), the loupe keeps painting `develop`'s
    frame instead of falling back to T0.
  - **#30 (virtualized library grid, landed) module breakdown**: `grid/layout.rs`'s `GridLayout`/
    `batches_for` — pure geometry (columns, visible index range, fixed 64-id thumbnail batches),
    no egui. `grid/jobs.rs` — `SnapshotJob` (one `CatalogStore::hunt_ids` scan on the CPU lane, so
    a 1M-row read never blocks the UI thread; `JobKind::Snapshot`) and `ThumbBatchJob` (8 T0
    previews per `step()`, `get_previews` batch read + JPEG decode + downsize to 256px,
    `JobKind::Thumbnail`; results accumulate in a `ThumbSlot` so cells fill before the batch ends,
    and `Drop` marks the slot done so a cancelled job never strands a poller). `grid/session.rs`'s
    `GridSession` — the id snapshot (8 MB at 1M), a byte-budgeted `Tier<TextureHandle>` (256px
    thumbnails, keyed by asset id; `refresh` drops it after ingest/sync/move since a rescan can
    replace previews), `request_visible` (queues the visible batches ± 2, cancels ones > 4 batches
    away, reprioritizes only when the window moved), `poll` (applies only the latest snapshot
    generation; uploads ≤ 32 textures/frame), `pause` (cancels batches while another view is
    showing), `set_query`/`reload`/`refresh`. `grid/view.rs` — `ScrollArea::show_rows` drawing plus
    arrow/Page/Home/End navigation, Enter/double-click to open; `app.rs`'s `show_library`
    (root + sort toolbar, collapsible import/sync/move controls), `open_from_grid` (loupe over the
    grid's own ordering; `loupe_from_grid` mirrors the loupe cursor back onto the grid) and
    `drive_grid` (live snapshot reload while an import runs, full refresh on the busy → idle edge).
    `activity.rs` folds Thumbnail/Snapshot jobs into one line. Catalog side (`nicti-lair`, schema
    V7): expression indexes `idx_asset_sort_*` + `idx_asset_root_sort_*` matching `hunt`'s ORDER BY
    term-for-term (`sort_column_sql`) so no sort needs a temp B-tree — **never add `ANALYZE`/
    `PRAGMA optimize`** without re-running `hunt_sort_uses_an_index` (with stats, a one-root
    catalog flips to scanning `root`/`volume` outer and re-sorts). Measured, 1M synthetic assets,
    release build (`cargo test -p nicti-lair --release --test scale -- --ignored --nocapture`):
    `hunt_ids` 37–270 ms (filename across all roots 1.1 s), first keyset page 0.19 ms,
    `get_previews` 64 × ~138 KB 6 ms. Not measured: real-machine grid frame time (#233).
  - **#242 (Library filter bar, landed)**: `filter_bar.rs`'s `FilterBar` — keyword (+subtree), rating
    (any / unrated / exactly N / N+ / rejected), flag (any / picked / unflagged), label (any / none /
    a name), make, model, capture-date range, filename controls (#32 added the unrated, exactly-N,
    unflagged and no-label choices; a saved rule whose rating, flag or label shape the controls
    can't express is carried verbatim via the `Custom` variants) →
    `to_filter(root_id)` → `Filter` for `GridSession::set_query`; `load_filter` is its inverse and
    round-trips a saved rule losslessly (raw date bounds, `rel_path_prefix`, and any rating shape the
    controls can't express via `RatingChoice::Custom` are carried through). Facet
    counts come from `compute_facets` (each dimension counted with its *own* filter cleared, so a
    picked model doesn't zero the others) on a worker thread (`Pending`), as do the option lists
    (`load_options`). Text fields commit on Enter/focus-loss, not per keystroke (filename is a
    `GLOB` scan). Dates are typed `YYYY-MM-DD` and compared as `YYYY-MM-DD HH:MM:SS` text — the *dashed* form
    kamadak-exif's `display_value` gives ingest (NOT raw-EXIF colons: mixing them mis-sorts at char 4); an invalid date is *no bound*, never an empty result. Save =
    `create_collection(Smart)` + `set_smart_rule`, rolled back if the second fails. `app.rs` reads
    `to_filter` even while the header is collapsed (a collapsed bar still filters) and calls
    `invalidate_options` on the import/sync/move busy → idle edge. Not verified by eye: no display
    in the dev sandbox, only unit tests over the state/query logic.
- **`crates/nicti-pelt`'s `app.rs` Folder-field feedback** (#367) — `validate_folder_input` (blank / not
  found / not a folder) + `PeltApp::import_status`, a red line under the Folder field that Import,
  Sync and Open in Loupe set instead of silently returning (also on `register_root` / listing errors).
- **`crates/nicti-pelt`'s `folder_panel.rs`** (#303) — Library left panel: roots grouped by drive
  (`drive_of` derives the drive from the path — the shell still registers every root under one
  placeholder volume, so no real volume/offline tree until ADR-0071 identity lands), drag a folder
  onto a drive → `PeltApp::submit_move_to` → `MoveJob`. Also lists still-open
  `root_move` journal rows (`attention_items`) so a `Resumed::Stuck` does not only flash once. **#334**: a `copying`/`renaming` row gets "Keep source" / "Keep destination" / "Abandon" buttons (`attention_items`, `PanelOutput.resolve` -> `PeltApp::resolve_stuck_move` -> `carry::resolve_stuck_move`); none deletes or copies files; a missing folder (or, for Keep destination, an empty/half-copied one) is refused, and the buttons wait on the same job list as starting a move. Folder rows are drag sources only: `Carry` refuses a destination inside another registered root. **#368**: click a folder row → grid root filter (`PanelOutput.select_root`, `toggle_root`; click again clears; `show_root` widens the drag source with `Sense::click`), a drive's "Import here…" button opens the native folder picker (#342) on that drive (`PanelOutput.import_from` -> `import_picker.open`; browsing subfolders of a drive without importing is not built). **#332**: `Cache::refresh` never blocks the UI thread -- the catalog read and the `mounted_drives()` probe are two independent single-flight workers (`pending.rs`'s `Pending`, shared with `filter_bar.rs`); the panel draws the last result until the new one lands, a hung drive can't delay the catalog read, `invalidate()` mid-read re-runs it right after it lands, and `show` isn't drawn ("Reading folders…") until the first catalog result.
- **`crates/nicti-tapetum`'s `heal.rs`** (#51) — the baked heal stage: `HealStage` (registry entry,
  `impl_version`), `HealKernel` (pipelines built once), `HealExec` (one render's spots),
  `RemovalPatch`/`RemovalSet`/`spot_key`/`stamp_removal_state` (AI patches), `spot_geometry` (integer
  patch geometry shared with the CPU reference). `coat.rs` has `HealParams`/`Spot`/`SpotKind`/
  `MaskRecipe`; `stages::normalize_pixels` is the public CPU twin of decode's normalize pass.
- **`crates/nicti-groom`** (#51, promoted from `spikes/groom`) — AI removal + heal-source picking:
  `sam.rs` (MobileSAM, real encoder/decoder contract, per-photo embedding cache), `lama.rs`,
  `remove.rs` (`RemovalEngine`: prompt → mask → crop → inpaint → `RemovalPatch`), `space.rs`
  (camera-linear ↔ model sRGB), `geom.rs` (resize, exact EDT, dilate/feather), `source.rs`
  (`auto_source_pick`), `real.rs` (`LazyBackend`), `job.rs` (`RemoveJob`, Pounce GPU lane),
  `install.rs` (`InstallModelsJob`, Pounce CPU lane). `tests/ort_cross_module.rs` is #179/#229's
  cross-crate `ort` regression test, moved here from the deleted spike.
- **`crates/nicti-stalk`'s `models.rs`** (#51) — the on-demand model store and pinned manifest
  (`MOBILE_SAM_*`, `LAMA`, `ORT_RUNTIME`, `ModelStore`, `RemovalModels::locate`).
- **`crates/nicti-pelt`'s `heal_tool.rs`** (#51; #272 adds `Tool::Idle`, the default -- cropped canvas, no gestures --
  and `handle_tool_keys`: R toggles Crop, Esc/Enter commit) — the Crop | Heal tool: `HealUi`, gestures
  (`handle_viewport`), panel (`show_panel`), `RemovalService` (install + backend + pending jobs).
  `DevelopView` gained `uncropped_preview`, `set_removal`/`prune_removals`, `frame_arc`/`frame_key`.
- ~~**`spikes/groom`**~~ (#50/ADR-0050) — deleted in #51; see `docs/research/groom-healing-removal.md`
  for the LaMa/MI-GAN licensing findings it produced.
- **Headless UI harness (#426)** -- `crates/nicti-pelt/src/swat/`: `egui_kittest` (AccessKit queries, input
  injection) with a ported LightCraft CPU rasteriser (`softpaint.rs`) as its `TestRenderer`, so view tests and
  PNG snapshots run with no wgpu adapter (verified with `VK_ICD_FILENAMES=/nonexistent
  NICTI_WGPU_BACKEND=vulkan`, where the existing GPU tests skip and `swat` still runs). Paint callbacks (the
  wgpu viewport) are not drawn, so anything needing render pixels stays a `test_gpu::shared()` test. To be
  findable a custom-painted widget needs `response.widget_info(..)` (grid cells have it). `DevelopView` is split
  into `DevelopDoc` (GPU-free) + `DevelopEngine`; UI that only edits params takes `&mut DevelopDoc`.
  **Gotcha**: kittest runs one frame inside `build`, before any context setup, and fonts/styles apply a frame
  later -- `swat::harness` therefore installs the theme on a discarded first frame (the app's panels panic on
  the missing `semibold` family otherwise).

## #512: idle repaint rate

An idle, empty Nicti repainted about 4.5 times a second (#409). `NICTI_REPAINT_TRACE=1` now prints, once a second to
stderr, how many frames ran and which immediate-repaint source asked for them (`repaint_trace.rs`: telemetry, `Pending`
workers, Pounce, cull; a frame none of them asked for is `unattributed`, with its gap since the previous frame and the
`ctx.repaint_causes()` seen on it). egui multi-pass relayout was ruled out (`relayout=0`). Measured on `windows-latest`
(WARP, release build, empty catalog, 15 s settle, 25-30 one-second samples), before: 4.50 frames/s = telemetry 2.00 +
`Pending` 0.50 + unattributed 2.00. Changes: the telemetry sampler reports only a *visible* change (the readout text
lives on `Sample` so the gate cannot drift from what is drawn; a reading at or above the busy threshold repaints on any
movement because `hackles::classify` uses raw values) and at most once a second; folder-panel `Source` re-reads wake the
UI only when the value changed or an invalidate was raised (the `CACHE_TTL` timer polls an unchanged result);
the idle cache-stats refresh went 1 s -> 5 s. After the first three: 3.00 frames/s (telemetry 1.00 + one follow-up frame
1-2 ms after each wake + a 1 s timer frame); with the fourth: **2.17 frames/s** (telemetry 1.00 + 1.17 unattributed,
mostly that follow-up frame), a 52% cut from 4.50. The issue's ~1 frame/s target is not reached. **Not
attributed**: why every wake is followed 1-2 ms later by a second frame whose only `repaint_causes()` are the delayed
`request_repaint_after` sites (not multi-pass; eframe's `RequestRepaint` handling looked sane). **Not measured**: the
runner's CPU/disk readouts jitter (the app's own software rendering), so the telemetry gate suppressed little there; a
quiet real machine should save more, and idle frame cost on a real GPU (the issue's step 4) needs the reference machine.

- **Display orientation (#341), Loupe done, Develop tools open** — `LinearFrame.orientation` (the RAW container's IFD0 Orientation, EXIF 1-8, `0` = none; read in `decode_linear` by `embedded::Walker::ifd0_orientation`, the same reader T2 uses). The pixels, the edit document (crop, straighten, heal spots, masks) and every render stage stay in **sensor** orientation; only the display turns, the same split export already uses (`preen::orient` rotates the finished, resized buffer). `nicti-pelt/src/view_orient.rs` (`ViewOrient`) holds the mapping, pinned pixel-for-pixel to `preen::orient::apply` by a test over all eight orientations, so screen and exported file cannot disagree. `display.wgsl` has an `orient` uniform (index 0-7, reusing a padding word; struct size unchanged) and `orient_to_sensor`; `view_scale`/`view_offset` are in *displayed* space, and orientation 0 takes the exact pre-#341 expression (bit-identical for unrotated photos). A GPU readback test draws a four-quadrant frame through the real pipeline for all eight and checks it against `ViewOrient`; breaking one shader case fails it. The Loupe (`paint_loupe_viewport`) fits, zooms and pans on `orient.display_size(rendered extent)`, so a portrait NEF fits a landscape pane by its turned size. **Not done:** the Develop tab still paints sensor orientation (`ViewportCallback::identity`), because its crop, heal and mask overlays map screen <-> image through `screen_to_image`/`image_to_screen` and also scale radii and handles by `rect.width() / source.0` style ratios that swap axes under a 90-degree turn (about 26 call sites in `develop_panel.rs`, `heal_tool.rs`, `mask_panel.rs`); `ViewOrient::screen_to_image`/`image_to_screen` are the drop-in replacements, written and tested but not yet wired. Also open: resize-cursor icons on the crop handles, and the grid thumbnails (T0/T2, already turned, #309).

- **Sidebar folder browsing (#472)** — `nicti-pelt/src/folder_browse.rs` (`list_subfolders`, `Browse`) + `folder_panel::show_browse`. Each non-`/` drive in the Library sidebar has a "Browse folders" disclosure; opening a drive or a subfolder reads its immediate subfolders on a worker (`Pending`, never the UI thread: a dead share can hang `read_dir`), shows a spinner meanwhile, and lists real directories only (symlinks and junctions are skipped so a link cannot make the tree infinite; `.hidden`, `$RECYCLE.BIN` and `System Volume Information` are left out; sorted case-insensitively; capped at 500 per folder with a note). Closing a node drops its listing, so reopening re-reads what is on disk; a read error is shown in place. A registered root is shown as "name (imported)" and not offered for import again; every other browsed folder has an "Import this folder" button, which sets the Folder field and runs the same `submit_root_job(Import)` path as typing it. The disclosure is the header's own hit-rect, so browsing never selects a folder, starts a drag or imports anything. Selecting a root opens its location in the tree once (`reveal_once`, keyed by root id, so the user's own collapsing is not undone each frame). Review fixes: a hung read shows a static "Reading…" (a spinner would repaint every frame forever, the #512 regression) and a node closed mid-read keeps that one read so reopening a hung share cannot leak a thread per click; the body only reads while the node is open (it also runs during the close animation, which re-read and cached a stale listing); entries carry their real `OsString` name next to the lossy display name (a non-UTF-8 folder browsed and imported a path that did not exist); a folder inside or around an imported root is not offered for import (`nesting_conflict`, also enforced in `app.rs`; the typed Import field still has no overlap check, pre-existing); "already imported" compares a normalised key (separators, trailing separator, `\\?\` prefix, case on Windows). Windows directory junctions are reparse points that std reports as symlinks, so they are skipped (no cycle risk, but a junctioned photo folder cannot be browsed; unverified on Windows). Not done: drag-and-drop of a browsed (unimported) folder, a "Sync" button on browsed folders that are already roots, watching the disk for changes while a node stays open, and removable-drive hot-plug refresh of an open node.
