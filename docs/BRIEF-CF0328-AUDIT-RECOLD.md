# BRIEF-CF0328-AUDIT-RECOLD：audit_bundle.py 修正版の再冷たい読み（別ジョブ）

- 作成：2026-12-07（cf-0328）
- 根拠：cf-0327 の修正が cf-0326 の冷たい読みのブロッカー B1（C2）と B2（C3）を本当に閉じたかを、再冷たい読みで確認する。修正の記録は `offline/out/cf0327-audit-fix/done.txt`（19,089 B）。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。**このジョブは別ジョブ（pc-dsh-detached）として発注する**。PROTOCOL v4.94 どおり、入れ子にしない。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。このジョブ自体が外側のセッションであり、ファイルを読み、スクリプトを実行するだけである。

## 目的

修正後の audit_bundle.py が Gate 1 の判定ラウンドで使う監査スクリプトとして適しているかを、冷たい読みで批判する。中心の問いは次の2つである。

1. cf-0326 のブロッカー B1（C2）と B2（C3）は本当に閉じたか。冷たい読みの反例（2文とコメントに残した D2 アンカー）が、今度は正しく FAIL になるか。
2. 修正で新しい穴・矛盾・実行不能な段・黙った前提が入っていないか。特に、SPEC の SHA の正規化（封印行の 64桁を 0 に置換）とスクリプト SHA の封印（SPEC §7.3）は、循環参照を正しく解消しているか。

## 読むファイル（これだけ）

- `SPEC-CLEAN.md`（421行、raw SHA `3747CC50…`、正規化 SHA `569BAEB2…`）
- `audit_bundle.py`（1,024行、SHA `F883A5EB…`）
- `dev-probe/v4_4_1_solver.py`（2,468行、SHA `7E6C40D1…`）
- `dev-probe/test_unit_solver.py`（907行、SHA `CA09209A…`）
- 修正の証拠（検証のためだけに読む）：`offline/out/cf0327-audit-fix/negative-tests.log`、`negative_tests.py`、`hashes.txt`、`done.txt` の §4（負のテストの記録）。負のテストの主張（2文は C2 で FAIL、コメントに残した D2 アンカーは C3 で FAIL）が正しいかを、実物で確認すること。
- 自己テストの証拠（検証のためだけに読む）：`offline/out/cf0325-audit-bundle/selftest-broken/MUTATION.md`、`selftest-broken.log`。
- **読んではいけないもの**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リスト。ネットワークも使わない。ファイルを変更しないこと。

## やること

1. 4ファイルの SHA256 と行数を独立に再計算し、上記の値と一致することを確認する。SPEC については、raw SHA（`3747CC50…`）と正規化 SHA（`569BAEB2…`、封印行の 64桁を 64個の `0` に置換して計算）の両方を再計算し、一致することを確認する。
2. `python audit_bundle.py` を実バンドルで実行し、`AUDIT: PASS`（exit 0）になることを確認する。
3. `python audit_bundle.py --root offline/out/cf0325-audit-bundle/selftest-broken` を壊れたコピーで実行し、`AUDIT: FAIL`（exit 1）になることを確認する。C1／C3／C4 の失敗の内訳が cf-0327 の done.txt §3 の記録と一致するかを、実物で確認する。
4. B1 の反例を再実行する：次の2文を SPEC のコピーへ注入し（実ファイルは変更しないこと。in-memory で差し替えるか、一時コピーを使うこと）、C2 が FAIL になることを確認する。
   ```text
   旧 R14 の検証を今回も実施する。
   復旧手順として R14 の検証を実施する。
   ```
   さらに、逆方向の引用（`当時は R14 の検証を実施する方針だった。`）が PASS（履歴として除外）になることと、`R14_foo`／`R1.5` が旧回次トークンとして拾われないことも確認する。
5. B2 の反例を再実行する：実 solver の `assign_global_dedupe` 本体を `return assign_raw_eps_b(roots, grid)` に置き換え、D2 リテラルを docstring とコメントに残した in-memory 版（実ファイルは変更しないこと）に対して、C3 が FAIL になることを確認する。`code/test anchors 20/21`、`D2 semantic` の失敗、`wiring 1/2` が出るかを、実物で確認する。
6. C1 summary の修正を確認する：壊れたコピーでの C1 summary が `section 2.1 / header mismatch` であり、`agree` を含まないことを確認する。自己封印の不一致テスト（スクリプトの SHA を強制的に差し替える）では、C1 が FAIL し、summary が `audit script SHA256 NOT sealed` になることを確認する。
7. スクリプト SHA の封印を確認する：SPEC §7.3 の封印行（`audit-script-sha256: F883A5EB…`）が、実スクリプトの SHA256 と一致することを確認する。正規化の方式（封印行の 64桁だけを `0` に置換し、それ以外の SPEC はバイトどおりにハッシュする）が、循環参照を正しく解消しているかを批判する。封印行を書き換えた場合に C1 が FAIL になることを確認する。
8. スクリプトのコードを読み、C1〜C4 の各チェックが正しいかを批判する。特に次の点を検証する。
   - C2：文単位の履歴判定が、新しい文型（丁寧形・必要性・同行別文・§10 末尾追記）でも正しく動くか。現在形の義務表現のリストに漏れがないか。履歴文の引用と現在の義務の区別は正しいか。
   - C3：AST 検査が、コメント／docstring 内のリテラルを正しく除外するか。D2 の式が `assign_global_dedupe` の本体内で実際に使われていることと、`assign_raw_eps_b` を呼ばないことの検査は正しいか。生産配線の AST 検査（`assigned` が `build_samples` の第1引数へ渡るデータフロー）は正しいか。
   - C1：正規化 SPEC SHA の固定値は、封印行以外の SPEC の変更を検出できるか。封印行の書き換えは C1 の自己封印検査で検出できるか。スクリプトと封印行を同時に書き換える攻撃は、外部レビューでしか検出できないことを明記する。
   - C4：31 件の単体テストの実行は、監査として十分か。property-based／invariant テストの欠如は、Gate 1 の監査としてブロッカーになるか（cf-0326 は条件付き非ブロッカーとした）。
9. 判定を出す：**PASS**（修正後の audit_bundle.py は Gate 1 の監査スクリプトとして適している。Step 4 は閉鎖し、Gate 1 へ進む）または **FAIL**（適していない。ブロッカーの指摘を列挙する）。ブロッカーがない場合は、非ブロッカーの指摘を Gate 1 への引き継ぎとして記録する。

## 守ること

- **ファイルを変更しないこと**。読むだけ、実行するだけである。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストは使わない（読まない・見ない）。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0328-audit-recold\done.txt`（内容：読んだ4ファイルの SHA256 と行数（独立再計算の値。SPEC は raw と正規化の両方）、audit_bundle.py の実バンドルでの実行結果、壊れたコピーでの実行結果、B1／B2 の反例の再実行結果、C1 summary の修正の確認、スクリプト SHA の封印の確認、C1〜C4 それぞれの批判と判定、ブロッカーの指摘（あれば）と非ブロッカーの指摘、最終判定 PASS／FAIL）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る。ただし読むファイルの変更は禁止）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md・audit_bundle.py・v4_4_1_solver.py・test_unit_solver.py・cf-0327 の done.txt・negative-tests.log・hashes.txt は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
