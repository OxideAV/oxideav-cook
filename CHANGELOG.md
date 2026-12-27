# Changelog

All notable changes to this crate are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.5](https://github.com/OxideAV/oxideav-cook/compare/v0.0.4...v0.0.5) - 2026-12-27

### Other

- Require oxideav-core 0.3

## [0.0.4](https://github.com/OxideAV/oxideav-cook/compare/v0.0.3...v0.0.4) - 2026-12-13

### Other

- Repair rustdoc links and mark literal notation as code
- API hygiene: non_exhaustive public records + constructors

### Added

- `CookCookie::new` and `FlavorRecord::new` constructors plus `with_<field>` setters for building those records outside the crate.

### Changed

- API hygiene: `Error`, `SelectorFamily`, `CookCookie` and `FlavorRecord` are now `#[non_exhaustive]`, so future variants and fields are non-breaking. The internal DSP / table / decode modules were already `#[doc(hidden)]`.

## [0.0.3](https://github.com/OxideAV/oxideav-cook/compare/v0.0.2...v0.0.3) - 2026-10-23

### Other

- edition 2024, MSRV 1.95
- doc-hygiene sweep — retire the closed §3.2/§1.1 gap narratives across module docs
- registration surface names the real remaining gap — the unstaged envelope/coupling VLC trees
- README — round-450 state; narrowed tree gaps; staged-field-value caveat
- multi-frame streaming over the assembled §0.2 walk — synthetic frames to non-silent 16-bit PCM
- §0.2 pre-spectral frame walk — head fields, envelope injection, budget rule, categories, spectral+pan split
- subband geometry is 20 lines per coded band (dim_lo × dim_hi = 20 for every category)
- §2.2 stage-2 refinement walk — vendor real-frame categories reproduced 34/34 on all three traced frames
- consume docs rounds 9/10 — 0x8d0c tables are the §4.3 pan coefficients; vendor live-frame observation tables
- fix frame doc intra-links to the exported imlt/Synthesizer items
- README — reflect assembled §3→§5 chain + honest read-layout blocker
- correct the stale frame-body blocker narrative (codebooks recovered)
- add decode_frame_spectrum_assigned — value-array to routed mono/stereo spectrum
- pin the recovered N=1024 MDCT + §4.3 coupling tables to their closed forms
- vendor the staged §2.2 category-assignment constants table
- mark internal DSP/table/decode surface #[doc(hidden)] for semver-checks
- drive the full chain from the computed §2.2 categories to PCM in entropy_to_pcm
- recover + wire the §2.2 category-assignment / bit-allocation loop (cook.dll!0x4800) — the last routing GAP
- wire the framework codec registry + dual-API make_decoder
- assemble entropy -> spectrum -> audible PCM (frame_decode) modulo the §2.2 category-assignment GAP
- wire the recovered N=1024 long-transform window into §5 synthesis
- apply the recovered §4.3 coupling rotation table — mirror-pan split with vendored values
- wire the pinned §3 spectral band decode — codebook-by-category, magnitude digits, out-of-band sign bits (provenance/07 items 1-3)
- wire the §3.1 level→value reconstruction — 0x8fc8 expectation rows + sign/gain assembly (provenance/07 item 2)
- vendor the round-7/8 staged tables — runtime N=1024 MDCT window/twiddles, §4.3 coupling pan pairs, and the 0x8fac/0x9150/0xa148/0x8fc8 dequant tables
- add CI / crates.io / docs.rs / MIT-license badges
- document round — §3.2 codebook recovery + VLC walk + digit bridge
- wire typed runtime-window-builder const accessors (0x8c20)
- bridge the §3.1 VLC walk to §2.2 per-coefficient quantised digits
- wire the §2.2 per-category bit-cost LUT (0x8f38)
- wire typed iMDCT rotation-coefficient accessors (0xa1b0)
- implement the §3.1 spectral Huffman VLC walk (cook.dll!0x3a50)
- vendor §3.2 spectral codebooks + §2.2 cost LUT + 0xa1b0 rotation + window-builder consts
- O(N log N) inverse MLT — DCT-IV fold + odd-bin FFT, definition-equal
- README — §5 synthesis back end + §1.1 real-data finding
- Driver::synthesized_call — resume-from-blocker RADecode analog
- post-entropy synthesis backend — FrameSpectrum → per-call PCM
- frame → per-call PCM carry buffer — validator cadence assembler
- PCM emission stage — 16-bit LE conversion + stereo interleave
- §5 streaming synthesis engine — iMLT → window → gain → overlap-add
- §5 inverse MLT closed form — definition-level iMDCT + forward companion
- §5 full Princen-Bradley window — mirror completion of the stored half
- README + CHANGELOG — §2.2 index decomp, §4.1 coupling control, §5 output stage
- §5 window_and_gain — compose per-block windowing then §1 gain
- §5 output stage — MDCT windowing + overlap-add + mix weights
- §4.1 joint-stereo coupling-control read (mode dispatch + fixed-width index)
- §2.2 division-free quantiser-index decomposition (0x8fac reciprocal-multiply)
- README + CHANGELOG — post-entropy reconstruction → iMDCT-input pipeline
- frame-body integration — post-entropy → iMDCT-input spectrum, mono/stereo routed
- §4.2 joint-stereo decouple — coupled spectrum → L/R via mirror rotation
- §3.1 post-entropy per-band/spectrum reconstruction toward iMDCT input
- README + CHANGELOG — §2.2 quantiser closed form + §3.1 dequant/grouping
- §3.1 per-band symbol/coefficient grouping arithmetic
- §3.1 dequant scale triple + spectral-coefficient assembly
- §2.2 full per-band quantiser closed form (clip·round·divisor)
- frame-body orchestrator — drive §0–§3 walk to the §3.2 BSS blocker
- §1.2 gain-envelope expansion + time-domain application
- §2.1 subband → spectral-coefficient-range geometry
- gain-control envelope (frame-syntax part 1) — segment count + sqrt(2) gain ladder
- MSB-first big-endian frame bit reader (spec/05 §0.1)
- wire round-5 backend frame-syntax codebook geometry + joint-stereo rotation (spec/05 §2.2/§3.1/§4.2)
- bridge per-category gain index to shared 2^(k/2) scale ladder
- refresh to current status, drop per-round changelog cruft
- type the RAGetFlavorProperty property-ID dispatch (spec/01 §4.2)
- type the RealAudio codec SPI export surface (spec/01 §2)
- typed joint-stereo / coupling-mode classification of the two flavor selectors (spec/02 §1)
- per-band gain magnitude (bias + |sample| * step) + level-count clip (cook.dll!0x69f0)
- typed accessors for the 11-entry averaging-divisor table (cook.dll!0xa7a8)
- Add typed MDCT half-window accessors (mdct module)
- RADecode flags decode/observe gate — observe path implemented (zeroed overlap-add output)
- typed exponent-indexed accessors for the two 127-entry ladders (0x91fc 2^k / 0x93f8 2^(k/2)) + audit-#15 sub-pointer reconciliation
- typed LUT accessor for cook.dll!0x8c40 (51 → 0..=19)
- drop release-plz.toml — use release-plz defaults across the workspace
- typed playable / sentinel discriminator + RAGetNumberOfFlavors* constants
- typed Descriptor::recover_samples_per_frame accessor
- structural geometry validation guard
- wire per-category gain/quantiser parameter bundle
- Round 10: per-call Driver orchestrator + decode_call entry point
- Round 9: RADecode call-sequence session state
- Round 8: per-RADecode sub-packet split + PCM offset accounting
- Round 7: typed selector-family classification + per-family GAP errors
- Round 6: per-buffer XOR descramble + CommonMode toggle
- Round 5: cookie→flavor multi-match API + iter walker
- Round 4: wire-level real-stream cross-check against FUN_RM_32.rm
- Round 3: wire validator-confirmed open-time decoder geometry
- release v0.0.2 ([#3](https://github.com/OxideAV/oxideav-cook/pull/3))
- Round 2: vendor 8 extracted DSP tables with self-validating loaders
- Round 1: flavor geometry table loader + extradata cookie parser
- Round 0 — clean-room rebuild scaffold (orphan master)

### Changed

- edition 2024, MSRV 1.95.

### Added

- README: full round-450 overhaul — status, the §0.2 walk, the stage-2
  validation, the narrowed envelope/coupling tree gaps, the open
  questions list, and a recorded caveat on the round-9 staged field
  values (staged seeds vs stack-captured `v[0]`; no wire sub-packet
  parses under the pinned layout with the staged values — the field
  widths/order and the stack captures are unaffected).

- **Multi-frame streaming test over the assembled walk**
  (`tests/frame_walk_stream.rs`): five synthetic 93-byte stereo frames
  in the traced packet-2 shape decode frame after frame through
  `decode_frame_body` (budget rule, live categories, §4 pan split) and
  stream through the recovered-window synthesis engine into real,
  non-silent 16-bit PCM (the 680-line ↔ hop-512 block cadence is a test
  arrangement — the vendor kernel cadence stays the recorded GAP);
  plus a 200-buffer pseudo-random robustness sweep (typed errors only,
  never a panic) and a per-band-gain scaling check.

- **§0.2 pre-spectral frame walk — the round-9 wire order, end to
  end.** `frame::read_frame_head` reads fields 1–4 (sub-packet flag,
  coupling mode flag, `Ncoupband` fixed-width coupling indices, 6-bit
  envelope seed); `frame::decode_frame_body` continues through the
  field-5 envelope values (injectable — `frame::EnvelopeInjection`
  carries a captured `v[]` + cursor, as staged for three real frames),
  the 7-bit frame scalar, the §2.2 allocator with the round-9 budget
  rule `budget = bit_limit − cursor`, the computed categories, the §3
  codebook-by-category spectral read over the 20-line band geometry
  and the §4 pan split — validated by a synthetic 93-byte stereo frame
  shaped exactly like traced packet 2 (scalar at bits 172..179, budget
  565, categories == the live capture, bit-exact total consumption).
  `frame::FrameLayout` carries the per-flavor §0.2 parameters
  (`validated_stereo()`: `Nb = 34`, `coupling_bits = 4`,
  `Ncoupband = 16`, `M = 128` from `tables/live-frame-params.csv`;
  `for_flavor_geometry` refuses untraced flavors) and
  `frame::CouplingMap` makes the unpinned §4.1 coupling band range an
  explicit input (default hypothesis `start 2 × 2 subbands = 32 + 2 =
  34`, flagged). `FrameBitReader::skip_bits` added; the reader state
  offsets follow the round-9 correction (`+0x47ac..+0x47b8`).
- New typed gap/validation errors: `EnvelopeValueTreeUnavailable` (the
  31-entry envelope VLC tree family at `backend+0x44c8` is not among
  the staged tables — the narrowed successor of the retired
  `SpectralCodebookBytesUnavailable`), `CouplingIndexTreeUnavailable`
  (field 3b's VLC branch), `FrameLayoutUnknown`, `FrameCursorOutOfRange`
  and `CouplingMapMismatch`.

- **§2.2 Stage-2 refinement walk — the vendor's real-frame category
  output reproduced bit-exactly.** `category_assignment::refine_categories`
  replaces the uniform-only `refine_uniform` with the mechanism docs
  round 9 traced on three real frames (`provenance/09` §3): the walk
  enumerates unit offset steps below the Stage-1 base, per step the
  even-`t` parity class of `t = K + off − v[b]` changes one category
  finer in ascending band order (clip-absorbed bands are not
  candidates), each candidate spends one of the `M − 1` steps, and a
  candidate applies only while `Σcost + Δ <= 2 × budget − 6` — the
  `0x8f38` cost LUT being denominated in **half-bits**
  (`REFINEMENT_TARGET_FACTOR = 2`; `REFINEMENT_CAP_SLACK = 6`, fitted
  against the live frames with its `{5, 6}` window recorded). Validated
  against the staged captures (`tables/live-frame-allocator-io.csv`):
  all three frames' 34 categories reproduce exactly (frames 16/17 stop
  mid-sweep), the landing totals are the documented 1124 / 1130 / 1126
  against `2 × budget` = 1130 / 1138 / 1134, frame 2's Stage-1 offset is
  the documented −3 with the documented sweep sizes 14/16/15/17/13 and
  sweep-1/2 memberships, and every synthetic `provenance/08` probe
  (flat M-bound upgrades, over-budget base unchanged, non-flat base)
  still reproduces. `assign_categories` now refines non-flat inputs
  (previously returned the base unchanged); new `total_cost` helper.
  `refine_uniform` removed (subsumed).

### Changed

- `codec::CookDecoder::receive_frame`'s typed unsupported message (and
  the registration-surface docs) now name the actual remaining gap —
  the unstaged envelope / coupling-index VLC trees — instead of the
  round-8 "stack-resident allocator inputs" narrative those captures
  have since closed.
- **The §1.1 "gain envelope" wire reading is withdrawn (round 9).** The
  head worker `cook.dll!0x4b50` performs one 6-bit read and `Nb − 1`
  VLC reads and nothing else, and the array it fills is the allocator's
  `v[]` — there is no segment-count field and no `{position, gain
  index}` records (this crate's own real-stream data had flagged the
  old reading: 12 of 144 call heads biased negative under it; re-read
  under §0.2 the head bits are the sub-packet flag and coupling mode
  flag, and the wire statistics fit — pinned by a rewritten realstream
  test). Removed `gain::read_segment_count`, `SEGMENT_COUNT_FIELD_BITS`,
  `SEGMENT_COUNT_BIAS`, `Error::GainSegmentCountUnderflow`, and the old
  `frame::decode_frame_body(frame, channels, subband_count)` /
  `frame_body_prefix` / `FrameWalk` prefix walk. The `gain` module
  keeps the ladder resolution and the §1.2-shaped profile primitives
  as caller-input DSP; whether this flavor carries a time-domain gain
  envelope at all is open (spec/05 §1.2).
- `spectral::coupling_table_len` / `coupling_control::coupling_table_len`
  corrected to `(1 << coupling_bits) − 1` (the round-9/10 table
  extents; the traced width-4 indices stay `0..=14`).
- **Subband geometry: 20 spectral lines per coded band.** The staged
  per-category vector dimensions satisfy `dim_lo × dim_hi = 20` for
  every category (`{2,2,2,4,4,5,5}` × `{10,10,10,5,5,4,4}`), so
  `SubbandGeometry` now maps band `b` to lines `[20·b, 20·b + 20)`
  (`LINES_PER_BAND`, `MAX_SUBBANDS = 51 = floor(1024 / 20)` = the
  `0x8c40` LUT length); `band_symbol_count(b, dim_lo) == dim_hi` is
  pinned for every category, and the live `Nb = 34` covers 680 of the
  1024 transform lines. The previous reading of the `0x8c40` LUT as the
  per-band start line (bands 0..11 one line wide, 20 subbands = 15
  lines) is withdrawn; `subband_start_line` / `subband_line_range` /
  `SUBBAND_START_LINE_LUT_RVA` / `SUBBAND_IDENTITY_RUN` removed
  (`SUBBAND_CATEGORY_LUT_RVA` names the LUT head). Synthetic tests now
  encode full 20-line band vector groups.
- **Round-9/10 docs consumption — the `0x8d0c` tables are the §4.3
  joint-stereo pan coefficients, not MDCT windows.** The docs
  workspace's round 10 (`provenance/10-cook-coupling-pan-label.md`)
  withdrew the "five Princen-Bradley window prototypes" label this crate
  vendored as `tables/mdct-windows.csv`: the range has exactly one
  consumer in the image (the §4.2 stereo split at `cook.dll!0x3e96`),
  the round-9 ablation shows zero-filling the `coupling_bits`-selected
  row moves 3060/4096 PCM bytes of a real frame while the other four are
  bit-inert, and the row extents read from the `0x8ee8` dispatch array
  are `(1 << w) - 1` for `w = 2..=6` (the old 64-row carried one
  spurious trailing `0.0`). Vendored as `tables/coupling-pan-coeffs.csv`
  (119 f32; loader `tables::coupling_pan_coeffs`, constant-power
  identity validated to `< 1e-6` on all 119 values), exposed through
  the new `coupling::CouplingPanWidth` selector (`from_bits`, `bits`,
  `table_len = (1 << w) - 1`, `rva`), `coupling_pan_table(width)`,
  `coupling_pan_pair(width, j)` and `split_coupled_recovered(c, width,
  j)`; `reconstruct::decouple_stereo_recovered` and
  `frame_decode::FrameCoupling` (new `pan_width` field) now select the
  §4.3 table by the stream's coupling width. New typed
  `Error::CouplingPanWidthUnsupported`.
  - **Removed** the window-role API built on the withdrawn label:
    `mdct::MdctWindowLength`, `mdct_half_window`, `mdct_full_window`,
    `MDCT_WINDOW_COUNT` / `MDCT_WINDOW_TABLE_RVA` /
    `MDCT_WINDOW_TABLE_END_RVA`, `tables::mdct_windows` /
    `MDCT_WINDOWS_TOTAL_LEN` / `MDCT_WINDOW_ROW_LENS`,
    `Synthesizer::from_stored`, and `Error::MdctWindowLengthUnsupported`.
    `output_stage::apply_window` / `windowed` / `window_and_gain` take
    the apodisation window as a `&[f32]` slice (the runtime-built
    window — `mdct::long_full_window_unit` for N = 1024).
  - **Removed** the superseded "§4.3 recovered rotation table" API
    (`coupling_coefficient_table`, `coupling_coefficient`,
    `COUPLING_RECOVERED_BITS/LEN`) that de-permuted the round-8
    init-built 256-pair rotation buffer through its bit-reversal index
    as the pan table. Those two tables stay vendored
    (`tables::coupling_rotation_coeffs` / `coupling_index_permutation`)
    as recovered numeric facts whose consuming stage is unpinned; their
    quarter-turn `cos/sin` structure is still pinned by a test.
- Vendored the round-9 observation tables: `tables/frame-read-layout.csv`
  (the §0.2 pre-spectral wire field order; loader
  `tables::frame_read_layout`), `tables/live-frame-params.csv` (the
  three traced real frames' scalars — bit limit 744, bits consumed,
  envelope seed, 7-bit scalar, coupling flag, `Nb = 34`, budget,
  `M = 128`, `idx_list_len = 127`; loader `tables::live_frame_params`)
  and `tables/live-frame-allocator-io.csv` (the real 34-band `v[]` /
  `cat[]` allocator I/O of those frames; loader
  `tables::live_frame_allocator_io`), plus the refreshed
  `tables/category-assignment-params.csv` (19 rows: the round-9
  live-frame identities added — `budget = bit_limit − bit_cursor`,
  `Nb = 34`, `M = 128`, `len(idx[]) = M − 1`; the two symbolic rows are
  carried as `tables::CategoryAssignmentParam::Symbolic`).

- **Corrected the stale frame-body blocker narrative.** The §3.2
  spectral codebook code/length bytes — once the file-image GAP the
  `SpectralCodebookBytesUnavailable` variant was named for — were
  recovered and are now vendored + wired; given a per-band category list
  the §3 read runs end-to-end. The frame-body walk's honest remaining
  blocker is the **pre-spectral read layout** that reaches §3 on a real
  frame: which recovered codebook the §1.2 gain-index / §2.2
  quant-index VLC reads select, and how the category-assignment value
  array `v[]` is formed from the bitstream — neither pinned by `spec/05`.
  Reworded the `Error::SpectralCodebookBytesUnavailable` doc, the
  `frame` orchestrator docs, and the `Driver` docs accordingly; the
  variant name is retained for API/back-compat (no behaviour change).
- Marked the crate's internal DSP / table / decode-session public surface
  `#[doc(hidden)]` (35 modules + their crate-root re-exports, plus the
  internal `flavor` helpers) so `cargo-semver-checks` no longer treats
  Cook internals as stable API; the visible surface is the `codec`
  registration path (`make_decoder` / `register` / `register_codecs` /
  `CookDecoder`), `CookCookie` (+ `flavor::FlavorRecord`), and the
  crate-root `Error` / `Result`. Attributes/comments only — no
  visibility, signature, or behaviour change.

### Added

- **`decode_frame_spectrum_assigned` — the value-array → routed
  mono/stereo spectrum bridge.** Threads the recovered §2.2
  category-assignment loop through the mono/stereo channel routing in a
  single call: it computes the per-band category list from
  `(values, budget, refinement_bound)` and then routes through
  `decode_frame_spectrum` (mono spectrum, or the §4.3 recovered coupling
  decouple for stereo). Previously the assigned path existed only for the
  mono `decode_spectrum_assigned`; the stereo route required computing the
  category list by hand. Cross-checked against the explicit-category path
  for both channel counts.
- **Closed-form validation of the runtime-recovered N=1024 MDCT tables
  and the §4.3 coupling rotation table.** New unit tests pin the vendored
  buffers to their generating identities (analysis on the extracted
  numbers only): the pre/post-rotation twiddles are the MDCT rotation
  `(cos, sin)(π·(k+¼)/1024)` on the unit circle; the long apodisation
  half-window is the scaled half-cosine `(1/√512)·cos(π·k/1024)` (peak
  `1/√512` at tap 0, zero at tap 512); and the de-permuted coupling
  coefficient table is the quarter-turn sweep `cos(j·π/256)` over the
  first 256 slots and `sin(r·π/256)` over the second 256 — the §4.2
  mirror-pan angle law. These strengthen the earlier qualitative shape
  checks to bit-precise identities.
- **Vendored the staged §2.2 category-assignment constants table**
  (`tables/category-assignment-params.csv`, algorithm `cook.dll!0x4800`)
  with a typed named-scalar loader (`tables::category_assignment_params`
  / `category_assignment_param`). The `category_assignment` module's
  constants (`K = 32`, offset start `−32`, the six bisection steps, the
  `0..=7` clip, `cost[7] = 0`, the `+0x28` refinement-bound field) are
  now bit-locked to the vendored table by cross-check tests instead of
  living only as retyped literals.
- **§2.2 category-assignment / bit-allocation loop recovered and wired
  (`cook.dll!0x4800`).** The new `category_assignment` module implements
  the routing piece that turns the per-band value array `v[]` and the
  frame bit budget into the per-band spectral category — categories are
  computed in-decoder, never transmitted. The **base pass** is the
  `provenance/08` formula `cat[b] = clip((32 + off − v[b]) >> 1, 0, 7)`
  with the global offset chosen so the total `0x8f38`-LUT cost best
  matches the budget; the exact landing rule is pinned to the documented
  `K = 32` (refine one category finer while `total_cost + K < budget`),
  cross-checked against the reference decoder's own `cook.dll!0x4800`
  output across a fine budget sweep and flat / non-flat / `Nb`-varied
  inputs (every unit-test expectation is the validator's output). The
  **Stage-2 ±1 refinement** is implemented for the validated
  uniform-under-budget regime (`refine_uniform`: upgrade the lowest-index
  bands one category finer, `M − 1` total, most-recent-first index list);
  the non-flat priority interleave and over-budget reclaim order that
  `provenance/08` records as only partially characterised are left
  unrefined rather than fabricated. `frame_decode::decode_spectrum_assigned`
  computes the category list from `(values, budget, refinement_bound)` and
  decodes in one call, closing the last routing GAP between the quantiser
  indices and the codebook-by-category §3 band decode. 12 + 3 tests.

- **Framework registry wiring + dual-API `make_decoder`.** The new `codec`
  module registers the Cook decoder into `oxideav_core`'s codec registry
  (`register` / `register_codecs`, via `oxideav_core::register!("cook", …)`)
  under the RealMedia `cook` fourcc and the Matroska `A_REAL/COOK` id, and
  exposes the historical direct factory `make_decoder(params)` (the
  workspace dual-API convention). `CookDecoder` parses/validates each packet
  through the wired front end and surfaces the single remaining blocker —
  the §2.2 category-assignment loop — as a typed
  `oxideav_core::Error::Unsupported` on `receive_frame`, rather than emitting
  fabricated audio. 7 tests cover the factory, registration, tag resolution,
  and the honest-blocker behaviour.

- **`frame_decode` + end-to-end entropy → spectrum → audible PCM.**
  `decode_spectrum` walks the §2.1 subband geometry and runs the pinned §3
  entropy read per band (codebook-by-category, magnitude+sign, expectation
  reconstruction) straight into each band's coefficient range;
  `decode_frame_spectrum` routes mono/stereo through the recovered §4.3
  coupling split. A new `tests/entropy_to_pcm.rs` drives a Cook-format
  entropy bitstream all the way to 16-bit PCM through
  `Synthesizer::with_recovered_long_window`, asserting real energy-bearing
  output and exact silence for an all-empty frame. The **per-band category
  assignment** (the bit-allocation loop `cook.dll!0x4800`, algorithm
  unpinned), the gain-segment record VLC, and the §4.1 coupling-band
  boundary derivation are the remaining bitstream GAPs, supplied as explicit
  function inputs — so a real RA Cook packet is decodable end-to-end modulo
  the category-assignment loop.

- **Recovered N=1024 long-transform window wired into synthesis.**
  `mdct::long_full_window` mirror-completes the recovered 513-tap
  apodisation half-window about its peak (integer grid, `W[n] =
  half[|n-512|]`); `mdct::long_full_window_unit` rescales it by √512 to the
  unit-TDAC convention the `Synthesizer` consumes (the vendor folds a
  `1/√512` MDCT normalisation into its window; this crate's `imlt` carries
  the normalisation inside the transform instead).
  `Synthesizer::with_recovered_long_window` builds the hop-512 engine over
  it — the former frame-length-window GAP input is now the vendor's own
  recovered taps. Tests pin the mirror completion, the unit hop-512 TDAC
  identity, and end-to-end perfect reconstruction of a random source at hop
  512.

- **§4.3 coupling decode over the recovered rotation table.**
  `coupling::coupling_coefficient_table()` de-permutes the two recovered
  buffers (256 unit-circle pairs + the bit-reversal index, builder
  `cook.dll!0x40a0`) into the logical `coef[0..512]` the §4.2 mirror split
  reads; `coupling_coefficient` / `coupling_pan_pair` /
  `split_coupled_recovered` and `reconstruct::decouple_stereo_recovered`
  apply it, so the §4.3 coefficient values are no longer a caller-supplied
  GAP input. Tests pin the recovered structure numerically (cos-then-sin
  ramp, full-steer endpoints, ≈unit pan energy across all 512 indices) and
  the whole-band split against the vendored pairs.

- **`spectral_decode` — the pinned §3 band decode (provenance/07 items
  1–3).** `codebook_for_category` wires the *"codebook = category"* identity;
  `BandCategory` types the category-7 empty-band sentinel (`0x46c0`
  early-out, emits zeros and reads nothing); `decode_vector` reads one VLC
  codeword, peels the category's `dim_lo` magnitude digits, and reads **one
  out-of-band sign bit per non-zero digit** (the item-3 resolution of the
  duplicate-codeword "escape": sign multiplicity, no literal escape);
  `decode_band` / `decode_band_coefficients` run whole bands to
  reconstructed coefficients through the expectation rows. Tests pin the
  identity map, the sentinel, sign-bit consumption (zero digits read no
  bit), the closed-form reconstruction, over-coverage truncation, and the
  observed `dim_lo × dim_hi = 20` identity of the two staged dimension
  tables (a recorded docs nuance vs provenance/07's per-band-line-count
  reading of `dim_hi`).

- **`expectation` — the §3.1 level → signed-value reconstruction
  (provenance/07 item 2).** `expectation_magnitude(category, level)` is the
  typed `[level*4 + row_base]` read of the dequantiser `cook.dll!0x4600`'s
  expectation branch over the `0x8fc8` table (stride-14 `[category][level]`
  layout, empirically pinned from the staged values); `dequantise_level`
  assembles the pinned closed form `value = sign × magnitude × band_gain`
  with the `0xa148` sign convention (bit 0 → +1, bit 1 → −1). Levels beyond
  the category's `level_count` clip bound raise the new typed
  `Error::ExpectationLevelOutOfRange`. The `0x9150` scale-selector semantics
  of the sibling codebook branch stay a recorded gap.

- **Runtime N=1024 MDCT window/twiddles + §4.3 coupling tables vendored —
  the last two #158 runtime gaps closed on the data side.** The docs round-8
  `ud 0.3.0 --call` chain drove the vendor decoder's `RAOpenCodec` →
  `RAInitDecoder` with the real `FUN_RM_32.rm` cookie and transform-size
  `+0x06 = 2` (N = 1024) and dumped the heap buffers the init built:
  `tables/mdct-window-1024.csv` (513-tap apodisation half-window, peak
  `1/√512`), `tables/mdct-twiddle-{cos,sin}-1024.csv` (512 unit-circle
  rotation twiddles), `tables/mdct-sine-1024.csv` (1024-entry raw kernel
  buffer), `tables/coupling-rotation-coeffs.csv` (256 unit-circle
  `(cos θ, sin θ)` §4.3 pan pairs) and `tables/coupling-index-permutation.csv`
  (512-entry bit-reversal index). Each loader asserts its `.meta` validation
  note at parse time; tests additionally pin the hop-512 TDAC constancy of
  the mirror-completed window and the 9-bit bit-reversal involution.
- **Round-7 static dequant tables vendored** (`quant-index-reciprocals` =
  `ceil(2^20/(level_count+1))` at `0x8fac`, `spectral-dequant-scale` at
  `0x9150`, `sign-lut` at `0xa148`, and the 98-value `category-expectation`
  region at `0x8fc8`), replacing spec-quoted constants as the source of
  record; cross-check tests pin the previously arithmetic-recovered
  `INDEX_RECIP` and spec-quoted `SIGN_LUT` / `DEQUANT_SCALE_NONZERO` against
  the vendored bytes. The `category-expectation` loader reconstructs the flat
  RVA order from the staging CSV's 0.0-delimited rows and asserts the
  empirically-pinned stride-14 `[category][level]` layout (row `r`'s non-zero
  run is exactly `level_count[r]` long and strictly increasing).

- **§3.2 spectral codebooks recovered — docs-gap #1775 closed on the data
  side.** The docs Extractor round 6 dumped the runtime-built-in-BSS
  codebook code/length bytes by driving the vendor decoder's own
  `RAInitDecoder` in the univdreams sandbox. Vendored into the crate
  (`tables/spectral-codebook-{codes,code-lengths}.csv`) with `OnceLock`
  loaders and tests pinning the per-codebook symbol counts, code-fits-length,
  the `.meta` Kraft sums, and the proper-prefix-code property of the distinct
  codewords. Four sibling tables landed with them: the `0x8f38`
  category-cost LUT `{52,47,43,37,29,22,16}`, the `0xa1b0` iMDCT rotation
  table (74×5 flat facts), and the `0x8c20` window-builder consts
  `{2.0,0.25,π,0.5}`.
- **`codebook` — the §3.1 spectral Huffman VLC walk (`cook.dll!0x3a50`).**
  `SpectralHuffman::for_codebook` builds a read-until-match lookup from the
  recovered (code, length) pairs; `decode_symbol` reads MSB-first through
  `FrameBitReader` and emits a symbol on the first codeword match.
  Escape-style duplicate max-length codewords resolve to their first symbol
  (`is_escape_symbol` exposes the multiplicity). Tests round-trip all 1301
  symbols across the seven codebooks through a real bit reader.
- **`spectral_decode` — entropy → per-coefficient quantised digits.**
  Composes the VLC walk with the §2.2 division-free index decomposition
  (`index_decomp`, radix = `level_count + 1`): `decompose_symbol` peels a
  packed symbol into its `dim` base-radix digits; `decode_band_digits` runs
  a whole band; `natural_codebook_for` confirms `radix^dim_lo` equals each
  codebook's symbol count. The digits are the caller `values` input for
  `reconstruct_band`.
- **`transform` — typed `0xa1b0` iMDCT rotation-group accessors** (74 groups
  of 5 f32, stride `0x14`, selector base group 2 = `0xa1d8`); the kernel's
  use of them stays a no-closed-form GAP.
- **`bit_alloc::category_bit_cost`** — the typed `0x8f38` per-category
  bit-cost lookup for the §2.2 allocation loop.
- **`mdct::window_builder_consts`** + per-role accessors for the runtime
  window builder's `{2.0,0.25,π,0.5}` const inputs; the runtime window/twiddle
  values stay a decode-time GAP.
- New typed errors: `SpectralSymbolOutOfRange`, `SpectralVlcNoMatch`,
  `TransformRotationGroupOutOfRange`.
- `imlt::imlt` — the **`O(N log N)` inverse MLT** for power-of-two
  sizes (the codec's frame sizes 256/512/1024, spec/02 §1), falling
  back to the direct evaluation otherwise. Pure algebra on the same
  cosine kernel: the definition folds onto a DCT-IV by its own
  symmetries, and the DCT-IV is read off the odd bins of a zero-padded
  `4N`-point radix-2 FFT with a half-bin twiddle. Tests pin numeric
  equality against `imlt_direct` across sizes 4…1024 (≤ 1e-4 of peak),
  bit-identical fallback on non-power-of-two sizes, and the zero/empty
  contracts. `Synthesizer` now transforms through it, making the
  frame-size (1024-line) synthesis path practical. 3 tests.
- `Driver::synthesized_call` — the **resume-from-blocker `RADecode`
  analog**: stages 1+2 (validate / descramble / split), then the §5
  synthesis of caller-supplied post-entropy spectra (one
  `FrameSpectrum` per sub-packet — the §3.2 GAP input a future
  dynamic-BSS-dump round will produce in place of the caller) through a
  `SynthesisBackend` into the call's validator-pinned PCM budget, then
  session accounting. Pinned end-to-end in
  `tests/synthesis_realstream.rs`: the 144-real-packet silent-spectra
  walk is **byte-identical to the observe-gate output** call-by-call
  and lands the pinned 2 936 832-byte total with the 12 288-byte carry
  backlog; typed rejections (buffer sizes, spectrum count) touch no
  state. New error `FrameSpectrumCountMismatch`.
- **Real-data finding (recorded docs-gap)** — the `spec/05` §1.1
  *"leading 6-bit field = segment_count + 6"* reading is contradicted
  on the validated stream: **12 of the 144** call heads carry a field
  `< 6` (packets 4/5 open with raw `4`; packet 0 opens with the
  well-formed raw `29`), which biases negative under the −6 form.
  Pinned by `twelve_of_144_real_call_heads_underflow_the_pinned_gain_bias`;
  `gain::read_segment_count` keeps the typed underflow rejection and
  the synthesis path makes no §1.1 assertion until the docs clarify the
  negative-bias semantics.

- `Driver::decode_call` / `decode_call_with_flags` real-decode gate
  **changed**: it now drives the frame-body walk **once per call** at
  the head of the (descrambled) call input, per the spec/01 §5 pin that
  the backend frame-decode method is invoked exactly once per
  `RADecode` call with subsequent sub-packets consumed through the
  `+0x20` carry buffer. The previous per-slot walk asserted that every
  93-byte slot boundary is an independent frame head — contradicted by
  the validated stream (packet 0's slot 1 opens with §1.1 raw `4`, an
  invalid frame head, while slot 0 opens with the well-formed raw
  `29`). The intra-call location of the remaining frame bitstreams
  (the carry-buffer mechanics) is a recorded GAP; observable behaviour
  on the blocker paths is unchanged.
- `backend` module — the assembled **post-entropy synthesis backend**:
  `SynthesisBackend` bundles one §5 `Synthesizer` per channel, the
  stereo interleave, the 16-bit LE PCM conversion, and the per-call
  `CallPcmAssembler` into the single stage that turns a
  `FrameSpectrum` (the post-entropy reconstruction output) into
  `RADecode`-call PCM. Uncoded upper spectral lines (beyond the §2.1
  `total_coded_lines`) are zero-filled to the transform size — the only
  non-fabricating completion. The 144-call zero-spectra walk reproduces
  the observe-gate output byte-for-byte and the pinned 2 936 832-byte
  total in lockstep with the `Driver` session (with the 12 288-byte
  carry backlog), and a mono hop-64 roundtrip reconstructs a source
  signal through the full spectra → PCM-bytes path. The frame-length
  synthesis window stays a caller-supplied GAP input (only the
  3/7/15/31/64 rows are extracted); the entropy-decoded spectra stay
  GAP-sourced (docs-gap #1775). New errors
  `SynthesisWindowLengthMismatch`, `FrameSpectrumChannelMismatch`,
  `GainProfileCountMismatch`, `SpectrumExceedsTransformSize`. 5 tests.
- `imlt_direct` exact-by-linearity **zero fast path**: the transform of
  the zero spectrum returns the zero block without evaluating the
  kernel (the observe-gate / silent-frame case).

- `assembler` module — the **frame → per-call PCM carry buffer**
  (`spec/01` §5 `+0x20` carry accounting, `validation/04` §5 cadence).
  `CallPcmAssembler::from_config` derives the per-frame PCM size from
  the config's own accounting (`pcm_bytes_per_call /
  sub_packets_per_call` = 4 096 bytes on the validated stream);
  `push_frame_pcm` enqueues one synthesized frame, `fill_call` dequeues
  one call's validator-pinned budget. The 144-call cadence test
  reproduces the pinned totals exactly (8 192 warm-up + 143 × 20 480 =
  2 936 832) with the constant `pcm_bytes_per_call − warmup` = 12 288-
  byte (three-frame) backlog from call 0 onward. The FIFO frame→call
  mapping is documented as the arithmetic-consistent model choice (the
  trace pins sizes/totals, not the physical mapping). New errors
  `FramePcmLengthMismatch`, `PcmAssemblerUnderrun`. 6 tests.

- `pcm` module — the **PCM emission stage** (`validation/04` §5:
  every per-call budget is `samples × channels × 2` bytes — 16-bit
  PCM; spec/01 §5.1 *"… → PCM out"*). `f32_to_i16_sample`
  (round-to-nearest, saturating — the conversion convention is
  documented as a *choice*, the binary's rounding mode being unpinned),
  `write_pcm_i16le` / `pcm_i16le` (little-endian packing), and
  `interleave_stereo` (the sample-interleaved packing under which the
  validator's byte budgets account exactly). Tests pin rounding,
  saturation, LE byte order, silence ⇒ all-zero bytes (the observe-gate
  consistency), interleave, and the 1024-sample stereo frame = 4 096
  bytes = one fifth of the validated 20 480-byte call budget. New
  errors `PcmOutputLengthMismatch`, `InterleaveLengthMismatch`. 8 tests.

- `synthesis` module — the **streaming §5 synthesis engine**
  (`spec/05` §5 stage order: inverse transform → window → §1.2 gain →
  overlap-add). `Synthesizer` holds the full synthesis window + the
  carried previous-block tail (zeroed warm-up state, matching the
  observe-gate / first-call accounting of `validation/04` §4.3);
  `push_spectrum` / `push_spectrum_with_gain` consume one hop of
  spectral lines and emit one hop of finished samples per frame.
  `from_stored` wires the five vendored windows (hops 3/7/15/31/64);
  `with_window` accepts a caller-supplied window for other hops — the
  frame-length window (e.g. 2×1024 taps) is not among the extracted
  tables and stays a recorded GAP-input, never fabricated. Tests pin
  streaming perfect reconstruction over the TDAC-pinned vendored rows
  and over an exact-TDAC synthetic test fixture at hop 128, the
  zero-spectra ⇒ zero-PCM observe consistency, gain scaling across the
  overlap split, and reset semantics. New error
  `SynthesisSpectrumLengthMismatch`. 9 tests.

- `imlt` module — the §5 **inverse MLT / inverse MDCT closed form**
  (`spec/01` §5.1: *"inverse MDCT at the selected block length"*,
  `spec/05` §5). `imlt_direct(spectrum)` evaluates the defining
  `y[n] = (2/N)·Σ_k X[k]·cos((π/N)(n+½+N/2)(k+½))` (f64 accumulation);
  `mlt_direct` is the forward companion. Tests pin the time-domain alias
  symmetry (first half antisymmetric / second half symmetric — the TDAC
  structure), linearity, the tight-frame composition `MLT∘IMLT = 2·id`,
  and **perfect reconstruction**: analysis-window → MLT → IMLT →
  synthesis-window → overlap-add reproduces the input over the stored
  3/7/15/31 full windows whose TDAC identity the `.meta` pins. The
  binary's fast kernel (`0x5b70` + `0xa1b0` rotation table, audit #16: no
  validated closed form, not a unit-circle twiddle) stays the recorded
  GAP — this wires the transform the stage is *pinned as*; whether the
  kernel's normalisation/sign convention matches is unverifiable until
  the §3.2 entropy GAP lands, and that caveat is recorded in the module
  docs. New errors `TransformSizeZero`, `TransformInputLengthOdd`.
  7 tests.

- `mdct::mdct_full_window` — the full `2L`-tap Princen-Bradley window as
  the **mirror completion** of the stored half-window
  (`tables/mdct-windows.meta`: each row is a *"monotone-decreasing
  half-window"* of an *"MDCT analysis/synthesis window"* — the falling
  half; the Princen-Bradley family is symmetric so the rising half is the
  stored half reversed). The hop-shift overlap-add identity
  `W[k]^2 + W[k+L]^2 = 1` follows directly from the pinned in-row
  identity `w[k]^2 + w[L-1-k]^2 = 1` — no new numeric fact assumed;
  elements are bit-identical to the vendored values, only re-ordered.
  `OnceLock`-cached per row. 4 new tests (mirror layout, symmetry,
  rise/fall shape, hop-TDAC for the pinned rows).

- `index_decomp` module — the §2.2 **division-free quantiser-index
  decomposition** (`cook.dll!0x44a0`, `spec/05` §2.2, `provenance/05`
  evidence #7, `tables/README.md` row `0x8fac`). The seven Q-format
  reciprocals `INDEX_RECIP` are `ceil(2^20 / n)` of the per-category radices
  `INDEX_RADIX = {14,10,7,5,4,3,2}`; `reciprocal_quotient` applies the pinned
  `(idx*recip)>>0x14` multiply-shift and `decompose_index` returns the
  `(idx/n, idx mod n)` `(codebook-symbol, in-symbol-position)` pair without a
  division. Exact field-decomposition role + §3.2 BSS codebook bytes stay
  GAP. New error `IndexRecipOutOfRange`. 7 tests.
- `coupling_control` module — the §4.1 **joint-stereo coupling-control
  read** (`cook.dll!0x3d10`, `spec/05` §4.1, `provenance/05` evidence
  #12/#13). The leading flag bit selects `CouplingReadMode` (set → VLC over
  the §3.2 BSS codebooks blocker; clear → fixed-width `read-n-bits(+0x1c)`),
  the fixed-width branch (`read_fixed_coupling_index`) fully implemented and
  yielding `j` in `0..Ncoup`; `read_coupling_index` surfaces
  `SpectralCodebookBytesUnavailable` for the VLC branch. Coupling-band
  boundary derivation stays GAP. 8 tests.
- `output_stage` module — the §5 **inverse-transform output stage**
  (windowing + overlap-add; `spec/05` §5, spec/01 §5.1, `provenance/05`
  evidence #14). `apply_window`/`windowed` multiply a block by the stored
  Princen-Bradley window (TDAC-validated); `overlap_add` /
  `overlap_add_weighted` combine two windowed contributions with the L/R mix
  weights `OVERLAP_MIX_WEIGHT_HALF` (`0.5`, `0x8c0c`) /
  `OVERLAP_MIX_WEIGHT_THREE_QUARTER` (`0.75`, `0x8c10`); `window_and_gain`
  composes window → §1 gain. The iMDCT kernel (`0xa1b0` GAP) is a caller
  input. New errors `OutputWindowLengthMismatch`, `OverlapAddLengthMismatch`.
  13 tests.
- `reconstruct` module — the **post-entropy spectral reconstruction**
  pipeline (`spec/05` §2.1 / §3.1 / §4.2), wired *downstream* of the §3.2
  BSS codebook blocker (the entropy read stays the GAP). `BandReconstruction`
  bundles one subband's decoded values + sign bits + dequant scale + gain;
  `reconstruct_band` fills the band's §2.1 coefficient range with the §3.1
  assembly `value * sign * dequant_scale * band_gain`; `reconstruct_spectrum`
  drives that gap-free over every subband of a `SubbandGeometry` to produce
  one channel's iMDCT-input spectrum. `decouple_stereo` (+`StereoSpectra`)
  splits a single coupled spectrum into two channel spectra over a
  contiguous coupling-band range by the §4.2 mirror rotation `(out0, out1) =
  c * (coef[j], coef[Ncoup-1-j])` — one rotation index per coupling band
  (§4.1). All BSS-resident inputs (codebook values/signs §3.2, coupling
  `coef` §4.3) stay caller-supplied; no bytes guessed. New typed errors
  `BandValueCountMismatch`, `SpectrumBandCountMismatch`,
  `CouplingIndexCountMismatch`. 13 new tests.
- `frame` **post-entropy → iMDCT-input integration** —
  `reconstruct_frame_spectrum(geometry, bands, channels, coupling)` ties the
  reconstruction modules into a single channel-routed stage: mono →
  `FrameSpectrum::Mono` of `reconstruct_spectrum`; stereo →
  `FrameSpectrum::Stereo` of the §4 `decouple_stereo`. `StereoCoupling`
  bundles the §4 coupling inputs; `Error::StereoCouplingMissing` guards a
  stereo route with no coupling inputs. The §3.2 blocker still gates the
  entropy read (`decode_frame_body` unchanged). 4 new tests.
- `quantiser` **full §2.2 closed form** — `quantiser_level(&params, q)` /
  `CategoryParameters::quantiser_level` compose the complete spec/05 §2.2
  per-band quantiser `level = clip(round(bias[cat] + |q|*step[cat] /
  divisor), level_count[cat])` (provenance/05 evidence #7) on top of the
  existing `band_gain_magnitude` + `clip_quantiser_index` primitives. The
  divisor is the f32 `1.0` constant at RVA `0xa7d4`, exposed as
  `QUANTISER_DIVISOR` / `QUANTISER_DIVISOR_RVA` (carried as a named
  constant since the binary applies it unconditionally). 6 new tests.
- `spectral` §3.1 **dequant scale triple + coefficient assembly** —
  `DEQUANT_SCALE_NONZERO` pins the three non-zero dequant-scale magnitudes
  `{0.17678, 0.25, 0.70711}` at RVA `0x9150` (`DEQUANT_SCALE_RVA`,
  provenance/05 evidence #10), and `spectral_coefficient(value, sign_bit,
  scale, gain)` composes the full pinned reconstruction `coef = value *
  sign * dequant_scale * band_gain`. 4 new tests.
- `spectral` §3.1 **grouping arithmetic** — `symbols_for_band(line_count,
  dim)` = `ceil(line_count / dim)` and `coefficients_for_symbols(symbols,
  dim)` = `symbols * dim` wire the pinned per-symbol vector grouping (each
  VLC symbol expands to `dim` coefficients). `SubbandGeometry::band_symbol_count(band, dim)`
  ties the §2.1 band geometry to the §3.1 symbol read. New
  `Error::SpectralVectorDimZero` guards the ceil-div. The dim→codebook and
  lo/hi-branch selection stay §3.1 GAPs (the symbol counts do not factor
  as a unique `base^dim`). 9 new tests.
- `frame` module — the backend per-frame-body **orchestrator** (`spec/05`
  §0–§3). `decode_frame_body(frame, channels, subband_count)` assembles
  the statically-pinned prefix of the §0 stage order (gain control →
  category/quant → spectral VLC dequant) into a single walk: it reads the
  §1.1 gain-envelope segment count, builds the §2.1 subband →
  coefficient-range geometry, and then stops **precisely** at the §3
  spectral-VLC dequant step — whose seven Huffman codebooks' per-symbol
  code/length bytes are runtime-built in `.data` BSS at init and absent
  from the file image — surfacing the new typed
  `Error::SpectralCodebookBytesUnavailable` (docs-gap #1775) rather than
  guessing the codebook contents. `frame_body_prefix(...)` returns the
  recovered `FrameWalk` state (gain count, subband geometry, total coded
  lines, bits consumed) up to the blocker. `Driver::decode_call` /
  `decode_call_with_flags` now drive every sub-packet through the
  orchestrator on the real-decode gate, replacing the opaque
  `Error::NotImplemented` with the precise §3.2 blocker. 6 new frame unit
  tests; the driver / real-stream tests now assert the documented blocker
  (the real first packet's gain header is well-formed — top 6 bits = 29 →
  23 segments — so the walk reaches §3.2 on real data).
- `gain` §1.2 envelope **application** — on top of the `gain` §1.1
  primitives, wire the post-transform piecewise-constant gain
  application (`spec/05` §1.2): the gain profile is expanded to one
  factor per sub-block by carrying the last segment's factor forward,
  then multiplied into the time-domain samples. `GainSegment { position,
  gain_index }` models a `(position, gain_index)` event;
  `expand_gain_envelope(segments, block_count)` produces the per-sub-
  block factor vector (unity before the first segment, hold-forward
  from each segment's position, segments sorted by position, positions
  past the window inert); `apply_gain_blocks(samples, blocks)` scales
  each contiguous sub-block of the transform window by its factor (a
  non-dividing tail rides the last factor); and
  `apply_gain_envelope(samples, segments, block_count)` is the one-shot
  expand+apply. A zero sub-block count surfaces the new
  `Error::GainBlockCountZero`. Reading the segment list *off the
  bitstream* is the §3.2-BSS-VLC-gated step that stays a recorded
  DOCS-GAP; the §1.2 expansion + time-domain multiply, given a known
  segment set, are wired and tested (13 new unit tests).
- `subband` module — frame-syntax **§2.1**, the subband →
  spectral-coefficient-range geometry (`spec/05` §2.1, `provenance/05`
  evidence #4). Pins the fact that the same `0x8c40` LUT `bit_alloc`
  reads as a category map is *also*, read as `[band*4 + 0x8c40]`, the
  **start spectral line of each subband** (identity `0..11` over the
  first twelve, then compresses). `subband_start_line(band)` reads
  `lut[band]`; `subband_line_range(band)` is the half-open
  `[start_line[band] .. start_line[band+1])` coefficient range a band
  occupies; and `SubbandGeometry::new(subband_count)` caches the
  `subband_count + 1` boundary lines and answers per-band range / width
  / `total_coded_lines` queries — the band → line mapping both the §2.2
  dequant walk and the §4 coupling split drive off. The companion `0.5`
  scalar at `0x8c3c` is surfaced as `SUBBAND_HALF_SCALAR`. The §2.2
  category-assignment bit-allocation loop (keyed off the `0x8f38`
  per-category expected-cost LUT, which is not among the extracted
  tables) stays a recorded DOCS-GAP; only the static band → line
  geometry is wired. 10 unit tests pin the identity run, the post-12
  compression, the boundary tiling (no gap/overlap), and the range
  bounds.
- `gain` module — frame-syntax **part 1**, the per-sub-packet
  gain-control envelope (`spec/05` §1, `provenance/05` evidence #2 / #3),
  the first frame-body stage the `bitreader` feeds. Wires the two
  statically-pinned, non-GAP primitives of §1 on top of `FrameBitReader`
  and the existing `scale` ladder: `read_segment_count(reader)` reads the
  leading 6-bit field (`read-n-bits` with `n = 6`, the worker
  `cook.dll!0x4b50`'s `push 6`) and applies the `−6` bias the worker
  forms (`count + 0xfffffffa`), so the wire field carries
  `segment_count + 6` and a raw value `< 6` surfaces the typed
  `Error::GainSegmentCountUnderflow`. `gain_factor_for_index(index)`
  resolves a per-segment gain index to `2^(index/2)` via the `0x93f8`
  `sqrt(2)` ladder indexed at its centre (`1.0` at element 63) — the
  `0x94f4` positive-window sub-pointer of evidence #3 (`(0x94f4 −
  0x93f8)/4 = 63`), with the `{1.0, √2, 2.0, 2√2, 4.0}` positive window
  exposed as `GAIN_POS_WINDOW`. 10 unit tests pin the count bias
  endpoints (raw 6 → 0 flat, raw 63 → 57), the mid-range bias, the 6-bit
  consume, the `< 6` / empty-frame underflow guard, the unity centre, the
  positive-window match to f32 tolerance, the symmetric negative branch
  (`f(-2)·f(2) == 1`), and the ladder range endpoints. The per-segment
  *record reads* (position + gain index, via the VLC walk
  `cook.dll!0x3a50` whose codebook bytes are a §3.2 BSS GAP) and the §1.2
  piecewise-constant interpolation/application over the transform
  sub-blocks stay recorded GAPs.
- `bitreader` module — the MSB-first big-endian frame bit reader the
  backend per-frame body reads through (`spec/05` §0.1, `provenance/05`
  evidence #1). `FrameBitReader` holds the four-field reader state block
  (`+0x479c` word pointer / `+0x47a0` bit position / `+0x47a4` bit cursor
  / `+0x47a8` bit limit) inline and exposes the two pinned reader
  primitives: `read_bits(n)` (`read-n-bits`, `cook.dll!0x3f40`, the
  closed-form straddle `word << pos | next >> (32 - pos)` then
  `>> (32 - n)`) and `read_bit` / `read_flag` (`read-1-bit`,
  `cook.dll!0x3fc0`, unsigned `0`/`1` and the binary's arithmetic-shift
  `0`/`-1` signed-flag form). Reads at or past the bit limit return `0`
  and clamp the cursor at the limit, exactly the binary's end-of-frame
  behaviour. `with_bit_limit` sets an explicit frame bit limit; `new`
  defaults it to the full byte length. 13 unit tests pin MSB-first
  extraction, the cross-word straddle, the limit clamp, the
  single-bit/multi-bit composition, and the cursor/word/position
  lockstep. Only the reader primitives are wired; the frame body that
  drives them (gain envelope §1, category/quant walk §2, spectral VLC §3,
  inverse transform §5) and the runtime-built BSS codebook / coupling
  tables (§3.2 / §4.3) stay recorded GAPs.
- `spectral` module — the statically-pinned wire-format surface of the
  round-5 backend frame-syntax trace
  (`docs/audio/cook/spec/05-cook-backend-frame-syntax.md` §2.2 / §3.1 /
  §4.2). Wires (a) the per-category spectral-vector dimensions via
  `CategoryVectorDims::for_category` over the two new vendored parallel
  tables (`0x9170` low `{2,2,2,4,4,5,5}` / `0x918c` high
  `{10,10,10,5,5,4,4}`, indexed by category `0..=6`); (b) the seven
  spectral Huffman codebooks behind the range-checked `SpectralCodebook`
  newtype, `symbol_count()` reading the `0x91e0` counts
  `{196,100,49,625,256,243,32}` (new `Error::SpectralCodebookOutOfRange`);
  (c) the embedded-sign-bit dequant LUT `{+1.0,-1.0}` at `0xa148` as
  `SIGN_LUT` / `sign_from_bit`; and (d) the joint-stereo §4.2 mirror-index
  rotation closed form — `coupling_table_len` (`Ncoup = 1 <<
  coupling_bits`), `mirror_partner_index` (`Ncoup-1-j`, self-inverse) and
  `split_coupled_coefficient` (`(out0,out1) = c*(coef[j], coef[Ncoup-1-j])`,
  new `Error::CouplingIndexOutOfRange` / `Error::CouplingTableEmpty`). The
  three new tables (`category-vector-dim-lo`, `category-vector-dim-hi`,
  `spectral-codebook-dims`) are vendored and loaded through
  `crate::tables`. The per-symbol codebook code/length bytes (§3.2) and
  per-coupling-width rotation coefficient values (§4.3) are runtime-built
  in BSS and not in the file image — surfaced as RVA constants only, a
  recorded DOCS-GAP pending a dynamic-BSS-dump Validator round. 16 + 2 new
  tests pin the sequences and the mirror-index invariants.
- `category` cross-table bridge — `CategoryIndex::gain_step_exponent()`
  and the free `gain_step_via_scale_ladder()` tie the per-category gain
  index to the shared `2^(k/2)` half-octave scale ladder. The two
  `docs/audio/cook/tables/*.meta` files pin the 7-entry per-category step
  table (`gain-step-2pow-half`, `0x8f58`: *"2^(n/2) … n = -3..+3 …
  centred on 1.0"*) and the 127-entry ladder (`sqrt2-scale-ladder`,
  `0x93f8`: *"2^(k/2), k = -63..+63"*) as the **same** `2^(k/2)` family,
  so category `cat` is the ladder element at exponent `k = cat - 3` (the
  new `GAIN_STEP_CENTRE_CATEGORY` = 3 maps to `2^0 = 1.0`). Resolving the
  step through the ladder reproduces the per-category-table value
  bit-for-bit (the gain-step table is a 7-element slice of the ladder), so
  a decode-side consumer can index either `.rdata` table interchangeably
  from a single category index. 3 unit tests pin the exponent mapping
  (`-3..=3`), the centre-at-unity, and the bit-identical equivalence
  across all 7 categories. The exponent-producing runtime stage (which
  worker feeds which ladder) remains a spec/01 §6 DOCS-GAP.
- `flavor_property` module — typed model of the `RAGetFlavorProperty`
  property-ID dispatch surface, grounded in
  `docs/audio/cook/spec/01-cook-decoder-structure.md` §4.2,
  `docs/audio/cook/spec/02-cook-flavor-and-extradata-layout.md` §1.2 and
  `docs/audio/cook/provenance/03-cook-audit.md` audit point #13. The
  export-ordinal-10 worker (`cook.dll!0x17a0`) dispatches `property_id`
  through an MSVC jump table at RVA `0x1be8` with 21 cases (IDs 0–20):
  cases 0, 4, 7 return a NUL-terminated string (length via `strlen`) and
  every other case returns a 32-bit integer (fixed returned length 4).
  `FlavorPropertyId` is a `0..=20`-range-checked newtype (out-of-range →
  the new `Error::FlavorPropertyIdOutOfRange`) with `kind()` /
  `is_string()` / `is_integer()` / `fixed_len()`, plus the
  `FlavorPropertyKind` enum and the `FLAVOR_PROPERTY_JUMP_TABLE_RVA` /
  `FLAVOR_PROPERTY_ID_COUNT` / `MAX_FLAVOR_PROPERTY_ID` /
  `FLAVOR_PROPERTY_INTEGER_LEN` / `STRING_PROPERTY_IDS` constants. The
  property-ID → meaning enumeration and the descriptor structure's
  stride / layout remain an explicit spec GAP. 9 unit tests.
- `spi` module — typed model of the RealAudio codec service-provider
  interface export surface, grounded in
  `docs/audio/cook/spec/01-cook-decoder-structure.md` §2 and
  `docs/audio/cook/provenance/03-cook-audit.md` audit points #1/#2/#3.
  `SpiExport` is an exhaustive ordinal-ordered enum over the 20 named
  exports (ordinals 1–20) with `ordinal()` / `name()` /
  `front_end_rva()` / `notimpl_result()` / `is_decode_path()` /
  `is_encoder()` accessors; the front-end RVAs are pinned to the spec/01
  §2 export table (and tested to lie in the `.text` section, with the two
  GUID stubs at `0x1210` sharing a body). The SPI `HRESULT` contract is
  exported as named constants (`S_OK`, `E_INVALIDARG` = `0x80070057`,
  `E_NOTIMPL` = `0x80004001`, `HR_UNRECOGNISED_SELECTOR` = `0x80040005`),
  alongside the hardcoded flavor-count immediates (`RA_NUMBER_OF_FLAVORS`
  = 15, `RA_NUMBER_OF_FLAVORS2` = 34) and the `RASetFlavor` context store
  offset (`RASETFLAVOR_CONTEXT_OFFSET` = `0x28`). 14 unit tests.
- `coupling` module — typed joint-stereo / coupling-mode classification
  of a flavor record's two leading selectors, grounded in
  `docs/audio/cook/spec/02-cook-flavor-and-extradata-layout.md` §1 and
  the extracted `tables/flavor-geometry-table.csv`. `StereoMode::from_raw`
  classifies the `+0x04` stereo-mode field (*"0 for mono; 2–5 for the
  stereo / surround families"*): `0` → `Mono`, `2..=5` → `Stereo(value)`,
  with the reserved `1` and any `> 5` raising the new
  `Error::StereoModeUnsupported`. `CouplingMode::from_raw` classifies the
  `+0x00` coupling/region field (*"0 for the plain mono/stereo flavors;
  small non-zero values for the coupled stereo and multichannel
  flavors"*): `0` → `None`, any non-zero → `Coupled(value)` (total — the
  spec admits the region family without a closed set, so the raw value
  is preserved). `FlavorRecord::coupling_mode_class` /
  `stereo_mode_class` and the `is_coupled` / `is_stereo` shortcuts read
  the already-parsed record fields. Eleven unit tests cross-check every
  vendored record and pin the table's empirical relationship (every
  stereo-mode record is also coupled, but the converse fails — record 0
  is coupled-mono). The per-value coupling *algorithm* remains a recorded
  DOCS-GAP. New exports: `CouplingMode`, `StereoMode`, `STEREO_MODE_MIN`,
  `STEREO_MODE_MAX`, `Error::StereoModeUnsupported`.
- `quantiser` module — the first per-band quantiser *arithmetic* (not a
  table accessor) the worker `cook.dll!0x69f0` computes. Two facts pinned
  in the table `.meta` files beyond round 11's parallel-table access:
  the per-band magnitude form `bias + |sample| * step`
  (`docs/audio/cook/tables/gain-bias-ramp.meta`, verbatim: *"the worker
  forms `(bias + |sample| * step)` per band"*) and the level-count clip
  (`docs/audio/cook/tables/category-level-count.meta`: the
  `{13, 9, 6, 4, 3, 2, 1}` LUT is *"used both to size and to clip the
  per-band quantiser index"*). `band_gain_magnitude(&params, sample)`
  and `CategoryParameters::band_gain_magnitude(sample)` evaluate
  `gain_bias + |sample| * gain_step` against one category bundle;
  `clip_quantiser_index(level_count, raw_index)` and
  `CategoryParameters::clip_quantiser_index(raw_index)` clip a raw index
  to `0..=level_count-1` (an index `>= L` clips to `L - 1`; the
  zero-count branch keeps the helper total). Eight unit tests pin both
  primitives: the magnitude form is `|sample|`-symmetric, collapses to
  the category bias at `sample = 0`, and reduces to `bias + |sample|`
  for category 3 (`gain_step == 1.0`); the clip passes through every
  in-range index and caps at the top valid index for each category,
  spot-checked against the `{13, …, 1}` LUT (cat 0 top index 12, cat 6
  single-level → always 0). The band loop driving these primitives
  (raw-index read, sign restoration, the `0x8fcc` category-expectation
  combine that audit #17 leaves a GAP, and the feed into the inverse
  MDCT) is not pinned beyond these two `.meta` sentences and remains a
  recorded DOCS-GAP; only the two stated primitives are wired.

- `reciprocal` module — typed accessors for the 11-entry reciprocal
  averaging-divisor table at `cook.dll!0xa7a8`
  (`docs/audio/cook/tables/reciprocal-1-over-n.meta`; the spec/01 §6
  row at `0xa7a8`: *"`1, 1/2 … 1/9, 1/20, 0`"*, *"the bytes after are
  separate scalar FP constants"*; audit point #15 in
  `docs/audio/cook/provenance/03-cook-audit.md`: Round-1's
  element-count estimate of 14 corrected to **11**). The table's three
  structural regions get typed coverage: the consecutive `1/n` run for
  denominators `1..=9` behind the `ReciprocalDenominator` newtype
  (`new(u8) -> Result<_, Error>` range guard, `new_const` panicking
  const-context constructor, `get` / `table_index` with `i = n - 1`)
  and the `reciprocal_for_denominator` lookup; the stored `1/20` at
  element 9 behind its own named accessor `reciprocal_one_twentieth`
  (its denominator is not adjacent to the run, so it is deliberately
  NOT constructible as a `ReciprocalDenominator` — `new(20)` rejects);
  and the stored trailing `0.0` at element 10, pinned by the
  `RECIPROCAL_TRAILING_ZERO_INDEX` constant + test. Named constants:
  `RECIPROCAL_TABLE_RVA = 0xa7a8`, `RECIPROCAL_TABLE_END_RVA` (derived
  `0xa7a8 + 11 × 4 = 0xa7d4`, never retyped), `RECIPROCAL_RUN_LEN = 9`,
  `RECIPROCAL_DENOMINATOR_MIN/MAX = 1/9`,
  `RECIPROCAL_ONE_TWENTIETH_INDEX = 9`,
  `RECIPROCAL_ONE_TWENTIETH_DENOMINATOR = 20`,
  `RECIPROCAL_TRAILING_ZERO_INDEX = 10`. Unit tests pin the `.meta`
  validation note end-to-end through the typed API: every run element
  is bit-identical to the correctly-rounded f32 `1/n`, element 9 is
  bit-identical to `1/20` (= `0.05f32`), element 10 is exactly `0.0`,
  and the three regions tile the 11-element table. With this module,
  **every** extracted numeric table in `docs/audio/cook/tables/` is
  reachable through a typed, range-guarded crate API. The table's
  runtime consumer (which backend worker averages / normalises with
  it) is not pinned by spec/01 — a recorded GAP; only the typed table
  access is wired.
- `Error::ReciprocalDenominatorOutOfRange { got: u8 }` variant for
  out-of-run denominator rejections.

- `mdct` module — typed accessors for the five vendored
  Princen-Bradley MDCT half-windows at `cook.dll!0x8d0c` (lengths
  3 / 7 / 15 / 31 / 64; `docs/audio/cook/tables/mdct-windows.meta`,
  the `tables/README.md` row-structure note, and audit point #14 in
  `docs/audio/cook/provenance/03-cook-audit.md`). API:
  `MdctWindowLength` (enum over exactly the five stored lengths, with
  `from_len(usize) -> Result<_, Error>` as the fallible constructor,
  `ALL`, `row_index`, `window_len`, the derived `element_offset` /
  `rva` row positioning, and `tdac_pinned`), `mdct_half_window
  (MdctWindowLength) -> &'static [f32]` as the length-keyed lookup,
  and the constants `MDCT_WINDOW_COUNT = 5`, `MDCT_WINDOW_TABLE_RVA =
  0x8d0c`, `MDCT_WINDOW_TABLE_END_RVA` (derived `0x8d0c + 120 × 4 =
  0x8eec` — the audit-#14 re-verified end boundary). Unit tests pin
  the `.meta` invariants through the typed API (monotone-decreasing
  rows, `1/sqrt2` at each midpoint, the Princen-Bradley TDAC identity
  for exactly the four rows the `.meta` covers) plus both audit-#14
  boundary facts (the 51-entry category LUT at `0x8c40` ends exactly
  at the window-table head; the windows end at `0x8eec`).
  `tdac_pinned` deliberately reports `false` for the 64-row — the
  `.meta` validation sentence covers only lengths 3/7/15/31, and the
  typed API asserts only what the trace pins. The long/short adaptive
  window switching (spec/01 §5.1) and the inverse-MDCT kernel (the
  `0xa1b0` rotation table — audit #16: no validated closed form)
  remain GAPs; only the typed window-table access is wired.
- `Error::MdctWindowLengthUnsupported { got: usize }` variant for
  window-length rejections.

- `DecodeGate` — typed `(~flags) & 1` decode/observe gate the decode
  driver `cook.dll!0x1260` forwards to the backend frame-decode method
  `[backend_vtable + 0x0c]`
  (`docs/audio/cook/validation/04-cook-stream-validation.md` §4.3 /
  `docs/audio/cook/spec/01-cook-decoder-structure.md` §5): `flags`
  bit 0 = 1 → `DecodeGate::Decode` (gate bit `0`, real bitstream
  decode); bit 0 = 0 → `DecodeGate::Observe` (gate bit `1`, zeroed
  overlap-add output independent of the input — the validator
  verified all-`0xFF` input produces the same zero output as the real
  packets). API: `DecodeGate::from_flags(u32)`,
  `DecodeGate::backend_gate_bit()` (= literally `(~flags) & 1`),
  `DecodeGate::is_decode()`.
- `Driver::decode_call_with_flags` — the six-argument `RADecode`
  analog taking the raw `flags` argument. The observe gate is
  **implemented**: the per-call PCM budget is zero-filled (the
  driver's buffer accounting is geometry-derived and
  gate-independent, so the observe path walks the validator-pinned
  warm-up / steady-state cadence) and the session cursor advances.
  The real-decode gate still surfaces the bitstream/transform backend
  as `Error::NotImplemented` without moving the cursor — that signal
  stays reserved exclusively for the transform GAP.
  `Driver::decode_call` is now the `flags = RADECODE_FLAGS_DECODE`
  shorthand (behaviour unchanged). Pinned against all 144 real
  packets of `FUN_RM_32.rm` in `tests/driver_realstream.rs`: the
  observe-gate walk completes 144/144 calls with all-zero PCM summing
  to the validator's `2 936 832`-byte total, and a real packet vs an
  all-`0xFF` packet produce byte-identical observe output (the §4.3
  verification, reproduced).

- `scale` module — typed exponent-indexed accessors for the two
  back-to-back 127-entry f32 scale ladders at `cook.dll!0x91fc`
  (`2^k`) and `cook.dll!0x93f8` (`2^(k/2)`), both spanning
  `k = -63..+63` (`docs/audio/cook/tables/pow2-exponent-table.meta` /
  `sqrt2-scale-ladder.meta`). API: `ScaleExponent::new(i8) ->
  Result<_, Error>` (typed range guard), `ScaleExponent::new_const`
  (panicking, const-context), `ScaleExponent::{get, table_index}`,
  the two lookups `pow2_scale_for_exponent` /
  `sqrt2_scale_for_exponent` over the vendored CSV slices, and the
  named constants `SCALE_EXPONENT_MIN = -63` / `SCALE_EXPONENT_MAX =
  63` / `SCALE_EXPONENT_BIAS = 63` (element `i ↔ k = i - 63`; element
  63 is the shared `2^0 = 1.0` midpoint). Also pins audit point #15's
  sub-pointer reconciliation
  (`docs/audio/cook/provenance/03-cook-audit.md`): the Round-1
  spec/01 §6 survey rows at `0x92d4` ("exact powers of two, 2^-9 …
  2^19") and `0x94a8` ("0.00138, 0.00195, 0.00276, … ≈2^(n/2)
  ladder") are **sub-pointers into** the two 127-entry ladders, not
  separate tables — surfaced as RVA-derived constants
  `POW2_SUBPOINTER_ELEMENT_OFFSET = (0x92d4 - 0x91fc) / 4 = 54` (first
  exponent `-9`) and `SQRT2_SUBPOINTER_ELEMENT_OFFSET = (0x94a8 -
  0x93f8) / 4 = 44` (first exponent `-19`), with tests pinning the
  spec-quoted values at those ladder positions (`2^-9` and `2^19`
  f32-exact for the pow2 row; the `0.00138 / 0.00195 / 0.00276`
  leading triple to printed precision for the sqrt2 row). The Round-1
  element counts (29 / 59) are recorded by the audit as superseded
  scan-extent estimates and are deliberately not exported. The
  exponent-producing runtime stage (which worker indexes which ladder
  with what exponent source) remains a spec/01 §6 GAP — this module
  wires the typed table access only.
- `Error::ScaleExponentOutOfRange { got: i8 }` variant for
  scale-ladder exponent rejections.
- `bit_alloc` module — typed structural accessor for the 51-entry
  bit-allocation category-index LUT at `cook.dll!0x8c40` (audit point
  #14 in `docs/audio/cook/provenance/03-cook-audit.md`;
  `docs/audio/cook/tables/category-index-lut.meta`: *"monotone-
  nondecreasing small-integer index LUT (0..19); maps a 51-position
  axis onto 20 categories"*). Two newtypes — `BitAllocAxisPosition` in
  `0..=50` (built by the fallible `BitAllocAxisPosition::new` returning
  `Error::BitAllocAxisOutOfRange { got: u8 }` for out-of-range values,
  or by the panicking `BitAllocAxisPosition::new_const` for const
  contexts) and `BitAllocCategory` in `0..=19` (constructible only via
  the LUT lookup or the panicking const-context constructor, so any
  value of the type carries the in-range invariant) — wrap the single
  lookup `bit_alloc_category_for_position(BitAllocAxisPosition) ->
  BitAllocCategory` over the vendored
  `tables::category_index_lut()` slice. Three audit-anchored constants
  surface the LUT bounds: `BIT_ALLOC_AXIS_LEN = 51`,
  `BIT_ALLOC_CATEGORY_COUNT = 20`, `MAX_BIT_ALLOC_CATEGORY = 19`. Unit
  tests pin the `.meta`'s three structural invariants end-to-end
  through the typed API (every position maps to a category in `0..=19`;
  the mapping is monotone-nondecreasing across all 51 positions; every
  category in the full `0..=19` range is reached by some axis position
  — the last property is what justifies the `BIT_ALLOC_CATEGORY_COUNT =
  20` constant). The LUT's runtime consumer inside the decoder backend
  (plausibly paired with the `0x8fcc` category-expectation table the
  dequant worker `0x4600` reads — audit point #17 is left as
  *"tightened but still GAP: 2D row/column layout not statically
  unambiguous"*) is not pinned by this round; the structural lookup is
  the piece this module wires.
- `FlavorRecord::is_sentinel() -> bool`, `iter_playable_flavor_records()`,
  and three named constants
  (`RA_GET_NUMBER_OF_FLAVORS_ADVERTISED = 15`,
  `RA_GET_NUMBER_OF_FLAVORS2_ADVERTISED = 34`,
  `SENTINEL_FLAVOR_INDEX = 30`): a typed structural discriminator
  separating the 30 playable flavor presets (indices 0..=29) from the
  closing single-subband sentinel record at index 30 the
  `docs/audio/cook/spec/02-cook-flavor-and-extradata-layout.md` §1.1
  audit-resolved block pins. The two `RAGetNumberOfFlavors*` constants
  surface the hardcoded immediates the binary's ordinal-7 / ordinal-9
  exports return (`docs/audio/cook/provenance/03-cook-audit.md` audit
  point #2: `mov ax, 0x0f` and `mov ax, 0x22`) as named, audit-anchored
  values distinct from the table-derived `FLAVOR_COUNT = 31`. The
  `is_sentinel()` predicate discriminates on `subband_count == 1` (the
  sentinel hits the minimum value; every playable record carries
  `subband_count >= 9`), and `iter_playable_flavor_records()` is the
  walker that visits exactly the 30 non-sentinel `(index, record)`
  pairs in table order for callers that want only the decodable music
  presets.
- `Descriptor::recover_samples_per_frame(&CookCookie) -> Result<u32, Error>`:
  typed accessor for the descriptor-side spf-recovery step. Reproduces
  the `idiv` at `cook.dll!0x21c2` inside the backend init `0x20c0` that
  `docs/audio/cook/validation/04-cook-stream-validation.md` §4.2 pins
  (on the validated stream: cookie `[4..6] = 2048`, descriptor
  `+0x06 = 2` ⇒ recovered `samples_per_frame = 1024`). Returns the
  typed `Error::ZeroDivisorChannels` when the descriptor's
  `channels_divisor` is `0` (would divide-by-zero in the backend
  init). `DecodeConfig::from_inputs` now delegates its inline
  divisor-then-cross-check step to this method; the recover-only
  accessor lets a stream sniffer fetch the transform frame length from
  cookie + descriptor without committing to a full flavor cross-check
  yet.
- `CookCookie::validate_geometry() -> Result<(), Error>`: structural
  well-formedness guard for the cookie body, anchored to the three
  field-level invariants `docs/audio/cook/spec/02-cook-flavor-and-
  extradata-layout.md` §1 pins on every well-formed flavor record
  (table at lines 26–36 and the "channels in {1, 2}" sentence at line
  50): `channels ∈ {1, 2}`, `subband_count >= 1`, and
  `samples_per_frame_x_channels >= 1`. Three new typed errors surface
  the failures: `Error::CookieInvalidChannels { got: u16 }` for a
  channels field outside `{1, 2}`, `Error::CookieZeroSubbandCount` for
  a zero subband count, and `Error::CookieZeroSamplesProduct` for a
  zero `samples_per_frame × channels` product. `CookCookie::parse` now
  runs the guard automatically, so every parser-built cookie is
  structurally well-formed by construction;
  `DecodeConfig::from_inputs` re-runs the same guard at the head of
  its wiring so literal-built cookies (test fixtures, cached wire
  snapshots) get the same structural rejection before the existing
  divisor / flavor checks. Lets callers distinguish a malformed
  cookie body from a cookie that simply names the wrong flavor record
  (still `Error::CookieFlavorMismatch`).
- `category` module: typed gain/quantiser category index newtype +
  per-category parameter bundle for the per-band quantiser worker
  `cook.dll!0x69f0`. API: `CATEGORY_COUNT = 7`,
  `MAX_CATEGORY_INDEX = 6`, `CategoryIndex::new(u8) -> Result<_, Error>`,
  `CategoryIndex::new_const(u8) -> CategoryIndex` (panicking,
  const-context),  `CategoryIndex::{get, as_usize}`,
  `CategoryParameters { gain_step, gain_bias, level_count }`,
  `CategoryParameters::for_index(CategoryIndex)`, and the
  `category_parameters(CategoryIndex)` free accessor. Wires the parallel
  `[cat*4 + base]` access pattern audit points #18 / #19 in
  `docs/audio/cook/provenance/03-cook-audit.md` pin (gain-step
  `0x8f58`, gain-bias `0x8f74`, level-count `0x8f90`), with the
  `0..=6` range enforced by typed construction — the
  `category-level-count.meta` note *"category index 7 is guarded out
  by the worker"* is now a typed `Error::CategoryOutOfRange` rejection
  rather than a runtime panic. The per-band quantiser arithmetic
  itself (the meta's *"(bias + |sample| * step)"* sentence and the
  band-loop driving it) remains a DOCS-GAP; this module wires only
  the structural lookup.
- `Error::CategoryOutOfRange { got: u8 }` variant for category-index
  rejections.
- `driver` module: `Driver` is the `RADecode`-equivalent per-call
  orchestrator — bundles a `DecodeConfig`, a `CommonMode` toggle, and
  an embedded `CallSession` into the single entry point spec/01 §5
  describes for the per-call decode driver `cook.dll!0x1260`. API:
  `Driver::new(DecodeConfig)`, `Driver::with_common_mode(CommonMode)`
  (builder), `Driver::set_common_mode(CommonMode)`,
  `Driver::common_mode()`, `Driver::config()`, `Driver::layout()`,
  `Driver::calls_completed()`, `Driver::total_pcm_emitted()`,
  `Driver::next_call_expected_input_len()`,
  `Driver::next_call_pcm_bytes()`,
  `Driver::next_call_pcm_byte_range()`, plus the two orchestration
  methods below. Pinned by `docs/audio/cook/spec/01-cook-decoder-
  structure.md` §5 (the body of the per-call decode driver) and
  `docs/audio/cook/validation/04-cook-stream-validation.md` §4.3 / §5
  (the validated per-call cadence).
- `Driver::prepare_call(packet, xor_key) -> Result<PreparedCall, Error>`:
  validates the input length, runs the per-buffer XOR descramble when
  `common_mode` is on (the constructor default is off, matching the
  validated real-stream path), and returns a `PreparedCall` exposing
  the descrambled bytes and the sub-packet iterator. Does **not**
  advance the session cursor — call `Driver::advance_after_decode`
  once the consumer's backend has filled the per-call PCM budget.
- `Driver::advance_after_decode(output_len) -> Result<(), Error>`:
  accounts for one completed `RADecode` call without invoking the
  backend. Validates `output_len` against the validator-pinned per-call
  budget (warm-up on call 0, steady-state thereafter) and advances the
  session cursor on success.
- `Driver::decode_call(packet, output, xor_key) -> Result<(), Error>`:
  the full-pipeline analog. Validates input + output sizes against
  the wired per-call budget, runs stages 1+2 (descramble + sub-packet
  split), and surfaces the backend frame-decode (`[backend_vtable +
  0x0c]`) as `Error::NotImplemented` — reserving that signal
  exclusively for the transform GAP so length mismatches stay
  distinct. On the GAP signal the cursor does NOT advance (no partial
  state).
- `PreparedCall<'a>`: descrambled, length-checked view of one call's
  input. API: `descrambled()`, `sub_packets_per_call()`,
  `sub_packet_size()`, `iter_sub_packets()`, `layout()`. Bytes are a
  zero-copy `Cow::Borrowed` on the off-path and a `Cow::Owned` on the
  on-path (matching `crate::descramble`).
- `tests/driver_realstream.rs`: walks the bundled `FUN_RM_32.rm` to
  its 144 validator-pinned 465-byte audio payloads and drives them
  through the `Driver`. Confirms `prepare_call` accepts every packet
  verbatim on the default off-path and partitions each into 5 × 93-byte
  sub-packet slots; that walking the 144 calls with `advance_after_decode`
  using the validator-pinned per-call budgets reproduces the
  `2 936 832`-byte total exactly; that `decode_call` on a real packet
  with correctly-sized buffers surfaces the backend GAP as
  `Error::NotImplemented` without advancing the cursor; that a
  wrong-sized input rejects with `CallInputLengthMismatch` (never the
  GAP signal); and that the on-path is self-inverse on a real packet.
- `session` module: `CallSession::new(SubPacketLayout)` /
  `CallSession::from_config(&DecodeConfig)` builds a stateful walker
  over a `RADecode` call sequence (the third structural decode-pipeline
  stage above the backend frame-decode). The session captures the
  running call counter and PCM cursor and exposes
  `calls_completed()`, `total_pcm_emitted()`,
  `next_call_expected_input_len()` (= `frame_bytes`),
  `next_call_pcm_bytes()` (validator-pinned: warm-up on call 0,
  steady-state thereafter), `next_call_pcm_byte_range()` for sizing
  the next call's output slice, and
  `advance_one_call(input_len, output_len)` to account for a completed
  call — validates both lengths against the validator-pinned per-call
  budget and steps the cursor. Pinned by
  `docs/audio/cook/spec/01-cook-decoder-structure.md` §5 (the per-call
  `RADecode` driver) and `docs/audio/cook/validation/04-cook-stream-
  validation.md` §5 (the 144-call cadence: 8 192-byte warm-up + 143 ×
  20 480-byte steady-state = 2 936 832-byte total).
- `Error::CallInputLengthMismatch { got, expected }` /
  `Error::CallOutputLengthMismatch { got, expected }` for the new
  session-level rejections.
- `tests/session_realstream.rs`: walks the bundled `FUN_RM_32.rm` to
  its 144 validated 465-byte payloads and runs `CallSession` over the
  full sequence — confirms the running cursor matches
  `DecodeConfig::total_pcm_bytes` at every step, reproduces the
  validator's 2 936 832-byte total exactly after 144 calls, and that
  mis-sized input/output buffers surface as typed mismatches without
  advancing the session state.
- `subpacket` module: `SubPacketLayout::from_config(&DecodeConfig)`
  derives the per-`RADecode` sub-packet split the driver `cook.dll!
  0x1260` enforces — `sub_packets_per_call` fixed-stride slots of
  `sub_packet_size` bytes each within one call's `frame_bytes`-byte
  input — and the validator-pinned PCM offset accounting (first-call
  warm-up + steady-state cadence). API: `slot_byte_range(slot)`,
  `call_byte_range(call_idx, slot)`, `iter_call(input)`,
  `pcm_offset_for_call(call_idx)`, `total_pcm_bytes(calls)`. Pinned by
  `docs/audio/cook/spec/01-cook-decoder-structure.md` §5 + `docs/audio/
  cook/validation/04-cook-stream-validation.md` §5.
- `Error::SlotOutOfRange { slot, slots_per_call }` /
  `Error::SubPacketInputLengthMismatch { got, expected }` variants for
  the new `subpacket` misuse rejections.
- `tests/subpacket_realstream.rs`: walks the bundled `FUN_RM_32.rm` to
  its 144 validated 465-byte payloads and confirms
  `SubPacketLayout::iter_call(packet)` partitions each into exactly 5 ×
  93-byte sub-packets that round-trip to the input; that the whole-
  stream `call_byte_range` values tile the 144 × 465 = 66 960-byte
  audio input with no gap or overlap; and that
  `pcm_offset_for_call(144) = 2 936 832` reproduces the validator's
  total-PCM figure exactly, with every adjacent pair after the warm-up
  advancing by the steady-state 20 480-byte budget.
- `SelectorFamily` enum + `SelectorFamily::classify(selector)` /
  `::is_parser_supported(selector)` API in `cookie`, classifying the
  cookie's leading 32-bit selector by the backend family the
  proprietary decoder's factory `cook.dll!0x1c60` would dispatch to
  (spec/01 §3.1): `MonoStereo` covers `0x01000001` / `0x01000002` /
  `0x01000003`, `Multichannel` covers `0x02000000`, and every other
  value is reported as `Unsupported`. `CookCookie::family()` returns
  the family of a parsed cookie (always `MonoStereo` today).
- `Error::NonExtendedSelectorNotSupported { selector }` returned by
  `CookCookie::parse` for the documented MonoStereo siblings
  `0x01000001` / `0x01000002` — same backend family as the validated
  `0x01000003` stream but a shorter cookie layout that spec/01 §3
  does not pin (DOCS-GAP). Distinct from `UnsupportedSelector` so a
  future shorter-cookie parser can be added without typed downstream
  callers losing their dispatch.
- `Error::MultichannelSelectorNotSupported { selector }` returned by
  `CookCookie::parse` for the multichannel `0x02000000` family
  (spec/01 §3.1). The backend factory would dispatch to the distinct
  multichannel backend (constructor `0x2260`); cookie body layout is
  not pinned by spec or the validator (the validated `FUN_RM_32.rm`
  stream is stereo) — DOCS-GAP.

### Changed

- `CookCookie::parse` no longer surfaces every `< 0x01000003` selector
  as `Error::UnsupportedSelector`. The two documented MonoStereo
  siblings (`0x01000001` / `0x01000002`) and the multichannel
  `0x02000000` selector now produce their family-specific GAP errors;
  `UnsupportedSelector` is reserved for values the backend factory
  `cook.dll!0x1c60` would reject with `0x80040005`.

### Earlier additions

- `descramble` module: the per-buffer XOR descramble — the first
  byte-touching stage of the `RADecode` decode driver. `xor_descramble`
  / `xor_descramble_into` run the word-wise (32-bit, little-endian) XOR
  pass; `xor_key(in_ptr, in_len)` computes the binary's per-call key
  `input_ptr ^ input_len` from explicit `u32` factors (no unsafe
  pointer-to-int). A trailing partial word (`len % 4 != 0`) is copied
  verbatim — a recorded tail-handling DOCS-GAP, the conservative
  self-inverse-preserving choice. Pinned by `docs/audio/cook/spec/
  01-cook-decoder-structure.md` §5 (the `0x1283` loop + Round-3 audit
  clarification) and `docs/audio/cook/validation/04-cook-stream-
  validation.md` §4.3.
- `CommonMode` toggle (`off()` / `on()` / `is_on()`) mirroring the
  context `+0x30` flag that gates the XOR pass: zero-initialised (off)
  by the constructor, set to `1` by `RASetComMode` (spec/01 §2). With
  `descramble_packet(common_mode, packet, key)` the off-path returns the
  input verbatim as a zero-copy `Cow::Borrowed` — the validated
  real-stream path (validation/04 §4.3 / §5) — and the on-path runs the
  XOR pass into a `Cow::Owned`.
- `tests/descramble_realstream.rs`: walks the bundled `FUN_RM_32.rm` to
  its 144 validated 465-byte audio payloads and confirms
  `descramble_packet(CommonMode::off(), pkt, 0)` is a byte-identical
  zero-copy `Cow::Borrowed`, and that the on-path is self-inverse and
  byte-count-preserving on the first packet and mid-stream packet 100
  for two arbitrary keys (the on-path has no bit-exact validator ground
  truth, so only its algebraic properties are pinned).
- `flavor::iter_flavor_records()`: iterator over every well-formed
  `(index, FlavorRecord)` pair in the vendored geometry table (exactly
  `FLAVOR_COUNT` = 31 pairs, in table order, ending on the
  single-subband sentinel at index 30 called out by `docs/audio/cook/
  spec/02-cook-flavor-and-extradata-layout.md` §1.1).
- `flavor::flavor_indices_matching_cookie(cookie)`: returns every
  flavor index whose record agrees with the four-tuple a cookie itself
  carries (channels, subband count, stereo mode, recovered
  samples-per-frame). On the validated `FUN_RM_32.rm` stream this
  returns both **21 and 22** because the cookie does not carry
  `frame_bytes` — they share `(channels=2, subband_count=32,
  stereo_mode=4, samples_per_frame=1024)` and differ only in
  `frame_bytes` (744 vs 1024). Pinned by `docs/audio/cook/validation/
  04-cook-stream-validation.md` §4.1 (cookie field-set) and §4.4
  (record-21 cross-check).
- `tests/realstream_decode_config.rs`:
  `fun_rm_32_cookie_matches_records_21_and_22` exercises the new
  multi-match API on the real-stream cookie and pins the four shared
  fields across every matching record.
- `tests/realstream_fixture.rs`: wire-level cross-check of the bundled
  `tests/fixtures/FUN_RM_32.rm` RealMedia file against
  `docs/audio/cook/validation/04-cook-stream-validation.md`. The test
  pins the fixture's SHA-256
  (`ae7804ce179f7d8d907f67ac3e17c0da560e05c7730e1c45a04c1d19a2e45d5c`),
  walks the top-level chunk sequence
  (`.RMF`(18) / `PROP`(50) / `MDPR`(172) / `MDPR`(627) / `CONT`(26) /
  `DATA`(68706)), extracts the 16-byte Cook cookie from the audio
  `MDPR`'s 94-byte type-specific-data (anchored at the trailing
  `01 07 00 00 00 00 00 10` lead-in), walks all 144 audio packets in
  `DATA` (each `[12-byte packet header][465-byte payload]`), and feeds
  the result through `DecodeConfig::from_inputs` to confirm the
  validator's 5 sub-packets/call, 20 480 PCM bytes/call steady-state,
  8 192-byte first-call warm-up, and 2 936 832-byte total PCM
  accounting hold bit-for-bit on the bundled bitstream. The test
  carries its own embedded SHA-256 so the crate stays dependency-free.
- `tests/fixtures/FUN_RM_32.rm` (69 765 B): real RealAudio Cook stream
  (flavor 21, stereo 44 100 Hz, 1024-sample frames, 32 subbands) used
  by the new integration test. Mirrors the validator's fixture under
  `docs/audio/cook/fixtures/`; the bundled copy keeps the published
  crate self-contained.
- `EXTENDED_COOKIE_LEN` and `SELECTOR_EXTENDED` re-exports at the crate
  root for downstream consumers building their own RealMedia demuxers.
- `init` module: `DecodeConfig::from_inputs(cookie, descriptor, flavor,
  frame_bytes)` wires the per-stream open-time geometry pinned by
  `docs/audio/cook/validation/04-cook-stream-validation.md`. The
  derived config records `sub_packets_per_call = frame_bytes /
  sub_packet_size` and the steady-state PCM budget
  `pcm_bytes_per_call = sub_packets_per_call × samples_per_frame ×
  channels × 2`, plus `warmup_pcm_bytes` (two-frame first-call
  overlap-add) and `total_pcm_bytes(calls)` accounting. Rejects every
  divide-by-zero (`+0x06 = 0`, `+0x0a = 0`), cookie/flavor mismatch,
  and non-integer `frame_bytes / sub_packet_size` ratio.
- `Descriptor` struct mirroring the two `RAInitDecoder` `u16` scalars
  (`channels_divisor = +0x06`, `sub_packet_size = +0x0a`) named by
  their validated runtime role.
- `RADECODE_FLAGS_DECODE = 1` public constant: the validator-pinned
  `RADecode` `flags` value that enables backend frame-decode
  (`(~flags) & 1 = 0` reaches the backend's decode/observe gate).
- `PCM_BYTES_PER_SAMPLE = 2` public constant pinning the 16-bit
  LE sample format the decoder emits.
- `Error::ZeroDivisorChannels`, `Error::ZeroDivisorSubPacketSize`,
  `Error::CookieFlavorMismatch`,
  `Error::FrameNotDivisibleBySubPacket { frame_bytes, sub_packet_size }`
  for the new init-time rejections.
- `tests/realstream_decode_config.rs`: end-to-end cross-check of the
  derived `DecodeConfig` against the `FUN_RM_32.rm` numbers (144
  `RADecode` calls → 2 936 832 PCM bytes total; 20 480 bytes per
  steady-state call; 8 192 first-call warm-up; 16.649 s wall-clock).

## [0.0.2](https://github.com/OxideAV/oxideav-cook/releases/tag/v0.0.2) - 2026-05-30

### Other

- Round 2: vendor 8 extracted DSP tables with self-validating loaders
- Round 1: flavor geometry table loader + extradata cookie parser
- Round 0 — clean-room rebuild scaffold (orphan master)

### Added

- Flavor geometry table loader: `flavor_record(index) -> Option<FlavorRecord>`
  reads the 31 well-formed per-flavor records from the vendored facts
  table `tables/flavor-geometry-table.csv` (parsed on demand, never
  retyped into source).
- Extradata cookie parser: `CookCookie::parse` reads the big-endian
  per-stream cookie for the extended (`>= 0x01000003`) selector, recovers
  samples-per-frame, and cross-checks the cookie against its named flavor
  record (`matches_flavor`). Pinned against the real `FUN_RM_32.rm`
  stream (flavor 21) in `tests/cookie_realstream.rs`.
- `Error::CookieTooShort` and `Error::UnsupportedSelector` variants.
- `tables` module vendoring the remaining eight extracted DSP parameter
  tables (two 127-entry power-of-two ladders, per-category gain-step /
  gain-bias / level-count triples, the 11-entry reciprocal averaging
  table, the 51-entry monotone category-index LUT, and the five
  Princen-Bradley MDCT half-windows of lengths 3 / 7 / 15 / 31 / 64),
  each `OnceLock`-cached and self-validating against the constraint
  stated in its clean-room `.meta` (f32-exact equality with `2^k`, TDAC
  identity, monotonicity).

### Changed

- Clean-room rebuild from a fresh orphan `master`. The previous
  implementation was retired by the OxideAV docs audit dated
  2026-05-06; the prior history is preserved on the `old` branch.
  See `README.md` for the rebuild scope and the strict-isolation
  workspace the Implementer rounds will draw from.
