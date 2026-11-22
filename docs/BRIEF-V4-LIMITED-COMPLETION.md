# BRIEF-V4-LIMITED-COMPLETION — 限定条件 V4 の完成の定義

Status: DEFINITION (2026-11-22). Owner: cf-0230. Decision: user 2026-11-22 (cf-0229) — complete a limited-conditions V4 first, before a general-purpose one. This brief fixes WHAT "done" means for the limited scene. It does not wait for the stage-4 spec closure (cf-0224 R9 adoption), the flow J2b precheck (cf-0219), or the bed line (cf-0180, frozen unless needed); those run in parallel and feed later generalization.

Rules this brief follows: PROTOCOL v4.6 (freeze rule, no whole-spec re-deliberation after measurements, remand reasons limited to evidence-backed blockers, gate separation, the never-loosen list, Astra follow-through rule). Physics-first is non-negotiable: Snell, Fresnel, energy conservation; no arbitrary curvature inflation; evidence honesty (unmeasured is never reported as verified; pass bars are never loosened to fit results).

## 1. Inventory of existing verified outputs (read from the real delivery files, 2026-11-22)

| candidate | file | size / sha256 | built | gates passed | role for the limited scene |
| --- | --- | --- | --- | --- | --- |
| v19 (deep water) | `delivery/offline-v19/piece-8s-v19-photo.mp4` | 25,066,078 B / `fca37ce037122b43…` | 2026-11-11 | G1 seam, G2 levels, G3 encode, G4 integrity — all PASS (REPORT-V19-PROD8S.md) | **THE BASE.** The ~4 m scene, already built and gated. Mid frame `frame-0096.png` (918,820 B, sha256 `41b3c3d58c0340d9…`) is the candidate still. |
| v20 (shallow comparison) | `delivery/offline-v20/piece-8s-v20-v2cond.mp4` | 20,171,073 B / `cd87f8ba0ec34015…` | 2026-11-12 | G1–G4 all PASS (REPORT-V20-PROD8S.md) | NOT the scene: depth 0.6 m, algae_pond. Kept as the shallow reference only. |
| v4-1.5 (real-scale test) | `delivery/offline-v4-1-5/piece-2s-v4-1-5-realscale.mp4` | 4,116,351 B / `992f6bae512debc5…` | 2026-11-13 | 5 gates PASS (G-LINE, G-MOVE, G-WARP, G-LEGACY, G-OUT) | Technique, not a scene: the transport band-limit fix (sigma=4 cell) that removed the grid lines. Test scene only (patch 0.0639 m, depth 0.015 m). |
| out-view cuts | `out-view/current-output-v20-1s.mp4` / `current-frame-v20.png` | 1,323,549 B / 731,674 B | 2026-11-21 | (cuts of v20, shown to the user 2026-11-22) | Presentation cuts of the shallow piece, not evidence. |

What is MISSING for the limited scene (the gap this brief closes):
- (M1) The v19 piece was never measured for the grid-line signature (G-LINE). v4-1.5 proved the C-stage fold-over exists in its own regime and fixed it by band-limiting the transport slope field; whether the same signature stands in the v19 4 m regime is unmeasured.
- (M2) The expression gate was never run on the v19 candidate still (no Gemini seat judgment against the project's aim).
- (M3) v19's `warn_extrapolated_wave_age` is True (omega_c = 7.296 rad/s > 5): the Elfouhaily spectrum is used outside its calibrated wave-age range. Disclosed in the v19 report, but not yet decided as acceptable-or-not for the limited completion.

## 2. The scene — fixed conditions (taken from v19, the inventoried verified output)

No condition is tuned toward a look. Every value below is v19's recorded value.

| item | fixed value | source |
| --- | --- | --- |
| Water depth | 4.0 m | v19 cell (REPORT-V19 §2, numbers-v19-prod.json scene.cell.h) |
| Spectrum | Elfouhaily-form, Arm D (v3.10, v15 merged default), U = 6 m/s, F = 100 m | v19 cell |
| Seed | 3255045276382562994 | v19 (verified equal to `state.derive_seed(recipe, 1)`) |
| Patch | S = 4.8000 m (lambda_p 0.4317 m, S/lambda_p = 11.118, doublings 2) | v19 measured cell quantities |
| Water surface state | v3.10 spectrum field; realised sigma^2 = 0.0205707 rad^2, H_s = 0.023410 m, rms slope 0.143425 | v19 measured |
| Medium | clear freshwater, v12 preset `clear` (load 1.0; a_part [0.015, 0.02, 0.035], b_part [0.045, 0.055, 0.075]); realised a = [0.36029, 0.09794, 0.11410], b = [0.04593, 0.05691, 0.07876], c = [0.40621, 0.15485, 0.19287] 1/m | v19 §2 |
| Phase function | v16 FF phase `clear`, n = 1.098, mu = 3.37 (Jonasz clear-water fit); <theta^2> = 0.09381 rad^2; FF-CDF kernel, rms radius 223.68 px, halo captured 0.9212 | v19 §2 |
| Viewpoint / framing | Fixed camera over the substrate; base photo decoded 735x539, right+bottom 1 px edge-replicated pad to 736x540 (v2 production loop convention, pixel-checked) | v19 §2 |
| Lighting | Direct sun only, eta = 1.0 (no sky block), sun altitude 59.0266 deg | v19 §2 |
| Subject | `moth-on-bark.jpg` (sha256 `a2cd6a1b409520aa`), the v2 production loop's base | v19 §2 |
| Composite | Frozen A2.6 + Blow (lowpass sigma 3.0 px) + E2.2, substrate gain (1,1,1); g1 from `smith_g1_beckmann` on the realised slope per frame | v19 §2 |
| Transport | v12 a/b partition (T_bal = [0.033834, 0.275043, 0.200332], H = [0.072572, 0.243287, 0.292535]), C_mesh 2048, det Q = 25 | v19 §2 |
| Output | 8 s, 736x540, 24 fps, 192 frames, h264 yuv420p crf-18 | v19 G3 |
| Rain | 0 mm/h | v19 §2 |
| Observer post-stage | Retina OFF (v7 observer post-stage not in this path) | v19 §2 |

## 3. Implementation base

The PC offline production stack (`D:\yohey2026\dsh\muse\caustics-filter\offline`): `run_v19_prod.py` + `v12_water` + `run_v16_water` + `det` + the frozen composite. The code lives on the PC only; the VM holds delivery records and briefs. No pre-existing `.py` is modified (G4 integrity); a job may add only its own runner plus files under its own `out/` directory.

The stage-4 spec (R9 draft and its L_vol fix) is NOT needed for this scene and NOT a dependency: the offline stack's transport is the v12 det implementation, already gated by G1–G4. The re-measurement (cf-0227) and the R9 arithmetic check (cf-0228) feed later generalization, not this scene. The flow J2b line (cf-0219) and the bed line (cf-0180) are separate lines and out of scope here.

## 4. Physics gate — pass conditions (concrete, measurable)

All conditions must pass. A FAIL in any one is a blocker (evidence-backed, per PROTOCOL v4.6 remand rule); improvement suggestions are recorded as notes, not as remand reasons. Measured with the same definitions as the v19 report unless stated otherwise.

| id | condition | value / threshold | source of the number |
| --- | --- | --- | --- |
| P1 seam | Quantisation proof: every active mode on an integer multiple of 2pi/8 s; max phase deviation at t=8 s ≤ 1.2e-4 rad; C seam residual ≤ 1e-3 of one frame step | v19 G1 measured: max phase dev 1.2e-4 rad, C residual 2.57e-4 of one frame step | v19 G1 (branch b); branch (a) bit-exact zero is NOT required (float32, disclosed) |
| P2 levels | C mean 1 ± 0.02 for ≥ 95% of frames; crush (< 0.02 linear) < 5% per frame; blowout (ACES > 0.98) = 0 | v19 G2 measured: 192/192 frames in band, crush max 4.6319%, blowout 0 | v19 G2 |
| P3 warp | Green-channel transport displacement at frame 96 reproduces the v19 record within ±10%: mean 13.251 px, p50 11.868 px, p99 36.207 px (same yardstick: shx = -nx*depth*(1-1/n), output pixels, S = 4.8 m) | v19 §4 record | v19 §4 |
| P4 integrity | Stage-0 hash set of `*.py` vs end-of-job: changed 0, added only the job's own runner, removed 0; new files confined to the runner + the job's `out/` dir; base photo read-only | v19 G4 measured | v19 G4 |
| P5 spectrum honesty | H_s, sigma^2, rms slope, omega_c and `warn_extrapolated_wave_age` are reported; if the warning is True, the report states plainly that the spectrum is used outside its calibrated wave-age range (not hidden) | v19 measured: H_s 0.023410 m, sigma^2 0.0205707, rms slope 0.143425, omega_c 7.296 (warning True) | v19 §2 |
| P6 grid lines | G-LINE statistic (v4-1.5 definition: axis-parallel 5–15 px band-pass depth, no pre-highpass, same smooth/bark windows from the base photo) on frames 0 / 48 / 96 / 144 / 191: max depth ≤ the base photo's max (63.7 per mille), and no single periodic signature standing across all four rows | v4-1.5 yardstick: photo max 63.7, v4-1.5 max 60.7 | v4-1.5 §3; M1 — UNMEASURED on v19 |
| P7 encode | h264, 736x540, 24 fps, 192 frames, 8.000 s ± 1 frame, yuv420p; decode MAE vs source PNGs within the v19 recorded band (5.8–6.0 levels) with no frame off-by-one | v19 G3 measured | v19 G3 |

## 5. Expression gate — pass conditions (Gemini seat)

Per the room rule, visual judgment for implementation-critical work is Gemini's seat (AI Studio, Gemini 4 Hydrogen, fixed; no substitute model). The seat is shown the candidate still (`frame-0096.png`, sha256 `41b3c3d58c0340d9…`) and the base photo (`moth-on-bark.jpg`), plus the aim statement below. Pass requires a "pass" verdict on all three criteria, with reasons quoted verbatim in the judgment record:

| id | criterion | what the seat judges |
| --- | --- | --- |
| E1 distortion | The subject is distorted past recognition at first glance, yet the image makes the viewer ask what it is (the project's stated aim) | against the base photo and the aim statement |
| E2 no lattice | No visible axis-parallel grid / lattice lines in the frame | against the candidate still, full frame |
| E3 no physical absurdity | No caustic or warp pattern that reads as detached from the water motion (e.g. caustics floating off the substrate, warp unrelated to the wave field) | against the candidate still |

The expression gate is judged separately from the physics gate (PROTOCOL v4.6 gate separation). Passing the physics gate is a fixed achievement even if the expression gate is still open; passing the physics gate is NOT called final-goal achievement.

## 6. Explicitly OUT of scope for this limited completion

- Generalization: other depths, other media (algae_pond etc.), other subjects, other viewpoints, other lighting.
- Rain (0 mm/h fixed).
- The bed line (§6): frozen unless the main-path physics verification needs it (cf-0180).
- The flow line (v4-1.15 / J2b, cf-0219) and the stage-4 spec closure (cf-0224).
- The Retina observer post-stage (OFF).
- Any grade / look tuning: no parameter is tuned toward a look; the scene line is fixed (see §2).

## 7. Completion declaration

The limited V4 is complete when: the candidate piece (v19 or its re-render under this brief, if a fix is needed) passes P1–P7 AND E1–E3, the reports record all measured values (including the wave-age warning state), and the closeout names the evidence files with hashes. The v19 piece already passes P1–P5 and P7 by its own report; the open items are P6 (M1), E1–E3 (M2), and the wave-age decision (M3). The first implementation dispatch is the measurement job in BRIEF-V4-LIMITED-IMPL-01-MEASURE.md.
