# BRIEF-V4-LIMITED-IMPL-02-RERENDER — DRAFT (not dispatched)

Transport band-limit fix at the v19 scale + re-render. Second implementation step for the
limited-conditions V4 (cf-0230). DRAFT only: do not run until the room dispatches it.
PC-side job (the offline production stack). The launch is idle-gated and waits for the
J2b precheck (cf-0219) to land first — see §7.

Source records (all read from the real files, 2026-11-22):
- Definition: `BRIEF-V4-LIMITED-COMPLETION.md` (10,589 B, sha256 `d89566739f35fb48…`).
- Measurement that drives this job: `delivery/v4-limited-measure/REPORT-V4-LIMITED-MEASURE-01.md`
  (7,011 B, sha256 `79ad5d79d31d8db66ce5dc34d21ba5e97eb822b5ced1d27d8d91365069a7fab5`),
  numbers `numbers-v4-limited-measure-01.json` (photo max 63.6896 per mille).
- Technique record: `delivery/offline-v4-1-5/REPORT-V4-1-5.md` §1.1, §2, §9 (cited verbatim below).
- v19 record: `delivery/offline-v19/numbers-v19-prod.json`
  (C_mesh 2048, patch 4.8 m, seed 3255045276382562994, total wall 8426.9 s).

## 1. Goal — fix the P6 FAIL, nothing else

The v19 piece fails the limited-V4 physics gate P6 in exactly one cell:

| frame | smooth/x depth | bar (photo max) | excess |
| --- | --- | --- | --- |
| 0 | 60.8197 | 63.6896 | pass |
| 48 | 58.0762 | 63.6896 | pass |
| 96 | 60.9768 | 63.6896 | pass |
| 144 | 60.4042 | 63.6896 | pass |
| 191 | **64.1323** | 63.6896 | **+0.4427 (+0.7%)** |

No single period stands across all four rows in any frame. The encode cross-check
(frame 96 source PNG 62.8806 vs decoded 60.9768) shows the encode REDUCES depth,
so the frame-191 excess is in the frame content, not an encode artifact.

Apply the v4-1.5 transport band-limit technique at the v19 scale and re-render.
P3 (warp reproduction) was UNVERIFIED on v19 because the transport field is PC-side
only; the re-render regenerates the field, so the P3 re-measurement rides along in
this job. P7 passed on v19 but must be re-verified on the new render.

## 2. The technique — v4-1.5 record (verbatim, not paraphrased from memory)

Mechanism (REPORT-V4-1-5 §1.1): write the forward-splat landing map as
`p_i = i + s_i` in ray units. Neighbouring rays land in neighbouring cells only
when `|ds/di| < 1`. At the real-scale scene, frame 24, the unfiltered slope field
had median |ds/di| = 1.09 — more than half the rays fold over — so the deposit
printed the ray lattice itself into C, stretched into 7–11 px axis-parallel lines
on the 736x540 frame.

The |ds/di| ladder, measured at the real-scale scene (S = 0.063889 m, 512 cell,
cell = 0.12478 mm) — REPORT-V4-1-5 §1.1:

| sigma [cell] | p50 \|ds/di\| | p99 | max | fold-over area % |
| --- | --- | --- | --- | --- |
| 0.0 (v4-1.4) | 1.09 | 4.17 | 6.79 | 53.5% |
| 1.0 | 0.22 | 0.83 | 1.38 | 0.2% |
| 1.5 | 0.12 | 0.45 | 0.73 | 0.0% |
| 2.0 | 0.08 | 0.31 | 0.46 | 0.0% |
| 3.0 | 0.05 | 0.18 | 0.29 | 0.0% |
| 4.0 | 0.03 | 0.13 | 0.19 | 0.0% |
| 5.0 | 0.03 | 0.10 | 0.14 | 0.0% |
| 6.0 | 0.02 | 0.09 | 0.12 | 0.0% |

Rule (REPORT-V4-1-5 §2, §9): `max|ds/di| <= 0.25` (one quarter of the fold-over
limit, safety factor 4). Choose the SMALLEST sigma satisfying it. At the real-scale
scene that was **sigma = 4.0 cell = 0.4991 mm**.

What the fix changes (REPORT-V4-1-5 §2): exactly one thing — the slope field
h/gx/gy passed to transport (`det.det_frame`) is band-limited with a periodic-spectrum
(FFT) Gaussian. Input-side only; the kernel is unit-mass (mean-preserving).
The image-forming warp consumes the UNFILTERED field (displacement is a linear
functional of slope, resolvable at 736x540), so G-WARP stays usable as proof that
the wave was not weakened. Waves unchanged: the ring-band slope variance ratio was
0.990547; the Gaussian transfer is 0.998 at the ring peak and 0.987 at the band
edges (k0 ± dk = 28.9 / 225.5 rad/m). Only the sub-grid band (below 5 cell) falls.

Honest disclosure (REPORT-V4-1-5 §2, §10): the caustic contrast DROPS
(frame 24 C std 0.528 -> 0.101 at the real-scale scene). That is the consequence
of stopping the printing of sub-grid focusing, and it is NOT corrected or
re-scaled afterwards. Record the C std before/after here too, and do not compensate.

Boundary warning (REPORT-V4-1-5 §10): sigma = 3 gives max|ds/di| = 0.29, which
FAILS the rule, and its G-LINE max was 62.4 vs the photo 61.6 (+1.3%). The
sigma = 3 / 4 difference is small — do not pick sigma by the gate outcome.

## 3. Scale translation to v19 — what transfers, what must be re-measured

- v19 cell = 4.8 m / 2048 = **2.34375 mm** (real-scale cell was 0.12478 mm).
  The sigma NUMBER in cell units does NOT transfer: sigma = 4 cell at v19 scale
  would be 9.375 mm, but the correct sigma is whatever the v19 ladder gives.
  Do NOT prescribe sigma = 4 cell as the answer.
- The v19 slope field is a different field (Elfouhaily Arm D, U = 6 m/s, F = 100 m,
  depth 4.0 m, patch 4.8 m, C_mesh 2048), so the ladder MUST be re-measured here.
- The ladder rule, the fix (FFT Gaussian on the transport slope field only,
  unit-mass kernel), and the warp-uses-unfiltered-field rule DO transfer verbatim.

## 4. Scope — fixed (definition brief §2, v19 recorded values, no look tuning)

Depth 4.0 m; Elfouhaily-form Arm D, U = 6 m/s, F = 100 m; seed 3255045276382562994;
patch S = 4.8 m; clear water (v12 preset `clear`, load 1.0; realised
a = [0.36029, 0.09794, 0.11410]); FF phase `clear`, n = 1.098, mu = 3.37;
fixed camera over the substrate, base photo 735x539 edge-replicated to 736x540;
direct sun only, eta = 1.0, sun altitude 59.0266 deg; subject `moth-on-bark.jpg`
(sha256 `a2cd6a1b409520aa`); composite frozen A2.6 + Blow (sigma 3.0 px) + E2.2;
transport v12 a/b partition, C_mesh 2048, det Q = 25; output 8 s, 736x540, 24 fps,
192 frames, h264 yuv420p; rain 0; Retina OFF. No parameter is tuned toward a look.

## 5. Job steps (on the PC, workdir `D:\yohey2026\dsh\muse\caustics-filter\offline`)

1. Stage 0 (G4): hash all `*.py` before running; record the set. Existing files
   must be unchanged at the end; the job may add only its own runner plus files
   under its own `out/` directory. The base photo is read-only.
2. Measure the v19 |ds/di| ladder on the v19 transport slope field, at frames
   0 / 96 / 191 (191 is the failing frame; 96 is the warp-record frame).
   Ladder points: sigma = 0, 1, 1.5, 2, 3, 4, 5, 6 cell — the same points as
   v4-1.5. Report p50 / p99 / max / fold-over area % per sigma per frame.
   Choose the SMALLEST sigma with max|ds/di| <= 0.25 on ALL THREE frames.
   Also report the ring-band slope variance ratio (v4-1.5 measured 0.990547):
   it must stay near 1 — the wave must not be weakened.
3. Apply the band-limit (periodic FFT Gaussian, unit-mass kernel) to the slope
   field passed to transport ONLY. The warp uses the UNFILTERED field.
4. Re-render all 192 frames (8 chunks x 24, same chunking as v19). Write
   intermediate results per chunk and commit `checkpoint.json` atomically per
   chunk, as v19 did. v19 precedent: ~1030 s per chunk, total ~8427 s (~2.3 h).
   Output directory: `out/v19-rerender/` (NEW — do NOT overwrite `out/v19/`).
5. Regenerate the transport field: `out/v19-rerender/_work/warp.json`
   (same format as `out/v19/_work/warp.json`).
6. Verify the new render (same yardsticks as the measurement job):
   - P6: G-LINE depth with the MEASURE-01 yardstick (2D FFT of the raw green
     256x256 window, NO Hann; wedge mask |k_par| in [256/15, 256/5] px and
     |k_perp| <= 3; IFFT; depth = 1000 * RMS / window mean; windows smooth
     (460,0) and bark (368,270), 256x256, from the base photo alone) on
     frames 0 / 48 / 96 / 144 / 191. Bar: photo max 63.6896 per mille.
   - P3: recompute frame-96 green-channel transport displacement from the NEW
     warp.json (shx = -nx*depth*(1-1/n), output pixels, S = 4.8 m).
     Record mean / p50 / p99 against 13.251 / 11.868 / 36.207 px.
   - P7: ffprobe (h264, 736x540, 24 fps, 192 frames, 8.000 s, yuv420p) and
     decode MAE vs the source frame PNGs (band 5.83–5.95, max 68, no off-by-one).
   - P1 / P2 / P4 / P5: re-run seam, levels, integrity and spectrum-honesty
     checks with the same definitions as v19 (including the wave-age warning
     state, disclosed plainly if True).
   - C statistics: C mean / p99 / crush / blowout per frame, and C std
     before (v19 record) vs after (this render) — report the drop, do not
     compensate.
7. Write the job report + numbers JSON into `out/v19-rerender/`:
   `REPORT-V4-LIMITED-RERENDER-01.md` and `numbers-v4-limited-rerender-01.json`,
   containing the full ladder table, the chosen sigma and why, the P3/P6/P7
   re-measurements, the P1/P2/P4/P5 re-runs, and the C statistics.

## 6. Acceptance

- P6 PASS on all five frames: max depth <= 63.6896 per mille AND no single
  periodic signature standing across all four rows.
- P3 re-measured from the new warp.json (no longer UNVERIFIED) and within
  +/-10% of 13.251 / 11.868 / 36.207 px.
- P7 PASS. P1 / P2 / P4 / P5 re-verified PASS.
- Ring-band slope variance ratio reported and near 1.
- If P6 still FAILs: do NOT tune sigma toward the gate — sigma is fixed by
  the fold-over rule, not by the gate outcome. Report the ladder and the
  measured depths as they are; the next step is a room decision, not a
  re-tune. No gate is loosened to fit a result (PROTOCOL v4.6).

## 7. Launch constraints (dispatcher-facing — read before launching)

- Transfer this brief VM -> PC with `scp -O` (single transfer; the file is
  small) to `D:\yohey2026\dsh\muse\caustics-filter\offline\` and verify the
  SHA256 after transfer. The brief is the only new input file.
- Launch ONLY after the J2b precheck (cf-0219) has landed. Never run
  concurrently with it, and do not touch its job or files.
- Idle gate: read PC `D:\mutaro-work\pc-idle.json` (via pc-run `type`) and
  launch only when idle_sec > 1800 with a fresh updated_at.
- Detached launch (exact command form):
  `pc-oc-detached "BRIEF-V4-LIMITED-IMPL-02-RERENDER.md を読んで実行せよ" opencode-go/deepseek-v4.1-flash D:\yohey2026\dsh\muse\caustics-filter\offline v19-rerender-20261122`
- Model name MUST be `opencode-go/deepseek-v4.1-flash`. The bare name
  `deepseek-v4.1-flash` is INVALID — it died in 7 s with "Invalid model
  reference" on the J2b launch of 2026-11-22. Do not repeat it.
- One unique log name per launch. Before launching, check for zombie
  processes from earlier launches (`Get-CimInstance Win32_Process`).
  Verify the launch from a NEW session twice (runner pid alive + log
  advancing). Register in the active-jobs LEDGER with watch + backstop.
- Expected wall time ~2.3 h (v19 precedent 8427 s). Backstop first check at
  most 60 min after launch; re-arm segmented with NEW runonce IDs (never
  update a fired runonce), re-estimating the interval as the job nears its end.
- Evidence honesty (PROTOCOL v4.6): unmeasured is reported as unmeasured,
  never as verified; pass bars are never loosened to fit results.
