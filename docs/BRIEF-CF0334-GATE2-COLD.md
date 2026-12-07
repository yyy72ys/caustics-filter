# BRIEF-CF0334-GATE2-COLD：Gate 2 の冷たい読み（別ジョブ）

- 作成：2026-12-07（cf-0334）
- 根拠：cf-0331（Gate 2）は FAIL（Newton 収束失敗）。Gate 2 の実行が正しかったかを、冷たい読みで確認する。Gate 2 の記録は `offline/out/cf0331-gate2/done.txt`（7,003 B）と `production/results/gate2_results.json`（20,851 B）。cf-0331 のブリーフと台帳の注記では、着地後の冷たい読みを cf-0332 としていたが、cf-0331 が FAIL で着地したため、cf-0332 は Newton 収束失敗の診断に割り当てた。Gate 2 の冷たい読みは cf-0334 として登録する。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。**このジョブは別ジョブ（pc-dsh-detached）として発注する**。PROTOCOL v4.94 どおり、入れ子にしない。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。このジョブ自体が外側のセッションであり、ファイルを読み、スクリプトを実行するだけである。

## 目的

Gate 2 の実行が正しかったかを、冷たい読みで批判する。中心の問いは次の3つである。

1. 封印の確認が正しかったか（本番評価設定ファイル 4件とロックされたコードの SHA がマニフェストと一致し、production/results/ が実行前は空だったか）。
2. 一発の原則が守られたか（最初の呼び出しはレポート整形でクラッシュし、ファイルは書き込まれなかった。バグを修正し、開発データでの検証を再実行して通り、本番評価を一度だけ再実行した）。
3. FAIL 判定が正しいか（e_a／e_d′／E が未評価、0/3,123画素、0根）。

## 読むファイル（これだけ）

- `SPEC-CLEAN.md`（428行、SHA `23C0B789…`）
- `audit_bundle.py`（1,024行、SHA `A555BE6E…`）
- `dev-probe/v4_4_1_solver.py`（2,468行、SHA `7E6C40D1…`）
- `dev-probe/test_unit_solver.py`（1,582行、SHA `9C7F22CA…`、51 tests）
- `offline/out/cf0331-gate2/gate2_harness.py`（1,694行、SHA `732E485C…`）
- 本番評価設定ファイル 4件：`production/PRESET-main.json`（85行、SHA `053B254C…`）、`production/production-patches.json`（177行、SHA `11BE196C…`）、`production/evaluation-pixels.json`（12,520行、SHA `68AD10EB…`、3,123画素）、`production/production-seeds.json`（21行、SHA `2CD1E4DA…`）
- Gate 2 の結果：`production/results/gate2_results.json`（20,851 B、SHA `C1D043F2…`）、`production/results/gate2_per_pixel.csv`（682,395 B、SHA `3EBCD137…`）、`production/results/gate2_report.md`（4,309 B、SHA `4DDCBEBE…`）
- Gate 2 の証拠（検証のためだけに読む）：`offline/out/cf0331-gate2/done.txt`、`dev_validation.json`。
- `GATE1-SEAL-MANIFEST.md`（289行、SHA `3C7B5FDA…`）
- **読んではいけないもの**：本番の水面実現値（`production-patches.json` の定義は読んでよいが、実現値を生成してはいけない）。ネットワークも使わない。ファイルを変更しないこと。

## やること

1. 上記のファイルの SHA256 と行数を独立に再計算し、done.txt §1 と gate2_results.json のヘッダの値と一致することを確認する。
2. `python audit_bundle.py` を実バンドルで実行し、`AUDIT: PASS`（exit 0）になることを確認する。C4 が 51/51 であることを確認する。
3. `python -m unittest test_unit_solver` を dev-probe で実行し、51 tests がすべて通ることを確認する（`Ran 51 tests ... OK`）。
4. 封印の確認を検証する。Gate 2 の実行前に、本番評価設定ファイル 4件の SHA がマニフェストと一致し、ロックされたコードの SHA が一致し、production/results/ が空だったことを、gate2_results.json のヘッダ（seal_rows、results_empty_before_run）と done.txt §1 から確認する。
5. 一発の原則の遵守を検証する。Gate 2 の .out（`D:\mutaro-work\dsh-jobs\cf-0331-gate2.out`）を読み、最初の呼び出しがレポート整形でクラッシュし、ファイルが書き込まれなかったことを確認する。production/results/ にあるファイルが 3件だけであり、部分的なファイルや古いファイルがないことを確認する。
6. FAIL 判定の正しさを検証する。gate2_results.json の内容（verdict は FAIL、test3 は 0/3,123画素・e_a は null、d_prime は 0件・e_d′ は null、b2 は converged は true、cosθ は 0/30/40° すべて PASS）と、gate2_per_pixel.csv の内容（9,370行、すべての行が excluded、P0/P1/P2 の除外理由の件数が done.txt §3 と一致すること）を確認する。
7. 判定を出す：**PASS**（Gate 2 の実行は正しい。FAIL はソルバーの問題であり、実行の誤りではない）または **FAIL**（Gate 2 の実行に誤りがある。ブロッカーの指摘を列挙する）。ブロッカーがない場合は、非ブロッカーの指摘を Gate 1 改訂（cf-0333）への引き継ぎとして記録する。

## 守ること

- **ファイルを変更しないこと**。読むだけ、実行するだけである。
- **本番テスト (3)・(b2)・(d′) を実行しないこと。** これらは Gate 2 であり、このジョブでは実行禁止である。本番評価設定ファイルを読み込んで計算するコードを、このジョブでは実行しないこと。本番水面実現値を生成しないこと。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストを、テストや検証の入力として使わないこと（封印マニフェストへの記録と、静的な比較は除く）。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0334-gate2-cold\done.txt`（内容：読んだファイルの SHA256 と行数（独立再計算の値）、audit_bundle.py の実バンドルでの実行結果、単体テストの実行結果（51 tests）、封印の確認の検証結果、一発の原則の遵守の検証結果、FAIL 判定の正しさの検証結果、ブロッカーの指摘（あれば）と非ブロッカーの指摘、最終判定 PASS／FAIL）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る。ただし読むファイルの変更は禁止）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md・audit_bundle.py・v4_4_1_solver.py・test_unit_solver.py・gate2_harness.py・本番評価設定ファイル 4件・gate2_results.json・gate2_per_pixel.csv・gate2_report.md・GATE1-SEAL-MANIFEST.md・cf-0331 の done.txt・dev_validation.json は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
