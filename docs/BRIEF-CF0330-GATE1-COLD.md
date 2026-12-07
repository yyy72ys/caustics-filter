# BRIEF-CF0330-GATE1-COLD：Gate 1 の冷たい読み（別ジョブ）

- 作成：2026-12-07（cf-0330）
- 根拠：cf-0329（Gate 1：契約・実装ロック審査）は PASS。Gate 1 の封印が正しいかを、冷たい読みで確認する。Gate 1 の記録は `offline/out/cf0329-gate1/done.txt`（16,226 B）。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。**このジョブは別ジョブ（pc-dsh-detached）として発注する**。PROTOCOL v4.94 どおり、入れ子にしない。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。このジョブ自体が外側のセッションであり、ファイルを読み、スクリプトを実行するだけである。

## 目的

Gate 1 の封印（契約・実装ロック）が正しいかを、冷たい読みで批判する。中心の問いは次の3つである。

1. 封印マニフェスト（GATE1-SEAL-MANIFEST.md）の SHA256 が、実際のファイルと一致するか。SPEC・solver・test・audit_bundle.py・本番評価設定ファイル 4件の SHA が、すべて正しいか。
2. 本番 PRESET 評価セットと D・D2 の重なりは本当にないか（cf-0317 の未確定点）。done.txt §5 の「重なりなし」の主張を、独立に再確認する。
3. 本番結果ディレクトリ（production/results/）が本当に空か。本番テスト (3)・(b2)・(d′) が実行されていないか。

## 読むファイル（これだけ）

- `GATE1-SEAL-MANIFEST.md`（289行、SHA `3C7B5FDA…`）
- `SPEC-CLEAN.md`（428行、raw SHA `23C0B789…`、正規化 SHA `AA4F19BE…`）
- `audit_bundle.py`（1,024行、SHA `A555BE6E…`）
- `dev-probe/v4_4_1_solver.py`（2,468行、SHA `7E6C40D1…`）
- `dev-probe/test_unit_solver.py`（1,582行、SHA `9C7F22CA…`、51 tests）
- 本番評価設定ファイル 4件：`production/PRESET-main.json`（85行、SHA `053B254C…`）、`production/production-patches.json`（177行、SHA `11BE196C…`）、`production/evaluation-pixels.json`（12,520行、SHA `68AD10EB…`、3,123画素）、`production/production-seeds.json`（21行、SHA `2CD1E4DA…`）
- Gate 1 の証拠（検証のためだけに読む）：`offline/out/cf0329-gate1/done.txt`、`final-hashes.txt`、`dd-overlap.txt`、`production-results-empty.txt`、`audit-real.log`、`unit-tests-added.log`、`tools/make_production_config.py`。
- **読んではいけないもの**：本番の水面実現値（`production-patches.json` の定義は読んでよいが、実現値を生成してはいけない）。ネットワークも使わない。ファイルを変更しないこと。

## やること

1. 上記のファイルの SHA256 と行数を独立に再計算し、done.txt §3 と final-hashes.txt の値と一致することを確認する。SPEC については、raw SHA（`23C0B789…`）と正規化 SHA（`AA4F19BE…`、封印行の 64桁を 64個の `0` に置換して計算）の両方を再計算し、一致することを確認する。封印行が SPEC 全体で 1箇所だけであることも確認する。
2. `python audit_bundle.py` を実バンドルで実行し、`AUDIT: PASS`（exit 0）になることを確認する。C4 が 51/51 であることを確認する。
3. `python -m unittest test_unit_solver` を dev-probe で実行し、51 tests がすべて通ることを確認する（`Ran 51 tests ... OK`）。
4. 封印マニフェスト（GATE1-SEAL-MANIFEST.md）の内容を、実際のファイルと照合する。マニフェストに記録された SHA256 が、実際のファイルの SHA256 と一致することを確認する。マニフェストに含まれるべき項目（SPEC・solver・test・audit_bundle.py・本番評価設定ファイル 4件の SHA、本番結果ディレクトリの空き、来歴表、cf-0326 の 14件の状態、cf-0328 の N1〜N10 の引き継ぎ、絶対規則の遵守、再現コマンド、Gate 2 の条件）がすべてあることを確認する。欠けている項目があれば、指摘すること。
5. 本番 PRESET 評価セットと D・D2 の重なりを、独立に再確認する。方法：test_unit_solver.py の D／D2 の fixture（`flat_camera(f=0.05, N=2.8, s_f=0.12, h_a=0.18)`、平らな面、理想の 2次元点、センサー画素なし）と、production/PRESET-main.json の値（`h_a=1.0 m`、`f=34.78906 mm`、`s_f=1.6 m`、`N=1.4`、`κ=−5 /m`、3,123画素）を、静的に比較する。**ソルバーを実行しないこと。光線を追跡しないこと。本番画素の評価をしないこと。** 重なりがある場合は、その旨を記録し、Gate 1 の判定に含めること。重なりがない場合は、その確認方法と結果を記録すること。
6. 本番結果ディレクトリ（`production/results/`）が空であることを確認する（`Get-ChildItem -Force -File -Recurse production\results` で recursive file count = 0）。空でない場合は、その内容を記録し、Gate 1 の判定に含めること。
7. 追加テスト（20件）が、SPEC §5.1 readiness の追加項目を本当に満たすかを、スポットチェックする。特に次の点を検証する。
   - T-seff 16/64：`n_u=16` と `n_u=64` での `S_eff` の一致が、実際の遮蔽（高さ場オクルーダ）を通しているか。`S_eff` 不一致の負のテストがあるか。
   - T-grace：Newton の1歩脱出が、1次元玩具ではなく実ソルバ（bilinear facet）で確認されているか。
   - T-four／T-jac：`damping=False`（生産の bounded-grace ポリシー）で確認されているか。
   - T-cos-3d：合成と `tol` 床が検査されているか。T-cos-arith：30°（識別不能の対照）が検査されているか。
   - T-tol：許容差の定数値を、SPEC §1.1 の値と照合するテストになっており、定数が変われば FAIL するか。
   - D5 saddle (5,-5)、D6 二重計上防止 max、D7 独立選別の負のテスト、N8 の不変条件テスト（`duplicates >= 0`、ランダム格子・境界・pupil index）があるか。
   - 追加テストが、既存の 31 tests を壊していないか（51 tests がすべて通ることを確認する）。
8. 本番評価設定ファイルの値が、SPEC の値と一致することを確認する。PRESET-main.json の `h_a`、`f`、`s_f`、`N`、`κ`、`tol`、`E` の定義が、SPEC §5.2 と一致することを確認する。evaluation-pixels.json の画素数が 3,123件であることを確認する（ファイルを読み込んで数えるのではなく、JSON のメタデータで確認する。画素リストを評価の入力として使わないこと）。
9. 判定を出す：**PASS**（Gate 1 の封印は正しい。Gate 1 は閉鎖し、Gate 2 へ進む）または **FAIL**（封印が正しくない。ブロッカーの指摘を列挙する）。ブロッカーがない場合は、非ブロッカーの指摘を Gate 2 への引き継ぎとして記録する。

## 守ること

- **ファイルを変更しないこと**。読むだけ、実行するだけである。
- **本番テスト (3)・(b2)・(d′) を実行しないこと。** これらは Gate 2 であり、このジョブでは実行禁止である。本番評価設定ファイルを読み込んで計算するコードを、このジョブでは実行しないこと。本番水面実現値を生成しないこと。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストを、テストや検証の入力として使わないこと（封印マニフェストへの記録と、静的な比較は除く）。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0330-gate1-cold\done.txt`（内容：読んだファイルの SHA256 と行数（独立再計算の値。SPEC は raw と正規化の両方）、audit_bundle.py の実バンドルでの実行結果、単体テストの実行結果（51 tests）、封印マニフェストの照合結果、D／D2 の重なりの再確認結果、本番結果ディレクトリの空きの確認、追加テストのスポットチェック結果、本番評価設定ファイルの値の確認、ブロッカーの指摘（あれば）と非ブロッカーの指摘、最終判定 PASS／FAIL）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る。ただし読むファイルの変更は禁止）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：GATE1-SEAL-MANIFEST.md・SPEC-CLEAN.md・audit_bundle.py・v4_4_1_solver.py・test_unit_solver.py・本番評価設定ファイル 4件・cf-0329 の done.txt・final-hashes.txt・dd-overlap.txt・production-results-empty.txt は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
