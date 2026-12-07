# GATE1-SEAL-MANIFEST.md — cf-0329 Gate 1 contract/implementation lock

- Repository: `D:\yohey2026\dsh\muse\caustics-filter`
- Job: `cf0329-gate1`
- Timestamp: 2026-12-07 13:45:45 +09:00 (JST) / 2026-12-07 04:45:45Z (UTC)
- Authority: `BRIEF-CF0329-GATE1.md`, `SPEC-CLEAN.md` v1.3, `PLAN-V4-4-1-PROBE-FIRST.md` Step 5, `DESIGN-V4-4-1-R15-DRAFT-WORK.md`
- Verdict: **Gate 1 PASS (contract/implementation lock), with handover conditions recorded in §10.**
- Production test (3), (b2), and (d') were **not executed**. No production water-surface realisation was generated. `production/results/` is empty.

This manifest is the external seal for Gate 2. It records hashes of the contract, solver, tests, audit script, and production evaluation configuration. It is written **after** the tests and audit update, and **before** any Gate 2 execution.

---

## 1. Frozen contract and implementation

All hashes are SHA256, uppercase hex, over raw bytes on disk (no newline conversion). Line counts use `splitlines()`.

| Artifact | Lines | SHA256 | Role |
|---|---:|---|---|
| `SPEC-CLEAN.md` (raw) | 428 | `23C0B7893BFD8C76232D84F5E0F53F75B2C990B4DB970702B5D58A7938A576F2` | Gate 1 contract |
| `SPEC-CLEAN.md` (normalized) | — | `AA4F19BE9641E8CF962E185100BC353B85A3E398C1363936A14AFC1020ECD8CC` | Seal token replaced by 64 zeros; this is `EXPECTED_SHA256["SPEC-CLEAN.md"]` |
| `ARCHIVE-50-ITEMS.md` | 186 | `49719A33838892BE0081C6F2E599C28BABB8E3E7E8E5DC0F1B9C7456C084C803` | 50-item archive |
| `dev-probe/v4_4_1_solver.py` | 2,468 | `7E6C40D10644E46EAAB9E278645BC246BBEFFD1571322BA7277FE9286FC4E8CD` | Normative solver (unchanged by this job) |
| `dev-probe/test_unit_solver.py` | 1,582 | `9C7F22CAA4D68E79B2B696D986392EFF3653678BBD9C45E1FB0DC7355A633494` | Unit tests, 51 tests |
| `audit_bundle.py` (new) | 1,024 | `A555BE6E224F309A7079D863D0CD1E158884D88BBC4331C2CD33F616A1F84A78` | Audit script, sealed in SPEC §7.3 |
| `audit_bundle.py` (old, pre-cf-0329) | 1,024 | `F883A5EB2CC7C66DB8763E4C9560ADCA19E8E3AC9D9DB73C7B972E1DB007165E` | Superseded; recorded here **outside SPEC** |

The normalized SPEC hash is computed by replacing exactly the 64 hex characters on the `audit-script-sha256:` seal line with 64 `0` characters, then hashing the raw bytes. The normalized value is invariant to the seal value, so it has a fixed point. The new script SHA is written both in SPEC §7.3 and in this external manifest; a simultaneous rewrite of script and seal line is detectable only by external review, which is why the old script SHA is preserved here.

### 1.1 Seal update sequence actually executed

1. Added 20 tests; ran 51/51 OK (20.226 s).
2. Computed new test SHA `9C7F22CA…` and line count 1,582.
3. Updated `audit_bundle.py`: `EXPECTED_SHA256["dev-probe/test_unit_solver.py"] = 9C7F22CA…`, `EXPECTED_LINE_COUNTS[...] = 1582`, `EXPECTED_TEST_COUNT = 51`; updated the C4 docstring.
4. Computed normalized SPEC SHA (seal token zeroed) and set `EXPECTED_SHA256["SPEC-CLEAN.md"]` to `AA4F19BE…`.
5. Computed new script SHA `A555BE6E…`; wrote it into the SPEC §7.3 seal line.
6. Recomputed normalized SPEC SHA: still `AA4F19BE…`; script SHA: still `A555BE6E…`; seal line equals script SHA.
7. Ran the real audit: `AUDIT: PASS`, exit 0.
8. Ran the broken-copy self-test: `AUDIT: FAIL`, exit 1, with C1/C3/C4 failures.

### 1.2 Unit-test evidence

- Command: `cd dev-probe; python -m unittest -v test_unit_solver`
- Result: **Ran 51 tests in 20.226s — OK**
- Log: `offline/out/cf0329-gate1/unit-tests-added.log` (SHA256 `AA12C0A96AE2364CFF7216780E79AAA57D7C4E50FEB46ECA187FD3B82C8CD149`)
- 31 pre-existing tests remain passing; 20 new tests were added.

New test classes/methods:

| Class | Methods |
|---|---|
| `ToleranceSpecTest` | `test_tolerance_constants_match_spec_1_1` |
| `EffectiveSetRealOcclusionTest` | `test_seff_matches_nu16_real_occlusion`, `test_seff_matches_nu64_real_occlusion`, `test_independent_selection_would_mismatch` |
| `GraceRealSolverTest` | `test_one_step_outside_on_bilinear_facets`, `test_grace_escape_is_bounded_to_one_cell` |
| `DampingFalseTest` | `test_four_corners_converge_damping_false`, `test_jacobian_stable_damping_false` |
| `CosThetaSynthesisTest` | `test_3d_synthesis_and_tol_floor`, `test_30deg_arithmetic` |
| `SaddleD5Test` | `test_saddle_is_excluded_curvature_not_crest` |
| `DoubleCountD6Test` | `test_pupil_out_sample_and_group_use_max`, `test_no_root_and_pupil_out_groups_do_not_double_count` |
| `IndependentSelectionD7Test` | `test_unequal_weight_replication_is_not_equal_weight`, `test_sorted_index_weight_pairing_differs` |
| `N8InvariantTest` | `test_duplicates_nonnegative_on_random_grids`, `test_boundary_and_no_cell_invariants`, `test_seff_two_sided_on_random_samples`, `test_weight_sums_on_random_pupil_indices`, `test_pupil_index_bounds_and_offsets` |

Coverage notes:

- **T-seff**: real crest paraboloid plus Gaussian height-field bump, 6×6 bilinear grid, `n_u=16` and `n_u=64`; occlusion is decided by `make_heightfield_occluder`. `n_pred=n_track`; component detail `m` sum equals `n_pred`; invalid-count agreement. Negative test shows an independent cell-based selection would over-count occluded samples.
- **T-grace**: 8×8 bilinear paraboloid, `n_u=4`, `damping=False, grace=True`; multiple `converged_outside` roots with `iterations=2`; re-running the same start with `grace=False` truncates; escape is bounded by one cell width.
- **T-four / T-jac**: both run with `damping=False`; four pupil points converge to one root; `J_s=241.864305…`, `δJ=3.8318e-7 < 1e-3`.
- **T-cos-3d**: 0/30/40°, tangential, sagittal, and combined comparisons within `max(0.5 px, 5%)`; both the 0.5 px floor and the 5% branch are exercised.
- **T-cos-arith**: 30° split `0.028867513459481353 m`; relative `t/s` `+3.9455%` / `−4.4380%`; 40° split `0.053936284621330044 m`.
- **T-tol**: reads module-level literals with `ast` and compares to SPEC §1.1; changing any frozen constant makes the test FAIL.
- **D5**: trough `(5,5)` and saddles `(5,−5)`, `(−5,5)` all excluded with `curvature_not_crest`.
- **D6**: sample-level `pupil_out` and `pupil_out_groups` use `max`, not sum; same for `no_root`.
- **D7**: unequal weights paired to inserted samples; equal-weight selection and sorted-index pairing both produce different `sigma2` (negative controls).
- **N8**: 150 random grids for duplicate/no-cell invariants, explicit boundary/corner/out-of-grid case, 120 random S_eff mixes, weight sums for `n_u=4/16/64`, pupil-index range checks.

---

## 2. Production evaluation configuration (created only; never executed)

Directory: `production/`

| File | Lines | SHA256 | Contents |
|---|---:|---|---|
| `production/PRESET-main.json` | 85 | `053B254CDE0161FE2A101849BE6F0E308DFDD48E7D0EAF07A5126F7CB9D749EF` | main-v2 PRESET: `h_a=1.0 m`, `f=34.78906 mm`, `s_f=1.6 m`, `N=1.4`, `κ=−5 /m`, acceptance `max(0.5 px, 5%)`, `E≤1.0`, b2 stages `(2.8,4)→(4.0,16)→(5.6,64)`, dense `2× / N_u=16` |
| `production/production-patches.json` | 177 | `11BE196CB75CABD8C12A1B2B1CF8CBF9529091005055327110D06EB2D978C1A6` | 3 independent surface-realisation definitions (ensemble members) P0/P1/P2, 1.28 m square, 1793×1793 nodes (0.714 mm), splitmix64 phase seeds, cosine perturbation; camera water footprint 1.035 m × 0.759 m is covered with 0.123 m / 0.260 m margin; **no realisation generated** |
| `production/evaluation-pixels.json` | 12,520 | `68AD10EB7182F707B00216FF47B8FD953F0E612850804A5CE1018C99338A2626` | 3,123 sensor pixels in the 2048×1503 centre crop; deterministic 32-px lattice + boundary + anchors; no RNG |
| `production/production-seeds.json` | 21 | `2CD1E4DAD4C24173D2B579B2D2B2C462D1E9E72A6323C81D0B3CD8BC3B325967` | master `CF0329A1B2C3D4E5`, patch seeds, phase rule, Sobol/Owen rule, dev seed `20261207` excluded |

Creation method: `offline/out/cf0329-gate1/tools/make_production_config.py`, a stdlib-only deterministic JSON writer. It does not import the solver, does not generate a water surface, and does not evaluate test (3)/(b2)/(d').

**Evaluation-set semantics:** the 3,123 pixels in `production/evaluation-pixels.json` are the complete pre-registered production evaluation set for test (3); Gate 2 takes `e_a` over all of them and must not add or remove pixels. The set is a deterministic 32-px lattice plus boundary rows/columns and five anchors, not a random sample and not a post-hoc selection. It is a fixed candidate set: Gate 2 records which pixels have applied sub-rays and `W_app >= 1/2`; the rest are out of scope, as SPEC §5.2 G-a allows.

**Scope limitation:** only the main-v2 PRESET is defined by the brief / SPEC §5.2 for test (3). The sub and contrast PRESETs mentioned in the R15 design draft are **not** part of this Gate 1 production set and were not created. If Gate 2 needs them, they must be pre-registered in a separate Gate 1 seal update before execution; they must not be invented at Gate 2 time.

### 2.1 Production results directory

`production/results/` exists and contains **zero files** (recursive, including hidden files). Evidence: `offline/out/cf0329-gate1/production-results-empty.txt`. No production result, b-value, E value, or acceptance decision exists in the repository.

### 2.2 Public frame and exact pitch

- Contract pixel pitch: `17.58e-6 m/px`; tolerance floor `0.5 px = 8.79e-6 m`.
- Exact sensor pitch: `36 mm / 2048 = 17.578125e-6 m/px` (0.01% convention difference, recorded in PRESET).
- Public frame: 2048×2048 master, 2048×1503 centre crop at offset `[0, 272]`.

---

## 3. Audit evidence

### 3.1 Real bundle

Command: `python audit_bundle.py` from the repository root.

```
audit_bundle.py: root=D:\yohey2026\dsh\muse\caustics-filter
[PASS] C1 SHA256/line-count manifest: 4/4 files match; section 2.1 + header agree for solver/test; audit script SHA256 sealed; SPEC pin normalized at the seal line
[PASS] C2 old-round strings: 0 current-instruction hit(s); 3 history-marked sentence(s) excluded
[PASS] C3 50-item anchors: invalid list #1-#59 intact (59); D1-D7 7/7 with closure evidence; provenance 11/11; section refs 3/3; code/test anchors 21/21; deprecated forms 10/10; wiring 2/2
[PASS] C4 unit tests: 51/51 passed (unittest OK, exit 0)
AUDIT: PASS
```

- Exit code: **0**
- Log: `offline/out/cf0329-gate1/audit-real.log` (SHA256 `419D594F7442159D8906CBAED0392E3290F4E6D5D74A07A4C2BA96424F87A5E0`)

### 3.2 Broken-copy self-test

Command: `python audit_bundle.py --root offline/out/cf0325-audit-bundle/selftest-broken`

- Result: **AUDIT: FAIL**
- Exit code: **1**
- Failed checks: C1 (SPEC/solver/test SHA and line counts; section 2.1/header mismatch), C3 (D2 anchors and wiring), C4 (ran 31, expected 51; 6 failures).
- Log: `offline/out/cf0329-gate1/audit-selftest-broken.log` (SHA256 `7D638C6B9EE943BDB6DABD6F0AAF5FE0079CDA592B8634BA88680C41AA17B85E`)

The broken copy is a deliberately mutated bundle under `offline/out/cf0325-audit-bundle/selftest-broken/`; it was not modified by this job.

---

## 4. Holdout separation and D/D2 overlap

### 4.1 Holdout separation

- Development seed `20261207`; production master seed `CF0329A1B2C3D4E5`. They differ.
- No production water-surface realisation was generated (`realisation_generated_at_gate1: false` in both patches and seeds).
- `dev-probe/test_unit_solver.py` contains no reference to `production/`, `PRESET-main`, `evaluation-pixels`, or `production-seeds` (grep verified). No production pixel or water value is a test input.
- The production configs were created **after** the 51 tests were finalized and passed. They could not influence the tests.
- Process note: after creating the JSON files, a stdlib-only JSON parse was run for metadata validation (syntax, field presence, and pixel count 3,123). It did not import the solver, trace a ray, compute `b`, run test (3)/(b2)/(d'), or feed any production value into a test. The tests were already frozen and passing before the production configs existed, so they could not have been tuned by these values. This is metadata validation, not an evaluation load. It is disclosed here so the reviewer can judge it; it did not alter any frozen test/solver byte.

### 4.2 D/D2 vs production PRESET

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

## 5. Provenance table (SPEC §6, attached)

| Contract element | Depends on (provenance) | Dependence on probe numbers |
|---|---|---|
| Tolerance `max(0.5 px, 0.05·b_pred)` | Existing v4-4.1 resolution/accuracy requirement; unchanged since before R12 | **None** (pre-fixed) |
| `E = e_a + e_b2 + e_d′ ≤ 1.0` | Direct continuation of the existing normalized error sum; D/D2/(b1) moved to Gate 1; strictest of 3 candidates | **None** (no measured values in the formula) |
| Gate 1 / Gate 2 split | Separation of deterministic unit tests from one-shot production measurement | **None** (method choice) |
| cosθ condition `(s_f=1.6, N=1.4, θ_i)` | Closed-form `Δs` and split width `|D^(t)−D^(s)|` (204.23 mm ≥ 53.94 mm, 3.79×) | **None** (selection made without tracing; preliminary scan is post-hoc support only) |
| Mixed second-moment `b` | Moment consistency for an ideal thin lens with a uniform elliptical disc; D/D2 algebra | **None** (analytic) |
| `N_u = 4` production | Moment-consistent 4-point cross; convergence checked separately at 16/64 | **None** (quadrature design) |
| ε_b candidate (ii) + half-open ownership | Close R15 (c) double-count with global dedupe | **Yes** (implementation correctness only; pass/fail values unchanged) |
| Flux weight `√(1+|∇h|²)|det ∂g/∂u|/J_s` | Area magnification definition; comparison with dense forward trace | **Yes** (implementation correctness only) |
| Bounded-grace Newton | Recovery of 2-step outside roots on bilinear facets; comparison with literal | **Yes** (implementation correctness only) |
| `h = +κ(x²+y²)/2`, `n = normalize(n0−h_x e1−h_y e2)` | Analytic geometry (`h_xx=κ`, orthogonality) | **Yes** ((b1) check only; tolerance unchanged) |
| Implementation constants (`ε_J`, `EPS_G`, `MAX_ITER`, etc.) | Numerical-stability design; probe behavior | **Yes** (implementation side only) |

**Conclusion:** no row lets a probe measurement change the acceptance tolerance, the E formula, or the cosθ adoption decision. Rows marked "Yes" are implementation-correctness checks only. The full table is in `SPEC-CLEAN.md` §6 (raw SHA above).

---

## 6. cf-0326 14 non-blockers — status

Status is taken from the prior done files and re-checked only where this job touched the audit (PASS/FAIL behavior). "Handover" means it remains an improvement for the next audit-script revision, not a Gate 1 blocker.

| # | Item (short) | Status |
|---:|---|---|
| 1 | C1 summary can claim "agree" on FAIL | Fixed in cf-0327; residual row-set wording is N5, handover |
| 2 | C1 depends on SPEC header formatting | Handover |
| 3 | C1 does not line-count SPEC/ARCHIVE | Handover |
| 4 | C2 history marker substring collisions | Fixed in cf-0327 |
| 5 | C3 invalid list only checks numbering | Handover |
| 6 | C3 D-item closure vocabulary is not evidence | Handover |
| 7 | C3 anchors are substring, not AST/body | Fixed in cf-0327 (C3 now AST/body + wiring) |
| 8 | C3 production wiring data flow | Fixed in cf-0327 |
| 9 | C4 coverage: property/invariant tests | Addressed by `N8InvariantTest` and the S_eff negative test |
| 10 | C4 expected-count update procedure | Documented in SPEC §7.3 item 6; count updated to 51 |
| 11 | Self-test over-determined by C1/C3, not C4-only | Handover |
| 12 | Seal audit script SHA in SPEC §7.3 | Fixed in cf-0327; updated in cf-0329 |
| 13 | Record Python/numpy version, time, cwd in audit log | Handover |
| 14 | C1/C3 summary claim scope | Fixed in cf-0327; residual N5/N9 |

---

## 7. cf-0328 N1–N10 — Gate 1 handover

These are **not silently fixed** here. They are recorded as required follow-up tests for the next revision of `audit_bundle.py`. The current audit PASS must not be read as proof that these gaps are closed.

| ID | Gap | Next-revision negative test / action |
|---|---|---|
| N1 | C2 vocabulary misses polite/obligation forms (`必要です`, `やるべき`, `実施いたします`, `行うこと`, `従ってください`) | Add each form to `CURRENT_OBLIGATION` and pin a negative test per form |
| N2 | A past marker in the same sentence can erase a current obligation | Scope `has_past` to the obligation clause; add `今回も実施する（前回は失敗した）` negative case |
| N3 | Past-tense §10 change-history lines without a marker can false-FAIL | Add a rule for "past tense + version number" history lines, with a negative test |
| N4 | C3 cannot check D2 expression reachability, aliased `assign_raw_eps_b`, `AnnAssign`/subscript/alias wiring | Add AST data-flow checks; do not treat C3 PASS as proof of production wiring |
| N5 | C1 summary says `agree` when §2.1 has an extra row | Include `set(doc_table) == set(EXPECTED_LINE_COUNTS)` in `doc_agree`; negative test |
| N6 | Self-seal is skipped for `--root` copies | State the skip in the summary, or compare the copy's script SHA externally; Gate 1 runs at the default root |
| N7 | Normalized SHA depends on BOM/CRLF | Keep LF; add a transfer/line-ending test to the seal procedure |
| N8 | C4 can create `__pycache__`; 31/31 was not Gate 1 pass | Run with `-B`/`PYTHONDONTWRITEBYTECODE=1`; keep the S_eff/dedup invariant tests added here |
| N9 | Self-seal FAIL wording is a composite string, not an exact phrase | Pin the actual composite summary text in a test |
| N10 | Seal-line normalization uses only the first match | Keep exactly one `audit-script-sha256:` line; add a duplicate-line negative test |

Additional handover from cf-0326: items **#2, #3, #5, #6, #11, #13** remain open as listed in §6. C2/C3 PASS is a regression check, not a proof of no old-round/production wiring. C4 51/51 is not by itself a Gate 1 pass.

---

## 8. Absolute-rule compliance

| Rule | Compliance |
|---|---|
| Never run production test (3)/(b2)/(d') | Not run. `production/results/` empty. |
| Never change tolerances `0.5 px`, `0.05`, `E≤1.0` | Unchanged. `ToleranceSpecTest` AST-pins them. |
| Never change E allocation `e_a+e_b2+e_d′≤1.0` | Unchanged; no measured values in the formula. |
| No production water realisation or pixel list as test/verification input | No test references production files; no realisation generated. |
| No cold read / no nested dsh | Not performed. |
| No interim-report turn ending | This is the completion turn; artifacts are written. |
| Do not change `grid_component_kappa` denominator | Solver SHA is byte-identical to the pre-job value `7E6C40D1…`; denominator untouched. |
| Production configs created only, never executed | Created; only a metadata JSON parse for syntax/count; no solver/evaluation computation. |
| Gate 2 inputs supplied by Gate 1 manifest | PRESET, patches, pixels, seeds are all listed with SHA256. |

---

## 9. Reproduction commands

```powershell
# Unit tests (51)
cd dev-probe
python -m unittest -v test_unit_solver

# Real audit (PASS, exit 0)
cd ..
python audit_bundle.py

# Broken-copy self-test (FAIL, exit 1)
python audit_bundle.py --root offline/out/cf0325-audit-bundle/selftest-broken

# Hashes
Get-FileHash -Algorithm SHA256 SPEC-CLEAN.md, audit_bundle.py, dev-probe\v4_4_1_solver.py, dev-probe\test_unit_solver.py
Get-FileHash -Algorithm SHA256 production\PRESET-main.json, production\production-patches.json, production\evaluation-pixels.json, production\production-seeds.json

# Results directory must stay empty
Get-ChildItem -Force -File -Recurse production\results
```

---

## 10. Gate 1 verdict and Gate 2 conditions

**Gate 1: PASS.** The contract and implementation are locked:

- 51/51 unit tests pass, including all 20 readiness additions.
- Real audit `AUDIT: PASS` exit 0; broken-copy self-test `AUDIT: FAIL` exit 1.
- SPEC raw and normalized hashes, solver, test, audit script, and all production config hashes are fixed.
- Production results directory is empty; no production test was executed.
- D/D2 do not overlap the production PRESET evaluation set.

Gate 2 may start only under these conditions:

1. Read `production/PRESET-main.json`, `production/production-patches.json`, `production/evaluation-pixels.json`, and `production/production-seeds.json` exactly as sealed; any byte change requires a new Gate 1 seal.
2. Print the manifest SHAs and UTC/JST start/end timestamps in the Gate 2 report header.
3. Keep `production/results/` empty until the one-shot Gate 2 run; do not use production values to tune tests or tolerances.
4. Treat the audit C2/C3 PASS as regression evidence, not as proof that no old-round/production wiring exists; the N1–N10 items above remain open for the next audit-script revision.
5. Do not change `grid_component_kappa`'s denominator; curvature precision is a Gate 2 issue.
6. Use `N_u=4` for production; `N_u=16/64` remain test/dense-reference only.
7. The self-seal is not a signature: a simultaneous rewrite of `audit_bundle.py` and its SPEC seal line is detectable only by external review. This manifest's old-script SHA (`F883A5EB…`) is the external reference for that review.
