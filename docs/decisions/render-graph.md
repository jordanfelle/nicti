## Render graph (Tapetum)

Covers the stage-cached render graph itself: the bake/live boundary, the cache-key scheme, cache
tiers, crop-as-geometry, mask refine reuse, and the bake-scheduling contract it hands to Pounce.

- **Render graph**: `docs/adr/0044-stage-cached-render-graph.md` — **Proposed**, kernel-level
  decision rules measured clean on the real reference RTX 5080; the full end-to-end pipeline and
  the hero scenario's own screen-capture pass are #45's build, not this pass's. Stage order:
  `decode → demosaic (AHD) → denoise (SCUNet) → lens correction → heal/remove` (baked prefix,
  linear camera RGB) → `neutral render → AI mask bake` (a separate neutral branch, decoupled from
  live sliders) → `WB → HueSatMap → exposure → tone → vibrance → mask compose/apply` (one fused
  live dispatch) → crop/rotate/zoom/pan (an affine sample pass reading only the live suffix's
  output, structurally incapable of touching a baked or live node).
- **Cache key**: generalizes ADR-0021's flat per-stage `blake3(upstream_hash ‖ own_hash)` chain to
  an arbitrary DAG (`spikes/loaf/src/hash.rs::chain`, `graph.rs::RenderGraph::cache_key`) — a
  node's key changes iff its own params changed or any upstream node's did, proven both directions
  in `graph.rs`'s tests. Changing a live-suffix stage's params triggers **zero** bake dispatches, a
  structural graph property, not a timing coincidence. **Landed in #45** as
  `crates/nicti-pawprint::chain` (the hashing) plus `crates/nicti-tapetum::graph::RenderGraph` (the
  DAG), with `set_own_hash` added as the missing "update a node in place" API — the spike's own
  cache-key test had no way to change one node without reconstructing the whole graph.

  **Also landed in #45**: the real `RenderStage` execution trait (`crates/nicti-tapetum::renderer`)
  and the graph-driven `Renderer` that dispatches against it. A `Baked` node's `BakedExec` runs
  only on a `cache::Tier` miss; every `Live`/`Geometry` node fuses into exactly one dispatch each,
  keyed by a composite hash chaining its constituent nodes' cache keys — literally the same
  `RenderGraph::cache_key` this ADR's own decision rule #1 is about, so the dispatch-count
  invariant is a direct consequence of the already-proven graph semantics rather than a second,
  independently-argued claim. Proven against counting mock stages (no real shader exists yet):
  live-only change → 0 bake dispatches; crop-only change → 0 bake and 0 live dispatches;
  unchanged re-render → 0 dispatches of any kind; undo → a cache hit; a baked-stage change →
  rebakes exactly its `invalidated_bakes` set. `gpu.rs` (the shared `GpuContext`, adapted from
  `spikes/glint`) and `frame.rs` (`FrameTexture`, always `Rgba16Float`) are the concrete GPU
  plumbing this runs against — real wgpu, exercised against the lavapipe software adapter in CI.

  **Also landed in #45**: the concrete decode/live-suffix/geometry stages themselves
  (`crates/nicti-tapetum::{color,geometry,stages}`), wired to a real `nicti_cornea::LinearFrame`.
  Decode uploads the frame's pixel data and runs a normalize pass (black/`cblack` subtraction,
  scale to ~[0,1]); demosaic/denoise/lens/heal are plain texture-copy passthroughs (LibRaw already
  demosaiced; denoise/lens/heal have no algorithm yet, #40/#39/#51); the live suffix fuses WB
  (ratio over as-shot `cam_mul`), camera→XYZ(D50)→ProPhoto (one folded 3x3 matrix, computed on the
  CPU), exposure, a simple contrast curve, and a luma-preserving vibrance boost into the single
  dispatch this ADR's decision rule already requires, staying in linear ProPhoto RGB (the working
  space) end to end; crop is a bilinear affine sample. **No `HueSatMap`/`LookTable` bindings are
  reserved** in this pass's shader, unlike this section's own stage-order sketch above — that's
  #42's DCP-profile scope, and wiring in unused texture bindings with no real content to sample
  would be exactly the half-finished scaffolding this repo's conventions ask to avoid. Every
  kernel has a GPU-vs-CPU parity test against a CPU reference, plus one end-to-end test wiring
  the whole chain through `Renderer` and checking both dispatch counts and actual output pixel
  values. These tests skip when no `wgpu` adapter is available.
- **Cache tiers**: `spikes/loaf/src/cache.rs::Tier<V>`, a byte-budgeted LRU generic over a
  `size_of` closure, backs VRAM/RAM/disk with different budgets from the same eviction logic. A
  full-res (8280×5520) RGBA16F frame is ~349MB, a screen-res (3840-long-edge) frame is ~75MB — a
  resident N±2 screen-res window is under 2.5% of the reference machine's 16GB VRAM. **Landed in
  #45** as `crates/nicti-tapetum::cache::Tier<V>`, with the spike's own self-documented `O(n)`
  linear-scan `touch` replaced by an `O(log n)` generation-counter `BTreeMap` (the eviction/budget
  semantics are unchanged; the disk-tier codec itself stayed with #190).
- **Disk-tier compression**: zstd and lz4 both round-trip losslessly; a synthetic screen-res
  gradient compressed ~3688×/~247× respectively — explicitly not a real-photo promise (see
  follow-up #190), included only for real round-trip/timing evidence on a realistically-sized
  payload.
- **Mask refine**: `spikes/loaf/src/refine.rs::guided_upsample`, a direct port of
  `spikes/siamese/src/refine.rs` (#48/ADR-0048) onto this spike's own `Field` type — spikes don't
  depend on each other, so this is a copy. The shared `box_filter` primitive also got a GPU twin
  (`gpu.rs::run_box_filter`), parity-tested against the CPU reference.
- **Real reference-machine kernel numbers** (RTX 5080, GPU-timestamp dispatch time): fused
  live-suffix kernel 0.375ms p50 / 0.392ms p95 at screen resolution, 1.767ms p50 / 3.924ms p95 at
  full resolution — the full-res figure lands within a few percent of ADR-0016's own comparable
  45MP `live_chain` measurement, real corroborating evidence. Present/sample (crop) kernel:
  0.215-0.511ms p50, never above 1.611ms p95 even at full resolution, against a 16.7ms budget.
- **A real timing bug this pass caught**: the first bench run rebuilt the wgpu pipeline (including
  shader-module compilation) and every buffer inside the timed loop, measuring ~400ms p50 for the
  live-suffix kernel — ~1000× ADR-0016's own figure. Fixed via persistent-buffer `*Kernel` types
  (`LiveSuffixKernel`/`PresentSampleKernel`/`BoxFilterKernel`), the same pattern
  `spikes/glint::LiveChainKernel` already documents for the identical reason. Caught by comparing
  against ADR-0016's own published number rather than trusting the first result at face value.
- **Bake-scheduler simulation** (`spikes/loaf/src/sim.rs`): nearest-to-cursor-first priority, one
  serial bake worker (per ADR-0019/0016/0050's existing one-shared-device decision). Using real
  costs (decode 1.7s, denoise 50.9s per ADR-0040's full-res SCUNet measurement) plus mask bake's
  labelled hypothesis (1.0s, ADR-0048): the hero scenario's 50-image sync takes 2680s (44.7min) to
  fully bake, and **every single image the cursor reaches while walking is still stale** at a 100ms
  walk pace. This is a real finding, not a null result — full-res-first denoise cannot keep the
  bake queue ahead of a walking cursor; a screen-resolution-first denoise pass (cheaper, not yet
  measured) is needed, filed as follow-up #189.
- **Scheduling contract for Pounce (#54)**: bake jobs prioritized by `|image_index − cursor|`
  (`prefetch::priority_order`, a pure function re-evaluated on every cursor move, not a stateful
  queue Tapetum itself owns), plus a documented stale-while-baking fallback (ADR-0029/#145) while a
  bake is in flight.
- **Resolved: lens-correction placement (#191)**. Confirmed lens correction belongs in the baked
  prefix, before all of ADR-0038's color pipeline — on the channel-space argument, the only truly
  independent constraint found: CA-correction data is calibrated in camera-native R/G/B channel
  space (`nicti-cornea::LinearFrame`'s own space), and that channel identity is gone once
  `cct.rs::solve_camera_to_xyz` linearly mixes channels on the way to XYZ, so CA correction must
  precede the camera→XYZ matrix, not merely precede tone. Geometric distortion correction alone
  would tolerate running anywhere before the tone curve; it's assumed (not independently verified
  this pass) to be bundled with CA into one resampling pass, which is what would pin it too.
  **Caveat surfaced, not resolved**: ADR-0061's LRC catalog-schema mapping shows LRC's own Lens
  Corrections panel has user-adjustable manual distortion/vignette/defringe sliders, not just a
  fixed profile lookup — so lens correction's bakeability rests on the same "not a live-drag
  slider" architectural choice ADR-0050 already made for heal/remove's per-spot params, not on the
  params being lens/body/aperture-fixed as first assumed. #39 still needs to confirm this holds
  once it designs the manual-slider UX; #39's other scope (correction-data source, lens coverage)
  stays open too.
- **Open**: real-photo (not synthetic) disk-tier compression ratio: follow-up #190, blocked on #45
  producing real baked output to measure against.

## Addendum (2026-09-27, #45 PR4): real-hardware findings from the first real NEF this pipeline
ever decoded

This sandbox gained real `ref-10k` NEF access partway through #45's build (previously every test
above ran against small synthetic `LinearFrame` fixtures only). Two real findings came directly
out of that, neither of which any synthetic-fixture test could have caught:

- **Decode needs row-strip splitting.** A real Nikon Z8 frame (8280×5520) packs to a ~261.5MB
  buffer for `normalize.wgsl`'s decode dispatch. This sandbox's lavapipe (software) adapter's real
  `max_storage_buffer_binding_size` measured exactly 128MiB — a small synthetic fixture (2×2, 3×2)
  never approached that limit, so the ceiling was invisible until a real full-res file was
  decoded. `DecodeExec::encode` now loops over row-strips sized by `stages::rows_per_strip(width,
  height, max_storage_buffer_binding_size)`, each strip a separate upload buffer + dispatch,
  writing to the correct absolute row offset of the one shared full-frame output texture.
- **`cam_xyz`'s direction was backwards.** `color::cam_xyz_to_mat3` treated LibRaw's `cam_xyz`
  field as camera→XYZ; `camera_to_working_space_matrix` composed it directly with no inversion.
  Every existing test used a synthetic `cam_xyz` matrix chosen for numerical convenience, so this
  never surfaced. Run against the real file, the rendered image had a uniform, unmistakably wrong
  green color cast. Checking LibRaw's own `cam_xyz_coeff` (`utils_dcraw.cpp`, not just the header
  comment) confirmed `cam_xyz` is actually **XYZ→camera**: `cam_rgb[i][j] = cam_xyz[i][k] *
  xyz_rgb[k][j]`, composing with an XYZ input, never a camera one. Fixed by inverting
  (`color::mat3_invert`, Cramer's rule) before use. Re-rendering the same file afterward produced a
  recognizable photo with correct rough hue relationships (reddish brick, white/grey fur, black
  clothing, green foliage) instead of the uniform green cast.

Neither finding changes this ADR's Decision section — both are implementation bugs in code that
already claimed to follow it, not a design reconsideration. Included here because "real hardware
access surfaced a bug no synthetic fixture could" is exactly the kind of finding this document
exists to record, matching this file's own established practice of noting "a real timing bug this
pass caught" above.

## #47: Crop, straighten, and auto-level

See `docs/adr/0047-crop-straighten-autolevel.md` for the full record -- summarized here since this
file is this topic's "full reasoning/history" home per `CLAUDE.md`'s own convention. Straighten
(manual Ctrl-drag-a-reference-line gesture, and an automatic Canny/Hough auto-level button) composes
a rotation into the existing affine crop transform (`geometry::Affine2D::crop_and_rotate`,
`affine_for_crop`) rather than adding a new pipeline stage -- `present_sample.wgsl` needed no
change at all, since it already read a full 2x3 affine. `imageproc` (Canny + Hough, both
primitives confirmed present by reading its actual source before committing to it) was chosen over
`opencv-rust`, matching the ticket's own stated preference. The crop rectangle is a real, typed,
cached `CropParams` `StageEntry` (`coat.rs`), with an interactive overlay (resize handles, a
freeform-rotate handle, pan, and the Ctrl-drag gesture) in `nicti-pelt`; the live preview's own
canvas did not resize to the crop rect at first (see the ADR's own "Crop rectangle scope" section) --
**#272 later did this**: `RenderRequest::geometry_extent` sizes only the geometry pass, the idle
Develop view shows the cropped canvas (letterboxed by `viewport::fit_rect`), and the Crop tool (R)
shows the whole image with the overlay, while the already-existing `tile::TiledRender`/`MemorySink`
full-res export path (landed in #45 PR4) already supports an arbitrary decoupled output extent, so
crop *does* actually resize the framing at export time.

- **Auto-level degradation (#101, cross-ref)**: `docs/adr/0101-auto-op-graceful-degradation.md` (full text in `develop.md`) defines what `detect_level_angle` returning no or weak evidence must do: `NoResult` shows a hint, `LowConfidence` is skipped with a distinct hint, neither creates a history step. Implementation: #311.

## #57: the shared spine, `render_live`, and a photo-identity bug

Export needed the same graph/registry/params resolution Develop has, so they moved into
`nicti_tapetum::spine` (`build_graph`, `build_registry`, `resolve_inputs`) and `nicti-pelt`'s
`render.rs` and `bench/knead` now use it. `Renderer::render_live` was split out of `render` so a
tiled full-resolution export doesn't allocate a full-size geometry target it never reads.

Building it exposed that `RenderGraph::apply_document` recomputes every node's `own_hash` from the
document — including DECODE's, whose only "params" are the stage default. `DevelopView::
load_real_frame` had set DECODE's hash to the photo's identity with `set_own_hash`, and the next
`render()`'s `apply_document` silently reset it, so two photos of the same pixel size shared baked
and live cache keys and could be served each other's pixels. Fix: `spine::stamp_source_identity`
puts the identity into the DECODE entry of the render-time copy of the document (the stored one is
never stamped), which `apply_document` then reapplies identically every frame (no per-frame
invalidation). Regression tests: `render.rs::two_photos_of_the_same_size_never_share_cached_pixels`
and `export/jobs.rs::exports_every_photo_with_planned_names_and_distinct_pixels`, both confirmed to
fail when the stamp is removed.

## #428: the lens stage and global Defringe

Full record: `docs/adr/0428-lens-stage-ca-dng-defringe.md`. `nicti.lens` stopped being a passthrough:
`nicti-tapetum/src/slit.rs` + `shaders/slit.wgsl` resample the camera-RGB frame once, per channel (inverse
DNG `WarpRectilinear` per colour plane, red/blue lateral-CA magnification about the optical centre, then the
`FixVignetteRadial` gain evaluated at the green source position). It cannot be part of crop's pass because
crop runs after the live suffix in ProPhoto, where the channels are already mixed. `LensExec` receives the
`LinearFrame` (as `DecodeExec` does) and resolves the profile (`nicti_iris::dng::DngEmbedded`, parsing the
DNG `OpcodeList3` blob LibRaw now hands across the shim) and the automatic CA estimate
(`nicti_iris::lateral_ca`, LightCraft's estimator on a 2x-decimated copy so its +-3 px search covers +-6 px
at full resolution; roughly 0.2-0.4 s at 45 MP in release, memoised, with a goodness-of-fit gate so noise and
clipped highlights read as no CA) only on a baked-cache miss, and skips auto-CA when the
profile's planes already differ. `LensParams` serialises to `{}` at its defaults and the stage's
`impl_version` stays 0 deliberately: a NEF with default params still renders the old passthrough pixels, so
its lens hash and, through the keying-only `nicti.neutral` node, every on-disk AI alpha (#353) stay valid.

Global Defringe is a separate *live* stage, `nicti.defringe`, fused into `live_suffix.wgsl` right after the
camera-to-working matrix: a slider drag is a uniform write (no rebake, no new binding, and it never re-keys
an AI mask bake, which a baked-lens placement would). A pixel is desaturated toward its luma when it is
saturated (HSV saturation gate), inside a purple (240-360 degrees across the slider) or green (60-180)
hue window, and next to a luminance edge (perceptual-luma range over 8 compass taps `2 * long_edge / 4000`
px away). `color::defringe_pixel` is the CPU twin the shader is proven against.

Not verified: no real photo or profile-carrying DNG has been through it; the CA/defringe constants are
LightCraft's untuned values; the opcode centre/radius are taken over the decoded frame (ActiveArea/
DefaultCrop offsets ignored); no Vulkan-and-Dx12 run on the RTX 5080. AI masks and AI removal still infer
from the uncorrected decode, which is #358 (since fixed, see `masking.md`).

## #380: global Presence and post-crop Effects

Full decision: `docs/adr/0380-global-presence-and-effects.md`. Two new stages. `nicti.presence`
(global Texture/Clarity/Dehaze/Saturation) is a Live stage summed with the per-mask deltas in
`live_suffix.wgsl`, reusing the mask kernels; with no mask `MaskEngine::prepare` still builds the
clarity/texture/dehaze bases (a zero-correction `MaskFrame` over a 1x1 atlas) and every renderer --
Develop, export, rendered previews -- bakes first whenever masks are active or
`PresenceParams::needs_bases`. `nicti.effects` (post-crop vignette + film grain) is a second Geometry
node (`spine::GEOMETRY_IDS`), evaluated inside `present_sample.wgsl` in crop-normalized coordinates
(`effects::crop_norm`: inverse crop transform over the crop size, bound once per photo with the
untiled, unscaled transform by `RenderInputs::bind_effects`), so a preview, a full-size export and
every export tile show the same pattern and an Effects edit re-runs only the geometry pass (pinned by
`render.rs::an_effects_edit_only_reruns_the_geometry_pass`). The formulas are this repo's
approximation of LRC's Effects panel (no LRC to compare against); the PCG hash is pinned by reference
vectors so the WGSL copy cannot drift silently. `present_sample` is still unaudited on Dx12 (#355).

Amendment (#421, preview-scale grain): the grain is averaged over each pixel's footprint
(`effects::GrainFootprint`, up to 4x4 taps per octave plus a capped-tap gain) whenever a view is smaller
than the export, so a screen-size preview or a shrunk Develop canvas looks like the export downsampled
rather than the same lattice aliased; at export scale (`minify <= 1.001`) it is the unchanged point
sample. The Develop canvas minification is `DevelopView::set_canvas_width_px` -> `bind_effects(.., view_scale)`
and is stamped into the render's effects entry (`effects::stamp_view_scale`) so a resize re-runs only
the geometry pass. See ADR-0380's Amendment.

Full decision: `docs/adr/0432-develop-curves-grading-point-color.md`. Three new live stages (`nicti.point_curve`, `nicti.color_grade`, `nicti.point_color`), each fused into the one live dispatch and skipped when a no-op.

### 1. Three new live stages, each fused into the one live dispatch

`nicti.point_curve`, `nicti.color_grade` and `nicti.point_color` join `spine::LIVE_IDS`
(`tone_curve → point_curve` and `hsl → color_grade → point_color`), so a slider drag is a uniform or
texture write and never rebakes anything (the #428 `nicti.defringe` pattern). All three skip their
shader work when they are no-ops, so an unedited photo is bit-identical to before (pinned by tests that
compare against an untouched run).

`nicti.point_curve` is separate from `nicti.tone_curve` because a `Vec` of points cannot be `Copy` (the
parametric stage and `LiveParams` users rely on it) and because it keeps `ToneCurveParams` and its cache
keys byte-stable.

### 2. Point curves: a CPU-built LUT texture, not uniforms

`PointCurveParams { master, red, green, blue: Vec<[f32; 2]> }` in 0..1; an empty list is the identity and
serializes to `{}`. Points are untrusted, so `sanitized()` drops non-finite ones, clamps, sorts, enforces
strictly increasing x, caps at 32 and turns the identity diagonal into "nothing".

The curve is the same Fritsch-Carlson monotone spline the DCP profile tone curve uses
(`nicti_calico::tonecurve::ToneCurve`), evaluated per channel as `channel(master(x))` into a 256 x 3
`R32Float` texture (one row each for R, G, B) read with `textureLoad`, like `upload_tone_lut`. It is not
packed into `LiveUniforms`, which is already vec4-bound for the 256-entry parametric LUT. It is applied in
the same cube-root perceptual space as the parametric curve, right after it, and re-uploaded only when its
hash changes.

### 3. Color Grading and Point Color: OkLab / OkLCh on ProPhoto pixels

Both need a perceptual space whose chroma and lightness are separable, and HSV (what the HSL stage uses)
shifts hue unevenly and grades poorly. `crates/nicti-tapetum/src/oklab.rs` takes a linear ProPhoto pixel
to OkLab through **one precomputed 3×3** (ProPhoto → XYZ D50 → Bradford → XYZ D65 → LMS), a cube root and
Ottosson's M2, edits it, and returns. The existing HSL stage is deliberately **not** converted.

- **Color Grading** (`ColorGradeParams`): four wheels (shadows, midtones, highlights, global), each a hue
  in the *painted HSV wheel's* degrees, a saturation and a luminance, plus blending and balance. A wheel is
  precomputed into OkLab offsets `(dL, da, db)`; the wheel hue becomes an OkLab direction through the same
  HSV colour the UI paints, so the colour you pick is the colour the grade pushes toward. The tonal weights
  are smoothsteps on OkLab L with a split of `0.5 − balance·0.25` and a half-overlap of
  `0.15 + blending·0.5`; they sum to 1 (a test pins it).
- **Point Color** (`PointColorParams`): up to 8 `PointColorSample`s, a fixed-size array so the params stay
  `Copy`. A sample is a colour in OkLCh plus hue/saturation/luminance shifts, a variance and four ranges;
  its weight is a product of soft boxes in hue, chroma and lightness. Samples are packed three vec4s each.
- The CPU reference is `oklab::OkLabOps::apply`; `live_suffix.wgsl`'s `apply_oklab_ops` is its twin, with a
  GPU-vs-CPU parity test (`stages::tests::oklab_ops_in_the_live_pass_match_the_cpu_twin_...`).

The sample colour comes from the same small as-shot thumbnail the mask colour eyedropper uses
(`catseye.rs`), so it ignores edits already applied. It is close, not exact, on a heavily tone-edited
photo; the ranges are wide enough that it lands in the right colour family. Sampling the rendered frame
is a follow-up if that proves too coarse.

### 4. The UI

New egui widgets in `nicti-pelt/src/fur/`: `whisker_curve.rs` (drag/add/remove points, per-channel
colour, right-click reset; the point operations are pure and unit-tested; endpoints keep their x),
`iris_wheel.rs` (a painted disc, drag/click to set hue and saturation, double-click to reset) and
`widgets::band_dots` (the colour mixer's coloured band picker). The Develop panel gains a channel picker
in Tone Curve, the Color Grading section (one wheel at a time plus hue/saturation/luminance sliders, so
every value can be set precisely), and the Point Color section. The eyedropper is a fourth `Tool` in
`HealUi`, which the viewport router in `app.rs` already switches on.

### 5. LRC import

`nicti-stray`'s `develop/grade.rs` translates `ToneCurvePV2012{,Red,Green,Blue}` (flat `x, y` lists in
0..255) and Color Grading (Shadows and Highlights hue/saturation live under LRC's older `SplitToning*`
keys, Midtones and Global under `ColorGrade*`, luminance under `ColorGrade<Wheel>Lum`, shared
`SplitToningBalance`/`ColorGradeBlending`; gated by `EnableSplitToning`). A wheel with no saturation and
no luminance is not an edit even if LRC kept a stray hue. **Not translated, still in provenance:**
`PointColors` (its string format needs its own research), calibration and `CameraProfile` (#381), and the
legacy Split Toning panel on pre-grading process versions.

## #381: Calibration stage and a Look's tone curve (ADR-0381)

Full decision: `docs/adr/0381-calibration-and-lrc-profile-resolution.md`. `nicti.calibration` is a live
stage after `nicti.working_space`; its primaries are folded into the camera->working matrix on the CPU
(`color::calibrate_matrix`: each column moved in xy about D50, columns re-scaled to sum to the original
white so neutrals stay neutral), Shadows Tint is a shadow-weighted green gain in the live shader. A
Look profile's own `ToneCurvePV2012` is composed ahead of the user's master point curve in
`build_point_curve_luts` (same display-referred domain), not into the scene-linear profile tone LUT.
All constants untuned vs LRC.

**NEF lens source (#410).** Full record: `docs/adr/0410-nef-embedded-lens-corrections.md`. Nikon Z bodies embed their own correction data in TIFF tag `0xC7D5` of a SubIFD (unencrypted `Nikon\0` blob, entry 0x05 distortion / 0x06 vignette). `nicti_cornea::embedded::Walker::find_nikon_lens_info` reads it -> `LinearFrame.nikon_lens_info` -> `nicti_iris::nikon` (`parse`, `NikonEmbedded`, polynomial refit onto the existing `Warp`/`Vignette` via `fit_even`). **Opt-in and unverified**: `LensParams::nikon_profile` defaults off (omitted from the JSON, `IMPL_VERSION` stays 0) because the polynomial semantics follow ART's reading and are unchecked on a real Z8 (parity vs Adobe DNG Converter is the follow-up, which also flips the default and bumps `IMPL_VERSION`). Lateral-CA block 0x07 not decoded; lensfun deferred. Real-file test: `nicti-tapetum/tests/real_nef_lens.rs` (`NICTI_TEST_REAL_NEF_DIR`).

**lensfun fallback (#462).** Opt-in (`LensParams.lensfun_profile`, off serialises to nothing) third lens source after the DNG's own profile and Nikon's blob (#410); the file's own data wins. `nicti_iris::lensfun::LensfunProvider` matches the EXIF `LensModel` against the bundled lensfun database (crates.io `lensfun` 0.7, pure-Rust port, code LGPL-3.0-or-later, database CC BY-SA 3.0 unmodified; licence record in `docs/licensing.md`). `LinearFrame.lens_exif` (`nicti_cornea::LensExif`, read with kamadak-exif from the container: lens model, focal length, f-number, subject distance) feeds `LensSource`. The provider does not convert coefficients: it samples lensfun's own `Modifier` (distortion, TCA and vignetting composed exactly as lensfun's `ApplySubpixelGeometryDistortion`) along the centre-to-farthest-corner ray and least-squares fits `Warp`/`Vignette`. lensfun's `ptlens` distortion has odd powers of `r`, which DNG's `r²` polynomial cannot hold (an even-only fit was off by ~4e-3 of the corner distance, ~14 px at 24 MP), so `Warp` gained optional per-plane odd terms `[c1, c3]` (`f += c1 r + c3 r³`), carried through `WarpPlan`, the `slit.wgsl` uniform (the spare `zw` of each plane's second `vec4`) and the CPU twin; DNG and Nikon profiles leave them zero, so existing renders are bit-identical (`IMPL_VERSION` stays 0). Fits are checked against `WARP_TOLERANCE` (2e-4 of the corner distance, 0.7 px at 6000x4000; real fits are far tighter, worst off-ray error over the database 1.5e-6) and `VIGNETTE_TOLERANCE` (1% relative gain) and a part that does not fit is dropped, not applied wrongly. Measured over the whole bundled database at 6000x4000 (`cargo test -p nicti-iris census -- --ignored --nocapture`): 6316/6354 calibrated distortion focal lengths (99.4%) and 28315/29085 vignetting entries (97.4%) fit. Body lookup prefers the exact `"{make} {model}"` name and refuses a fuzzy match whose candidates disagree on crop factor (a "Z f" query also returns DX bodies). Limits: only EXIF `LensModel` identifies the lens, so older Nikon bodies that keep the lens in the MakerNote only get no profile; a missing focus distance is treated as infinity; lensfun's calibration belongs to the community and is unverified against LRC renders, hence opt-in; not done and tracked in #690: crop-mode frames (a DX-mode NEF from an FX body is normalised with the body's crop 1.0, about twice the correction), raw formats kamadak-exif does not sniff (RW2, ORF, CR3, RAF), an off-centre vignette, a real-NEF parity check against Nikon's embedded profile, and moving the first database parse off the UI thread. The notices the licences require at release (LGPL text, CC BY-SA attribution) are not shipped yet: #689. Untrusted-file hardening: an EXIF lens name over 160 bytes is treated as absent (the fuzzy matcher is superlinear, 1 MB took ~7 s), and `has_profile` remembers its last answer because the UI asks every frame.

**Upright (#427).** Full record: `docs/adr/0427-upright-perspective-correction.md`. CPU segment detection + RANSAC vanishing points give a virtual camera rotation as a homography applied by `present_sample.wgsl` after the crop affine; stored as angles + diagonal-relative focal in `CropParams.upright`. Focal length falls back to 28mm-equivalent until EXIF is plumbed; thresholds untuned (synthetic tests only).

## #557 / #589: the crop stays inside the straightened image

`geometry::fit_crop_to_rotated` (via `CropParams::fit_to_rotated`) shrinks the crop about its centre, keeping its aspect,
and slides it back if it was off-centre, so no corner of the rotated crop samples past the frame. Called on every angle
edit. #589 follow-ups: (1) **Upright needs no extra fit.** The ticket assumed the Upright homography, applied after the
crop affine, could still sample outside the frame. It cannot: `upright::homography_for_rotation` zooms the correction
about the centre until the whole source frame samples inside the source (corner test, 40-step bisection), and a projective
map of a convex region is convex, so every crop rect inside the (straightened) frame also samples inside it after Upright.
A first version of an Upright-aware fit was written and removed when a 3000-case sweep showed the straighten fit alone
never lets a sample out (roll/pitch/yaw up to the stored limit, focal 0.4-4x the diagonal, rotation up to 45 degrees);
`geometry::upright_never_samples_outside_a_crop_the_straighten_fit_accepts` pins the guarantee and fails if the zoom is
removed. (2) **Regrow:** the Rotate slider used to fit each step from the already-shrunk rect, so lowering the angle could
not enlarge the crop (the overlay rotate drag already fit from `start_crop`). The panel now keeps the crop from when the
slider drag started in egui temp memory (no schema or hash change) and fits every step from it
(`CropParams::with_rotation_fitted`, `develop_panel::crop_after_rotation_edit`); a keyboard nudge, typed value or reset has
no drag base and fits from the current crop as before; the drag-start crop is the ceiling. (3) **Fit on load:**
`DevelopDoc::load_real_frame` fits an old document's crop once (`fit_loaded_crop`) and records no undo step, but the
catalog's copy stays the saved baseline: the fitted crop is therefore dirty and is written back by the normal autosave.
That is deliberate (the review's confirmed defect on the first version, which made the fitted copy the baseline):
export, the grid thumbnails, prebake and the rendered-preview hash all read the catalog row and never run the fit, so
fitting only in Develop's memory would have hidden the poking crop in Develop while those paths kept showing it.
A document with no rotation, or one that already fits, is untouched and not dirty. A double-click **reset** of the angle
has no drag base and keeps the current crop (a remembered "level" rect could discard crop edits made while rotated);
dragging back to 0 restores it. The Upright regression sweep counts the cases that use a real homography (the stored
extremes mostly fall back to the identity, which is safe but proves nothing) and asserts most do.

**CPU-vs-GPU equivalence table (#538, item 1 of #433).** `nicti-tapetum/src/equivalence.rs` is a table of 139 edit closures over `LiveParams` -- each slider of each CPU-twinned live stage (exposure, tone, tone curve, vibrance, HSL per band and channel, white balance) in both directions at two magnitudes, plus a combined case -- rendered once through the real GPU live suffix and once through the `color::` twins on a fixed 32x16 image (hue sweep x lightness, a grey ramp, near-black/near-white extremes), once through the camera matrix and once through the identity matrix (after the camera matrix nothing is neutral, so the near-grey branches of HSL/vibrance only run on the second). Compared in *linear* working space, clamped to 0..1 and scaled x255 (not sRGB-encoded, so shadows are under-weighted: re-measured sRGB-encoded, `tone curve darks +1` is 7 LSB and `exposure +2` 3.9, tracked in #701): mean |d| < 0.5 LSB, max |d| <= 3 LSB. Every non-identity case must move the GPU image off the identity render (the tone curve's shadows-down and highlights-up directions are clamped to nothing by `build_tone_curve_lut`, so they are not in the table). The WB and working-space entries only prove the shader applies the 3x3 like `mat3_apply`: the matrix, the tone-curve LUT and the exposure multiplier are shared by both sides. A 1% perturbation of the CPU twin's exposure fails it. Resolved in #701: that one case (`tone shadows -1`, 3.6 LSB on a strongly out-of-gamut pixel) was the harness, not a shader difference -- the GPU reads the test image through an `Rgba16Float` texture (f16-rounded) while the twin was handed the f32 original, and the steep shadows curve amplified the rounding. The twin now takes `through_f16` input; the worst of the 278 cases is 0.27 LSB, removing the rounding reproduces the 3.607 LSB exactly, and `KNOWN_DIVERGENCES` is empty (the mechanism stays for a future real divergence). A second test, `every_render_stage_is_classified`, requires every id in `BAKED_IDS`/`LIVE_IDS`/`GEOMETRY_IDS` to be listed as Table, a named parity test (its `fn` must exist in the named source), Exempt (placeholder `BasicStage`s: demosaic, denoise) or a Gap (the count can only go down; none is recorded since #702 closed the last three). Calibration's shadows tint, Sharpen and Noise Reduction are Table stages (#702): the table has cases for each (300 cases, worst 0.35 LSB), the reference for the Detail pass is the whole-image `cpu_image` (the pointwise chain, f16-rounded like the GPU's intermediate texture, then `detail::gaussian_blur` at the NR and sharpen radii and `apply_detail_rgb`), and because the shadows tint moves the image by about one level, below the shared 3 LSB bound, its cases additionally require that the twin explain the GPU's change (max error under a third of the same render with the tint reset; removing the tint from the twin fails them). Loud failure: `test_util::required_test_gpu` panics when `NICTI_REQUIRE_GPU` is set (anything but empty/`0`) and there is no adapter; CI's windows test job sets it, locally and on the Linux job the table still skips without an adapter. Items 2 (bench regression gate) and 3 (never-crash lints) of #538 are separate PRs.
