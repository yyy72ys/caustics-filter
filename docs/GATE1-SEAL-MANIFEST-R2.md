# GATE1-SEAL-MANIFEST-R2 — cf-0333 Gate 1 revision

- Job: cf-0333 Gate 1 revision (solver fix + re-seal)
- Brief: `BRIEF-CF0333-GATE1-REV.md`, 69 lines, SHA256 `72D24DCB63733BCFBFF296CEDEB63390942804EB9CC988B34A336CC9CE36283E`
- Date: 2026-12-07 (JST)
- Scope: P0 solver/facet, P1 aperture search, P2 pixel/sample association, P4 SPEC update, P5 T1–T8 tests, re-seal.
- **Verdict: PASS (Gate 1 revision)**, with the Gate 2 handover conditions in §11 and the residual risks in §12.

This manifest supersedes `GATE1-SEAL-MANIFEST.md` (cf-0329) as the Gate 1 seal for the cf-0333 revision. The old manifest and old cf-0331 results remain on disk as history.

---

## 1. Absolute-rule compliance

- The four production configs (`PRESET-main.json`, `production-patches.json`, `evaluation-pixels.json`, `production-seeds.json`) were **not modified**. Their SHAs are unchanged from cf-0329 (§3).
- Frozen tolerances `0.5 px` / `5%` / `E <= 1.0` and the allocation `E = e_a + e_b2 + e_d′` were **not changed**. `T8ToleranceUnchangedTest` parses the solver and the SPEC and checks them.
- Production test (3), (b2), and (d′) were **not executed**. No production surface realisation was generated. No production b/E/acceptance value was computed.
- `production/results/` was **not deleted and not added to**. The cf-0331 Gate 2 FAIL files are left in place (§3.3).
- No network, no nested dsh session, no cold-read session was launched by this job.
- Dev data only for verification: the dev surface is 1,793 nodes (0.714 mm) of the development patch with seed `20261207`; no production pixel/water value is a test input.
- The one-way ratchet was respected: the implementation was fixed, never the tolerances or E allocation.

---

## 2. Sealed artifacts

| Artifact | Lines | SHA256 | Role |
|---|---:|---|---|
| `BRIEF-CF0333-GATE1-REV.md` | 69 | `72D24DCB63733BCFBFF296CEDEB63390942804EB9CC988B34A336CC9CE36283E` | authority |
| `SPEC-CLEAN.md` | 470 | `3807EFD5DB4E141541C6890FFFCD643194CC452BB04C53B791DC1098DED0ACBE` | contract (v1.4) |
| `dev-probe/v4_4_1_solver.py` | 2,785 | `CE030B3C3F80DB28F0D1200953B04B1341BC6BF43A180F8DE982842A68BAB69F` | P0/P2 solver |
| `dev-probe/test_unit_solver.py` | 1,884 | `D49A45285E18F81BBB8C895817573884015CED8FAE548C26470551295F677AC6` | 59 tests |
| `offline/out/cf0333-gate1-rev/gate2_harness_r2.py` | 2,252 | `AA517B31725217B5F1A6CAA6E22A594A2D8E80748A0109F54EA4F56598F20B9E` | Gate 2 harness R2 |
| `audit_bundle.py` | 1,024 | `2EE19AC1AD3D53309D5D2DE25B5CD2C25FF9CA1EC0F3F29DAF7E0FD433299DD9` | audit script |
| `ARCHIVE-50-ITEMS.md` | 186 | `49719A33838892BE0081C6F2E599C28BABB8E3E7E8E5DC0F1B9C7456C084C803` | frozen archive |

Seal fixed point (verified by C1):

- SPEC normalized SHA (64 hex after `audit-script-sha256:` zeroed) = `6C89CB83727CAE4389BBDC247FF2D93C2144EDA9FD1990D23BFDE6285821C617`.
- `audit_bundle.py` SHA `2EE19AC1…` equals the SPEC §7.3 seal line.
- Solver/test SHA, line counts and `EXPECTED_TEST_COUNT=59` agree between SPEC §2.1, the SPEC header, and `audit_bundle.py`.

SPEC §7.3 records the update procedure and the fixed-point normalization. The audit script’s own SHA is the only self-reference; the normalized SPEC excludes exactly that 64-hex field.

---

## 3. Production inputs and results (untouched)

### 3.1 Production configs (unchanged from cf-0329)

| File | Lines | SHA256 |
|---|---:|---|
| `production/PRESET-main.json` | 85 | `053B254CDE0161FE2A101849BE6F0E308DFDD48E7D0EAF07A5126F7CB9D749EF` |
| `production/production-patches.json` | 177 | `11BE196CB75CABD8C12A1B2B1CF8CBF9529091005055327110D06EB2D978C1A6` |
| `production/evaluation-pixels.json` | 12,520 | `68AD10EB7182F707B00216FF47B8FD953F0E612850804A5CE1018C99338A2626` |
| `production/production-seeds.json` | 21 | `2CD1E4DAD4C24173D2B579B2D2B2C462D1E9E72A6323C81D0B3CD8BC3B325967` |

`evaluation-pixels.json` contains 3,123 pre-registered sensor pixels. The set is not modified, added to, or sampled by this job.

### 3.2 Production results left in place

| File | Lines | SHA256 |
|---|---:|---|
| `production/results/gate2_results.json` | 725 | `C1D043F24442E69ABF87438AA947643E7051F027A171AB2847476C58ADD9E5B5` |
| `production/results/gate2_per_pixel.csv` | 9,370 | `3EBCD13701C111162FAF70929DD51EB0B0D9B80209C991D97AEC608C88877358` |
| `production/results/gate2_report.md` | 88 | `4DDCBEBE48577E9A46F0F27599AACA61A41A6E102EB234642908C1E6256E9000` |

These are the cf-0331 Gate 2 FAIL outputs. Gate 1 neither deletes nor augments them. Before a Gate 2 re-run, the harness `archive_existing_results()` moves them to `offline/out/cf0333-gate1-rev/production_results_cf0331/` and verifies that the result directory is empty before writing.

---

## 4. P0 / P1 / P2 fix evidence

### 4.1 P0 — in-cell model is the analytic model

- Registered patches: `generate_patch_surface(..., analytic=True)` installs `AnalyticPatchModel`; the cell height is
  `h = 0.5·κ_base·(x²+y²) + Σ amp·cos(k·(x cosθ + y sinθ) + phase)`.
  The old bilinear facet is retained only as the legacy control.
- Sampled grids: `make_grid_frames(..., curvature_consistent=True)` is the default. The cell model is a C1 bicubic Hermite patch built from corner `h, h_x, h_y, h_xy`; the corner derivatives use 5-point central differences and reproduce a quadratic exactly.
- Dev facet evidence (pixel `[1024,751]`, κ=−5 /m):
  - analytic roots: 4, at cells `(899,893)`, `(898,892)`, `(897,893)`, `(898,893)`;
  - legacy bilinear facet: **0 roots** on those four analytic-root cells (the cf-0331 Gate 2 signature);
  - Hermite facet: **14 roots** in the union search, all accepted roots inside their source cell (`hermite_roots_inside_cell=True`);
  - Hermite `|J_s − J_analytic| / J_analytic` max = `2.11697323666794e-4` (< 1e-2);
  - legacy bilinear `|J_s − J_analytic| / J_analytic` max = `0.9961293451793632` (~99.6% wrong), and the determinant sign is wrong;
  - Hermite root shift from the analytic roots: `9.044205478598393e-09 m`;
  - legacy unbounded root shifts from the source cell: 3.328–15.703 cells (T1/T3).
- T1, T2, T3 lock these facts. T3 confirms the fixed facet’s root is in the source cell; the old extrapolated root is not rescued.

### 4.2 P1 — aperture-inclusive search/seeding

- `pupil_backprojection_seeds` backprojects the pixel centre through each of the four pupil points and supplies those cells as Newton seeds.
- `aperture_union` unions those cells with `compute_footprint(..., include_aperture=True)` and a small halo.
- Dev evidence (138 dev pixels):
  - chief-only candidate cells: `116`;
  - aperture union candidate cells: `2115`;
  - full union (including footprint/halo): `3715`;
  - pupil seed points fed to the union: `528`.
- T5 checks that every pupil backprojection cell found for a valid pixel is in the union, that the aperture union is a strict superset of the chief-only union, and that at least one valid pixel has all four pupil seeds. At the patch rim, some backprojections miss; those pixels fall back to the chief halo and the missing count is recorded, not hidden.

### 4.3 P2 — pixel/sample association by tracked q

The production/dev path is the forward path explicitly allowed by the brief:

1. Backproject the pixel centre through the chief pupil `(0,0)`, solve the chief Newton root `S_p`, and forward-trace it to `q_chief`.
2. For each pupil `k`, backproject the pixel centre through `u_k` (fallback `S_p`), solve the pupil root independently, and forward-trace it to `q_k`. The earlier implementation reused the chief root for `k=0`; that was a bug and is fixed. All four subrays are now solved with their own pupil point.
3. The pixel owns its chief root and its four subray samples. The ownership test is `q_chief` in the pixel; a footprint that merely overlaps the root’s cell does not confer ownership.
4. A pixel whose `q_chief` is outside is recorded as `chief_q_outside_pixel` (a physical/selection reason), not as `no_applied_subrays`.

`q_in_pixel`, `corner_q`, `pixel_q_bounds` and `associate_sample_to_pixel` implement and test the geometric ownership rule. T6 uses a known root: it is applied to the pixel containing its `q`, and the footprint-overlap neighbour does not receive it.

Dev forward result: 138 dev pixels, **1 evaluated** (the pixel that owns the chief q), `m=4`; 127 `chief_q_outside_pixel`, 4 `chief_root_not_converged`, 6 `footprint_no_water_intersection`; zero `no_applied_subrays`. The evaluated pixel has `b_pred = 2.6869101701784595e-4 m`, `b_track = 2.6851599896860373e-4 m`, `e = 0.013027458169960975`.

The one-pixel dev result is a property of the smooth development patch (one chief-q owner in the selected block), not a production-coverage claim. See §12.

---

## 5. Test evidence (P5)

Command (from `dev-probe`):

```
python -m unittest -v test_unit_solver
```

Result: **Ran 59 tests in 103.944s — OK**. Log: `offline/out/cf0333-gate1-rev/unit_tests_r2.log`, SHA256 `5C9654D859135CC98A426B5D715F7946E050B7D2209AEA9F6BF31E99A7C54D8B`.

New tests T1–T8 (all pass):

| Test | Locks |
|---|---|
| T1 `T1SealedFacetRootTest` | sealed 0.714 mm bilinear facet gives 0 roots on the four analytic-root cells; fixed analytic path finds 4 roots to <1e-9 m |
| T2 `T2FacetJacobianTest` | Hermite `J_s` rel error <1e-2; legacy bilinear ~99.6% error and wrong determinant sign |
| T3 `T3RootInsideCellTest` | fixed facet root is in the source cell; legacy unbounded root is >1 cell outside |
| T4 `T4ProductionSpacingEndToEndTest` | 1,793-node dev patch, production camera, N_u=4: >0 pixels evaluated, evaluated pixels own `q_chief`, m>=2, no valid-footprint pixel dropped as `no_applied_subrays` |
| T5 `T5ApertureSearchTest` | union contains every found pupil backprojection cell; strict superset of chief-only; at least one pixel has all four seeds |
| T6 `T6AssociationTest` | known `q` owns its containing pixel; footprint overlap alone does not |
| T7 `T7GraceGuardTest` | escape `1/8/32/1e9` does not enlarge the accepted physical root set; >1-cell roots are `rejected_extrapolated_root` |
| T8 `T8ToleranceUnchangedTest` | AST + SPEC check of `0.5 px`, `5%`, `E<=1`, `E=e_a+e_b2+e_d′` |

T7 measured: accepted roots = 4 for escape 1/8/32/1e9; max overshoot = `0.7996102792620505` cell; escape 32 rejects 580, escape 1e9 rejects 1600, all as `rejected_extrapolated_root`.

The 51 pre-existing tests still pass. No test reads a production file.

---

## 6. Dev validation (R2)

Command:

```
python offline/out/cf0333-gate1-rev/gate2_harness_r2.py --dev-validate
```

Result: **DEV VALIDATION: PASS** (36/36 checks). Artifacts: `dev_validation_r2.json` (SHA256 `46C772462A6E8349E5F577A6A27C6F2DD503D7755036F4DA3CF911EEA1BB01EA`), `dev_validation_r2.log` (SHA256 `F1D26BCF84D92B460C12B2193E77A182B175BB86BF5E0C91491A3C5E09C96137`), summary `dev_validation_summary.txt` (SHA256 `1038524A6C099ACF3FC834F587DA3D17EB0104F627EBEDF9AC2955F62F0AB229`).

- Surface: 1,793×1,793 nodes, 0.714 mm, `analytic=True`, development seed `20261207`; production camera; N_u=4.
- Forward: 138 dev pixels; 1 evaluated, 127 `chief_q_outside_pixel`, 4 `chief_root_not_converged`, 6 `footprint_no_water_intersection`; no `no_applied_subrays`.
- Aggregates (dev only; **not** production values):
  - `e_a = 0.013027458169960975`;
  - `e_b2 = 1.04039429155156e-09` (`r3 = 5.201971457757801e-11`);
  - `e_d′ = 0.029823717372022666` (1 compared pixel);
  - `E = 0.04285117658237793`.
- Dense comparison: 1/138 pixels evaluated; `e_d′` is based on the 1 shared pixel (`pixels_compared=1`), so it is evidence that the dense path is executable, not a representative dense statistic.
- Aperture/facet evidence in §4.1 and §4.2; 36/36 checks pass.

Development `e_a` is not the production `e_a` (SPEC §8 L13). These numbers are not fed into a tolerance, a threshold, or a Gate 2 pass.

---

## 7. Audit evidence

### 7.1 Real bundle

```
python audit_bundle.py
```

- C1 PASS: 4/4 files match; SPEC §2.1 + header agree for solver/test; audit script SHA sealed; SPEC pin normalized at the seal line.
- C2 PASS: 0 current-instruction hits; 3 history-marked sentences excluded.
- C3 PASS: invalid list #1–#59 intact; D1–D7 7/7; provenance 11/11; section refs 3/3; code/test anchors 21/21; deprecated forms 10/10; wiring 2/2.
- C4 PASS: 59/59 tests, OK, exit 0.
- **AUDIT: PASS / exit 0**. Log: `offline/out/cf0333-gate1-rev/audit_real_r2.log`, SHA256 `E1EA12665A86F36CD70C6FF672C7E7C1DD8FCB36DF3E4D6B63001DCA27C34FC6`.

### 7.2 Broken copy (negative control)

```
python audit_bundle.py --root offline/out/cf0325-audit-bundle/selftest-broken
```

- **AUDIT: FAIL / exit 1**.
- C1 FAIL: SPEC/solver/test SHA and line-count mismatch; §2.1/header mismatch.
- C3 FAIL: D2 anchor/expression and wiring.
- C4 FAIL: ran 31 tests, expected 59; 6 failures.
- Log: `offline/out/cf0333-gate1-rev/audit_broken_r2.log`, SHA256 `8DFF2CA91443C8BBD1E788744594E673F3390DCB0AF6F36159B8A09251191C17`.

C2/C3 PASS is regression evidence, not proof that no old-round or production wiring exists. C4 59/59 is not by itself a Gate 1 pass.

---

## 8. Holdout separation and D/D2 overlap

### 8.1 Holdout separation

- Development seed `20261207`; production master seed `CF0329A1B2C3D4E5`. They differ.
- No production water-surface realisation was generated (`realisation_generated_at_gate1: false` in both patches and seeds).
- `dev-probe/test_unit_solver.py` contains no reference to `production/`, `PRESET-main`, `evaluation-pixels`, or `production-seeds`. No production pixel or water value is a test input.
- The production configs were created **after** the cf-0329 tests were finalized and passed. They could not influence those tests. cf-0333 did not read them for any dev check.
- Process note (disclosed): cf-0329 ran a stdlib-only JSON parse for metadata validation (syntax, field presence, pixel count 3,123). It did not import the solver, trace a ray, compute `b`, or feed a production value into a test. cf-0333 did not repeat it.

### 8.2 D/D2 vs production PRESET (verbatim from the cf-0329 manifest)

Method: static field comparison of the D/D2 fixture in `dev-probe/test_unit_solver.py` (`flat_camera(f=0.05, N=2.8, s_f=0.12, h_a=0.18)`, flat surface, ideal 2-D points, no sensor pixels) against the authored `production/PRESET-main.json` fields. No solver run and no production pixel evaluation. Details: `offline/out/cf0329-gate1/dd-overlap.txt`.

| Field | D/D2 | Production main | Shared? |
|---|---|---|---|
| Surface | flat (κ=0) | crest paraboloid κ=−5 /m + patch | No |
| `h_a` | 0.18 m | 1.0 m | No |
| `f` | 0.05 m | 0.03478906 m | No |
| `N` | 2.8 | 1.4 | No |
| `s_f` | 0.12 m | 1.6 m | No |
| Pupil quadrature | 4-point cross | 4-point cross | Shared **rule**, not an evaluation condition |
| Valid pupil set | {0,1,2} or {0,1}/{0,2} | all 4 points | No |
| Evaluation pixels | none (ideal points) | 3,123 sensor pixels | No |
| Seed | fixed fixtures / dev 20261207 | master CF0329A1B2C3D4E5 | No |

**Result: no overlap.** D/D2 are flat-surface, different-camera, ideal-point algebra checks. The production PRESET uses a curved surface, a different camera, and a sensor-pixel set. D/D2 define no sensor pixels, so the pixel-set intersection is empty by construction.

---

## 9. SPEC §6 provenance table (attached verbatim, 15 rows)

| Contract element | Depends on (provenance) | Dependence on probe numbers |
|---|---|---|
| Tolerance `max(0.5 px, 0.05·b_pred)` | v4-4.1 existing resolution/accuracy requirement (0.5 px floor and 5% relative); unchanged since before R12 | **None** (pre-fixed) |
| `E = e_a + e_b2 + e_d′ ≤ 1.0` | Direct continuation of the existing normalized error sum; D/D2/(b1) separated into Gate 1; strictest of 3 candidates | **None** (no measured values in the formula) |
| Gate 1 / Gate 2 split | Separation of deterministic unit tests from the one-shot production measurement | **None** (method choice) |
| `cosθ` condition `(s_f=1.6, N=1.4, θ_i)` | Closed-form `Δs` and split width `|D^(t)−D^(s)|` (204.23 mm ≥ 53.94 mm, 3.79×) | **None** (selection before tracing; preliminary scan is post-hoc support only) |
| Mixed second-moment `b` | Moment consistency for an ideal thin lens with a uniform elliptical disc; D/D2 algebra | **None** (analytic) |
| `N_u = 4` production | Moment-consistent 4-point cross; convergence checked separately at 16/64 | **None** (quadrature design) |
| ε_b candidate (ii) + half-open ownership | Closes the R15 (c) double-count hole by global de-duplication | **Yes** (implementation correctness only; no pass/fail value changes) |
| Flux weight `√(1+|∇h|²)|det ∂g/∂u|/J_s` | Area-factor definition and dense-grid forward-trace comparison | **Yes** (implementation correctness only) |
| Bounded-grace Newton | Recovery of the two-step outside root of a bilinear facet; comparison with literal R15 | **Yes** (implementation correctness only) |
| Analytic patch + Hermite facet (v1.4) | Registered in-cell surface is not bilinear; sampled grid is C1/curvature-consistent; cf-0332 zero-curvature diagnosis (`J_s~1` vs analytic `~200`, roots 3.3–15.7 cells out) | **Yes** (implementation correctness only; tolerances unchanged) |
| Pixel-dependent forward path + aperture seed (v1.4) | Cell-template 3.5–6.2-cell misses and `no_applied_subrays`; pixel chief root + 4 subrays and `q` ownership | **Yes** (implementation correctness only; `m>=2` and `tol` unchanged) |
| `MAX_ROOT_ESCAPE_CELLS=1.0` (v1.4) | Multi-step grace accepted non-physical roots 3.3–15.7 cells out; widening escape does not widen the physical root set | **Yes** (implementation safety only; physical-root definition unchanged) |
| `h = +κ(x²+y²)/2`, `n = normalize(n0−h_x e1−h_y e2)` | Analytic-geometry consistency (`h_xx=κ`, orthogonality to tangent vectors) | **Yes** ((b1) check only; tolerances unchanged) |
| Implementation constants (`ε_J`, `EPS_G`, `MAX_ITER`, …) | Numerical-stability design; behavior observed in probes | **Yes** (implementation side only) |

**Conclusion:** zero rows make the acceptance tolerance, the E formula, or the cosθ adoption depend on a measured probe value. Every probe-dependent row is an implementation-correctness check; no threshold was moved because of a measured value.

---

## 10. cf-0332 diagnosis summary

cf-0332 (`offline/out/cf0332-newton-diag/done.txt`, `repro_results.json`) found that the cf-0331 Gate 2 zero-root result was not a tolerance problem:

1. The production cell model was a **bilinear facet** of a 0.714 mm cell. Its in-cell second derivatives are zero, so the analytic `J_s ~ 200` collapsed to `J_s ~ 1`; the facet’s specular root is a different, extrapolated root 3.3–15.7 cells outside the source cell.
2. The Newton seed/search did not include the per-pupil aperture backprojection. The chief footprint plus a 2-cell halo missed the cells where the physical roots live.
3. The sample-to-pixel association used “the root’s cell is in this pixel’s chief footprint”, so a root in a neighbouring pixel’s footprint was dropped as `no_applied_subrays`. On the 22-pixel dev block this produced 0 applied subrays for all evaluated pixels; on the production set it produced 0/3123.

The cf-0331 output is preserved as history (`production/results/`, SHA256 in §3.2). It is not re-used as a pass.

---

## 11. Gate 2 re-run conditions (binding)

1. Read the four production configs exactly as sealed in §3.1. Any byte change requires a new Gate 1 seal.
2. Use `dev-probe/v4_4_1_solver.py` SHA `CE030B3C…` and `offline/out/cf0333-gate1-rev/gate2_harness_r2.py` SHA `AF6B73E5…`. Do not use the old cf-0331 harness.
3. Registered patches: `generate_patch_surface(..., analytic=True)`. Pixels: `evaluate_surface_forward` (chief root + 4 independent pupil subrays). The cell-template `prepare_surface(..., halo=2)` path is diagnostic only and must not decide Gate 2.
4. Before writing, archive the cf-0331 results (never delete):
   `archive_existing_results()` → `offline/out/cf0333-gate1-rev/production_results_cf0331/`; then verify `production/results/` is empty.
5. **Valid production pixel = chief root exists and `q_chief` is inside the pixel.** Every such pixel must be evaluated. Report `pixels_evaluated`, `chief_q_outside_pixel`, `chief_root_not_converged`, `m_lt_2`, and `footprint_no_water_intersection`. A footprint-overlap pixel whose `q_chief` is outside is recorded as `chief_q_outside_pixel`, not as `no_applied_subrays`. `pixels_evaluated = 0` is FAIL.
6. `e_a` is computed over the evaluated valid pixels; `e_b2` and `e_d′` use the frozen definitions. If any of `e_a`, `e_b2`, `e_d′` is unevaluated, the result is FAIL, not a pass.
7. Tolerances `0.5 px` / `5%` / `E <= 1.0`, the allocation `E = e_a + e_b2 + e_d′`, and N_u=4 production are frozen. N_u=16/64 remains test/dense-reference only.
8. Print the manifest SHAs and UTC/JST start/end timestamps in the Gate 2 report header.
9. Do not use a production value to tune a test or a tolerance. The 3,123-pixel set is fixed; do not add/remove pixels.

---

## 12. Residual risks and limitations (not hidden)

- **Dev coverage is sparse.** Under the q-ownership definition, only 1 of the 138 selected dev pixels is illuminated; 127 are `chief_q_outside_pixel`. This is consistent with the smooth dev patch having one chief-q owner in that block, but it is **not** evidence that the production 3,123-pixel set will be broadly covered. Gate 2 must report the production coverage counts; if production also collapses to a few pixels, Gate 2 must diagnose the model/selection, not call it a pass on a handful of pixels.
- T5 guarantees at least one valid pixel with all four pupil seeds; at the patch rim, 24/552 pupil backprojections were absent and fall back to the chief halo. Those misses are recorded, not silently filled.
- The q-ownership rule is a selection rule. It proves which pixel owns a given forward sample; it does not prove that every physical light path into a pixel is enumerated. The production run is the test of coverage.
- `production/results/` still contains the cf-0331 FAIL outputs. Gate 1 did not delete them; a Gate 2 re-run must archive them first (§11.4).
- C2/C3 PASS is regression evidence, not proof that no old-round or production wiring exists. C4 59/59 is not a Gate 1 pass by itself.
- The self-seal is not a cryptographic signature: a simultaneous rewrite of `audit_bundle.py` and its SPEC seal line is detectable only by external review. The old script SHA `F883A5EB2CC7C66DB8763E4C9560ADCA19E8E3AC9D9DB73C7B972E1DB007165E` is preserved as an external reference.

---

## 13. Verdict

**Gate 1 revision: PASS.**

Reasons:

1. **P0 fixed:** registered patches use the exact analytic in-cell model; sampled grids use a C1 Hermite facet. At κ=−5, `|J_s−J_analytic|/J_analytic = 2.12e-4 < 1e-2`; the legacy bilinear control is 99.6% wrong and gives 0 roots on the analytic-root cells. Roots are inside the source cell; >1-cell extrapolated roots are rejected.
2. **P1 fixed:** aperture union + per-pupil backprojection seeds cover 2,115 candidate cells vs 116 chief-only on the dev block; T5 passes.
3. **P2 fixed:** the forward path solves all four pupil subrays independently and assigns ownership by `q_chief`; T4/T6 pass. The earlier “chief root reused for k=0” bug was found and removed; the dev evaluated pixel now has `b_pred ≈ b_track` (`e=0.0130`).
4. **P4 done:** `SPEC-CLEAN.md` v1.4 updates §1.3/§1.4/§2.1/§2.2/§2.3/§2.4/§3.5/§5.1/§5.2/§6/§7.3/§8/§9/§10, with 15 provenance rows and the R2 Gate 2 conditions.
5. **P5 done:** T1–T8 added; **59/59 tests pass** (`103.944 s`).
6. **Audit:** `AUDIT: PASS` (exit 0) on the real bundle; `AUDIT: FAIL` (exit 1, C1/C3/C4) on the broken copy.
7. **Contracts untouched:** production configs unchanged; frozen tolerances and E allocation unchanged; no production test/surface run.

Handover: Gate 2 may start only under §11, and must treat the sparse dev coverage in §12 as a coverage risk to measure, not as a pass.
