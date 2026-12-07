# BRIEF-CF0327-AUDIT-FIX：audit_bundle.py の修正（B1＋B2＋C1 summary＋スクリプト SHA の封印）

- 作成：2026-12-07（cf-0327）
- 根拠：cf-0326 の冷たい読みの判定は FAIL。ブロッカーは B1（C2）と B2（C3）。冷たい読みの記録は `offline/out/cf0326-audit-cold-read/done.txt`（35,091 B）。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。audit_bundle.py 修正版の冷たい読みは、**このブリーフに入れない**。cf-0327 が着地した後に、部屋が別ジョブ（pc-dsh-detached）として発注する（PROTOCOL v4.94。入れ子にしない）。ブリーフに冷たい読みの段を書かないこと。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。

## 目的

cf-0326 の冷たい読みで指摘されたブロッカー B1（C2）と B2（C3）を修正し、C1 の summary の虚偽表示を直し、audit_bundle.py 自身の SHA を SPEC-CLEAN.md §7.3（Gate 1 の封印マニフェスト）に含める。修正後の audit_bundle.py は、再冷たい読み（cf-0328）で PASS することを目指す。

## 修正するもの

### B1（C2）：履歴判定を文単位・文脈単位にする

現状の欠陥（cf-0326 §6.2、部屋が独立再現して確認済み）：次の2文は現在の義務だが、C2 は履歴行として黙って除外し、0件 PASS になる。

```text
旧 R14 の検証を今回も実施する。
復旧手順として R14 の検証を実施する。
```

原因：(1) 履歴マーカーが行全体の部分文字列一致であり、`旧` が `復旧` の中の部分文字列でも履歴扱いになる。(2) `OLD_ROUND_INSTRUCTION` の10名詞パターン（当該／要求／条項／契約／提出／実施／固定／確認／閉鎖／開始／従う）の外側の自然な文型（`R14 の検証を今回も実施する`、`R14 の検証を実施する`）は、履歴マーカーがあると除外される。

修正：

- 履歴判定を行全体の部分文字列ではなく、**旧回次トークンの近傍・文単位**で判定する。`旧` が `復旧` の中の部分文字列である場合は、履歴マーカーとして数えないこと（単語境界を要求する）。
- `R1〜R14` を含む行は、履歴マーカーの近接だけで除外しないこと。**少なくとも現在形の義務表現（「今回も」「実施する」「従う」「適用する」「行う」などの現在形の動詞＋義務の文脈）を検出したら FAIL**にすること。
- 上記の2文が C2 で FAIL になることを、負のテストで示すこと（監査スクリプトの実行ログに残すか、done.txt に記録する）。
- 逆方向の誤り（履歴文の引用が現在扱いになる）にも注意すること。履歴文の引用と現在の義務を文法的に区別する（cf-0326 §6.3）。

### B2（C3）：アンカーを関数本体・AST の検査にする

現状の欠陥（cf-0326 §7.2、部屋が独立再現して確認済み）：`assign_global_dedupe` の本体を `return assign_raw_eps_b(roots, grid)` に置き換え、D2 リテラル（`duplicates=n_assign - (len(unique) - no_cell)`）をコメントに残すだけで、C3 は 21/21・wiring 2/2 で PASS する。原因：(1) アンカーの検査が `literal not in files[key]` の全文 substring であり、関数本体・AST・呼び出し関係を見ていない。(2) 生産配線の検査が `solve_paraboloid_patch` の本文だけを見ており、`assign_global_dedupe` の本体が `assign_raw_eps_b` に委譲していても捕まえない。

修正：

- アンカーの検査を全文 substring ではなく、**関数本体・AST**で検査する。コメント／ドキュメント内のリテラルを除外する。
- D2 については、`assign_global_dedupe` の本体内で `duplicates` の式が実際に使われ、`assign_raw_eps_b` を呼ばないことを検査する。
- 生産配線については、`solve_paraboloid_patch` の本文だけでなく、`assign_global_dedupe` の本体と、その戻り値が実際に `build_samples` に渡るデータフローを検査する。
- 上記の反例（本体を `return assign_raw_eps_b(roots, grid)` に置き換え、D2 リテラルをコメントに残した版）が C3 で FAIL になることを、負のテストで示すこと（監査スクリプトの実行ログに残すか、done.txt に記録する）。

### C1 summary の虚偽表示の修正

現状の欠陥（cf-0326 §5.3、コード 321–322行）：FAIL 時に summary が `section 2.1 + header agree for solver/test` と表示されるが、直後の detail は `section 2.1 hash ... != actual` と言っている。summary 文字列が `ok` と無関係に固定されているため。

修正：summary を `ok` から導出する（実際に一致した項目だけを書く）。C3 の summary も同様に、番号破綻時に `intact`、閉鎖証拠欠落時に `with closure evidence` と表示し得るので、同じ形で修正する。

### C1 の自己言及：スクリプト自身の SHA を SPEC §7.3 に封印する

現状の欠陥（cf-0326 §5.2）：マニフェストの「正」がスクリプト内にあるため、スクリプト自体を書き換えれば 4つのハッシュをすべて再基準化できる。`audit_bundle.py` には自己ハッシュ、署名、外部マニフェストがない。

修正：`audit_bundle.py` 自身の SHA256 を SPEC-CLEAN.md §7.3（Gate 1 の封印マニフェスト）に含め、スクリプトを不変物として扱う。更新は別レビューにする。

**順序（循環参照を解くための手順。必ずこの順序で実行すること）**：

1. スクリプトを修正する（B1、B2、C1 summary）。
2. 修正後のスクリプトの SHA256 を計算する。
3. SPEC-CLEAN.md §7.3 へその SHA を含める（監査スクリプトを封印リストに加える。更新手順も §7.3 に1行で記録する）。
4. スクリプトの `EXPECTED_SHA256`（SPEC）を、新しい SPEC の SHA256 へ更新する（SPEC の SHA は §7.3 の追加で変わるため）。
5. `python audit_bundle.py` を再実行して `AUDIT: PASS`（exit 0）を確認する。

## 守ること

- **31 tests は全て通したままにすること**。audit_bundle.py の修正で既存のテストを壊さないこと。solver／test のコードは変更しないこと（変更するのは audit_bundle.py と SPEC-CLEAN.md §7.3 のみ）。
- **自己テストは維持すること**：ε_b の二重計上を再現した壊れたコピー（`offline/out/cf0325-audit-bundle/selftest-broken/`）に対して、修正後の監査スクリプトが `AUDIT: FAIL`（exit 1）になること。壊れたコピーの C1／C3／C4 の失敗の内訳は、cf-0325 の done.txt §3 と一致すること。
- **新しい C2／C3 は冷たい読みの反例を捕まえること**：上記の2文は C2 で FAIL になること。コメントに残した D2 アンカーは C3 で FAIL になること。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストは使わない（読まない・見ない）。
- **One-Way Ratchet**：許容差（0.5 px／5%）と E ≤ 1.0 の定義と配分ルールは変えない。SPEC §7.3 の追加は封印マニフェストの変更であり、契約の変更ではない。E の配分式（厳しい側の単純和）は変えない。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0327-audit-fix\done.txt`（内容：修正後の audit_bundle.py の SHA256、修正した箇所（B1／B2／C1 summary／スクリプト SHA の封印）それぞれの修正内容と確認方法、4つのチェックそれぞれの確認方法と結果、自己テスト（壊れたコピーへの FAIL）の結果、冷たい読みの反例（2文とコメント D2 アンカー）の負のテストの結果、単体テストの結果（全テスト数と Pass 数）、SPEC §7.3 の封印の記録）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md・audit_bundle.py・v4_4_1_solver.py・test_unit_solver.py・ARCHIVE-50-ITEMS.md・cf-0326 の done.txt は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
