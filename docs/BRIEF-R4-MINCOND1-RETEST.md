# BRIEF — mincond-1 re-test (cf-0305)

- Job: `cf-0305-r4-retest`
- Model: `opencode-go/deepseek-v4.1-flash`
- EXPECT_MIN: 60
- Workdir: `D:\yohey2026\dsh\muse\caustics-filter\offline`
- Output dir: `offline/out/r4-retest/`
- Governing plan: R4-DESIGN-PLAN-V5-20261206.md (adopted revision)
- Brief written: 2026-12-06 (VM side). Transfer + firing wait for the PC
  tunnel to recover (tunnel down since 2026-12-06 09:57 JST).

## 0. What this job does

Ticket 2 (cf-0298) gave MARGINAL: the strict pre-registered spatial order at
Nphi=128 is FAIL (−0.0755), while the finest grid agrees with the independent
ray tracer to 0.163% (a) / 0.437% (c) and the angular order is 1.257. The
suggested cause is a confound: the angular error floor (~0.15%) is larger
than the spatial error at Nx>=64. A post-hoc single-region diagnostic at
Nphi=512 gives a spatial order of 0.846 over Nx=8/16/32, but it is outside
the pre-registered matrix and does not rescue the verdict.

This job settles, under pre-registration, whether the spatial order is >=0.8
when the angular floor is low enough. It is a re-test of the measurement
design, not a re-run of ticket 2's matrix. Follow the frozen preregistration
`delivery/r4-retest/PREREGISTRATION.md` exactly. Do not change the matrix,
thresholds or decision rules after this brief is read.

## 1. Inputs — verify SHAs before use, or STOP

All inputs live under `D:\yohey2026\dsh\muse\caustics-filter\offline\out\r4-ticket2\`
on the PC. Verify every file's SHA256 with
`Get-FileHash -Algorithm SHA256 <path>` before using it. **If any file is
unreadable or its SHA mismatches, STOP and report BLOCKED. Do not reconstruct
missing inputs. Do not guess a path.**

| file | SHA256 (uppercase) |
|---|---|
| REPORT-R4-TICKET2.md | 1EE30FFBB68544F96970E1FF8E135A50DD8B7CC56DB52B79D7889DC72D205C6A |
| numbers-r4-ticket2.json | E5A5EDDD8BFB3BA1AFBEDC5D21CC9C675B99A75F869F4707045507033BEA6F70 |
| PREREGISTRATION.md | 148D0899F9EE0905FDCD12A2B656DA78E0429C8562EC8D2FAD7C26885577E0D0 |
| preregistration.json | B481C822891F73F084AFBB60F60A03091BC2BA495BFAF88EF25F1422527A3FDF |
| reference-r4-ticket2.json | 71CEFE4509A943262609C499F53703DDD1E8CA5F350F5229CBCC98CCB98988CC |
| data/source.npz | B7C049E5293F6B1A619D6086E17FE1FBC1BE242300548A7C95F8A8A28FF530D1 |
| data/dom-results.json | 868C68B60F50F2A9CEE2E4BCE7A6813F83BC02350A7B0AC3A4847E5536F2AD87 |
| data/boundary-tests.json | E3E507430F816678A6061CC0A1BE0E4800F033935343DA422A1B312C8696411C |
| data/source-tests.json | 767981254CB3AE9E40497BE6E9D6EAE29338D3ECF05BFB4DF50A9974686AC1A9 |
| data/single-region.json | 95622D2639DC57EDC0349262EE38C44EBED16BB676E58E344D54E74AB3A99FCC |
| data/spatial-diagnostic.json | BD65E6B2D610C996DA15317A7B7D9FA76C7346D5A8713ECDBB299E5014E7A7F4 |
| data/spatial-nphi512.json | 3F41E381250B4B6F813E32183BC129643EDB8491170B1CAB8B4354F90E9DDB17 |
| data/spatial-nphi1024.json | 4922CC27900CB090A94AA65062F4E9D5B586896DB84E68A16AE0A9FD40E9BEA1 |
| data/reference-coarse.npz | 5DCD65C30534D9155FDB00F84244342CD01E43C907AE402060B9263BAA0ECDCE |
| work/run_reference.py | 1401EAE0358951BE4DCD6AE82470C1400F7B715916366B728D8C4A0473C18EE5 |
| work/run_dom.py | E20FB0A916F9E4D2C3EA95FFBA60BC9F7D72BB51BDF0206B7A4DEE04125C83DA |
| work/transport.py | 7FD54BE97957EA3C48E353E433763C4C5A4AAC7496E3888569B29BF6C9991ED7 |
| work/source_model.py | EB53980421720C4CA7929EB92613517AE17582F1CF784476D3CFBA7DF892C8E7 |
| work/boundary_tests.py | 69BD7D39D92A846499E8FDA711F8C6E00CAD52074BC606E515E0C98C546104C4 |
| work/assemble.py | BC0DC0C9C00B8FF08ACF61112113D0DF1B6D02284E940A438700D497758C9DD5 |
| work/make_report.py | F6B05F7E1DC2FE0810B47147A8B822DB755E7143FB73978FDAAACD9292B42F5B |
| work/source_tests.py | F6BDD2BC04DA8428396AA76E0BB8643454E306DDD6B4C35A852BAA26DA6BE5EE |
| work/diagnostic_spatial.py | 95DB568C10B209E01A692AC327D18DE8095AD1DBA8959C9687ADF924AC8E1213 |
| work/single_region.py | B0DF30E972D8709F95C67448F93AA8CF6A4FFF06078C5345BC52E69BF582E24D |
| work/check_spatial_nphi512.py | 56EAB7C0D879CCE29550093995B504CFA19A2B0C9E9DFDB62EBFF108D51034D6 |
| work/check_spatial_nphi1024.py | 2E2E28A9FAE6DA27EC33BB9D1E6FCE011BE4AB48D1D3453FCF5B256AE137D98 |
| work/converge_check.py | 2EF471DE65D713CDD15E27618C830202E848F62410C5901188586222C00FF54C |
| work/smoke.py | 3BA00707B1B1A44F9EB5894612104904F3F6D8E9E091EB95D5524C354D700035 |
| work/finalize.py | BC6C61C6B74CD323F8E5A019556AA704946E83FA5118A94B7AE3346A8C366110 |
| work/verify_manifest.py | B6A01571E64289803C3D92C94B062EC72E327A96E7E68C94AF61563425651542 |
| work/preregister.py | 4C76FE5DC6C166B99E3535829993543EFCE2DFB42B357ECE4E4237FFCAF7CC6E |

Also read, for the governing design (do not execute from it):

| file | PC path | SHA256 |
|---|---|---|
| R4-DESIGN-PLAN-V5-20261206.md | `D:\yohey2026\dsh\muse\caustics-filter\R4-DESIGN-PLAN-V5-20261206.md` | A9DB7543710C61239B7585FEE6B238A8C561C7E7B2B2A78834D47875E59DB306 |
| PREREGISTRATION.md (this re-test) | `D:\yohey2026\dsh\muse\caustics-filter\delivery\r4-retest\PREREGISTRATION.md` | 2B00702E38DA5CEEFF138CB00A3EC155C2ECEF8006AE59BF15F51A5909A64F61 |

The re-test preregistration was frozen at 2026-12-06T13:11:29+09:00, before
any production run of this job. Its full text is the authority for the
matrix, thresholds and stop conditions; this brief only executes it.

## 2. v5-materials check (first step — before any production run)

Search the PC offline stack for the v5 manuscript, its DOM implementation
and Appendix A (the materials ticket 2 found absent — REPORT §1, §4).
Record the search: the directories searched, the method, and the time.

- **If any of the three is found:** STOP after recording its path and SHA256
  and report back. Do NOT proceed. This preregistration names the
  independent reconstruction; a switch to true reproduction needs a new
  freeze by the room.
- **If none is found:** proceed as an independent reconstruction and state
  so explicitly in the report (same wording as ticket 2 §1/§10).

## 3. Stages (in order)

### Stage 0 — Floor check (gate; see preregistration §5)

1. Compute the single-region reference SE at the production settings
   (N=2^20, 12 seeds 2026120601–2026120612): first check whether
   `reference-r4-ticket2.json` already holds the per-seed single-region
   distributions; if not, re-run `work/run_reference.py` at N=2^20 with the
   same 12 seeds and form the single-region (mask-off) distribution per
   seed. The floor is the SE of the mean across seeds.
2. Criterion: floor ≤ 1/2 × L2 at Nx=32 of the primary sweep.
3. Fallbacks, in order, if the criterion fails: (1) raise the reference
   rays to N=2^22 with the same 12 seeds and recompute the floor; (2) drop
   the finest Nx and use Nx=4/8/16 for the primary sweep.
4. If both fallbacks fail, STOP (preregistration §7.1): report the measured
   floor, the fallback attempts and a redesign proposal. Record as
   完了（中止報告）. Do not run the confirmation stage.

### Stage 1 — Diagnostic stage

Re-run the ticket-2 single-region diagnostic at Nphi=512 (Nx=8/16/32/64,
mask off) with the frozen implementation, to confirm the diagnostic
reproduces (L2 = 0.074% / 0.039% / 0.023% / 0.019% in ticket 2). This stage
is a reproduction check of the diagnostic itself; its 0.846 order is
**supporting evidence only** and is not an acceptance value.

### Stage 2 — Confirmation stage

Run the frozen matrices from preregistration §4:

- Primary sweep: single-region (mask off), Nphi=512, Nx=Ny ∈ {8, 16, 32}.
  Primary criterion: spatial order (least-squares slope of log L2 vs log Nx
  over the three points) >= 0.80.
- Per-region sweep: Nphi=512, Nx=Ny ∈ {32, 64, 128}, regions a and c
  separately (L2 a/c, power ratios, c→a bound).
- Angular sweep: Nx=Ny=128, Nphi ∈ {16, 32, 64, 128} (angular order,
  regression check, must still pass >= 0.80 in a).
- Boundary tests: all six, same as ticket 2.

Thresholds are the ticket-2 thresholds, unchanged (preregistration §6).
**Do not relax any threshold to match the 0.846 diagnostic value.**
If the confirmation spatial order fails with the floor gate satisfied, the
verdict is FAIL (the confound hypothesis is rejected) — return to redesign,
do not re-run with another matrix to fish for a pass.

## 4. What to write

Write all outputs under `offline/out/r4-retest/`:

- `REPORT-R4-RETEST.md` — the report (same structure as ticket 2's report:
  question, frozen model, implementations, preregistration note, reference,
  grid results, boundary tests, blind-spot-1 bound, verdict, limitations,
  artifacts + hashes).
- `numbers-r4-retest.json` — the numbers (same keys as ticket 2's numbers
  where applicable: `preregistration_thresholds`, `reference`, `dom`,
  `boundary_tests`, `diagnostics`, `verdict`, `blind_spot_1`,
  `limitations`, `independence`, `blockers`, `hashes`).
- `data/` — the run data (dom results, boundary tests, diagnostic files,
  reference files) and `work/` — the scripts actually run (copies of the
  ticket-2 scripts, unchanged; if a script is modified, report it as a
  protocol violation and stop).
- `checkpoint.json`, `progress.log`, `done.txt` — with the full SHA256
  manifest of every output file (same form as ticket 2's `done.txt`).

The report must state, explicitly: (a) whether the v5 materials were found
(§2 result); (b) whether this is an independent reconstruction or a true
reproduction; (c) the floor measurement and gate outcome; (d) the 0.846
diagnostic as supporting evidence only; (e) the verdict with the same
decision rules as ticket 2 (PASS / FAIL / MARGINAL / INSUFFICIENT).

## 5. Acceptance (read before starting)

- Completion = run the registered test (floor check + diagnostic + primary +
  secondary sweeps + boundary tests) and report the results, deviations,
  uncertainty and verdict. An abort is recorded as 完了（中止報告）.
- Closure of column (a) (numerical verification) = the primary spatial
  order and all secondary criteria pass. Column (b) (v5-original
  conformance) stays unevaluated without the original; this job's success
  does not close mincond-1 as a whole.
- Failure or abort keeps mincond-1 unclosed and returns to redesign.

## 6. Transfer and firing (room's step, not the worker's)

The PC tunnel is down (since 2026-12-06 09:57 JST). The room transfers
this brief + `delivery/r4-retest/PREREGISTRATION.md` + the v5 plan to the
PC and verifies their SHAs before dispatching `cf-0305-r4-retest` via
pc-dsh-detached (idle gate: idle > 1800 s, commit <= 85%, DeepSeek route
alive). The worker does nothing until dispatched.

## 図書館から拾ったもの

- LIBRARY.md L2-3 (2026-11-26, cf-0268 SE 再現): (1) 閉鎖証拠の作法——
  再現対象の統計量・参照値・乱数条件・許容差を事前に固定し、独立実装か
  同一コード再実行かの区別と境界テスト（自己対・端タイル・小標本・相関
  が閾値を横切らない場合）を閉鎖条件に足す。(2) 許容差の訂正は事後でも
  よいが、訂正前の判定と訂正後の判定の両方を残し、原因を切り分ける。
  (3) 場レベルの非横切り入力はトーラス上では構成できないことがある——
  構成不能は証拠つきで記録し、単体試験に切り替える。
  使い方：本再試験の事前登録は (1) の型（統計量・参照値・乱数条件・
  許容差を事前に固定、独立実装と同一コード再実行の区別、境界テスト6件
  を必須条件に含む）。(2) については本再試験はより厳しい規則を採る：
  許容差の事後訂正はしない（0.846 を見て閾値を緩めない）。
- 票2の事前登録の型（delivery/r4-ticket2/PREREGISTRATION.md +
  preregistration.json、2026-12-06 08:18:41 凍結、生産実行の前に凍結、
  事後修正は REPORT §4 に記録）：本再試験の事前登録は同じ型で作った。
- 拾えなかったもの：v5 原本（原稿・DOM 実装・付録A）は図書館にも PC
  にも無く、再試験の (b) 欄は未評価のまま残す（「なし」ではなく不在の
  記録）。
