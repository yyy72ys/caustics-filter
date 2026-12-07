# BRIEF-CF0325-AUDIT-BUNDLE：Step 4 — audit_bundle.py の実装

- 作成：2026-12-07（cf-0325）
- 根拠：PLAN-V4-4-1-PROBE-FIRST.md の Step 4。手作業の照合表（RESULT.md／SEMANTIC-CHECK.md の手動メンテ）を廃止し、決定論的チェックを自動化する。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。audit_bundle.py 完成後の冷たい読みは、**このブリーフに入れない**。cf-0325 が着地した後に、部屋が別ジョブ（pc-dsh-detached）として発注する（PROTOCOL v4.94。入れ子にしない）。ブリーフに冷たい読みの段を書かないこと。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。

## 目的

Gate 1 の判定ラウンドで使う、決定論的な監査スクリプト `audit_bundle.py` を実装する。手作業の照合表の代わりに、スクリプトがバンドルの完全性を機械的に検証する。

## audit_bundle.py が行う4つのチェック

スクリプトは `D:\yohey2026\dsh\muse\caustics-filter\audit_bundle.py` として置き、`python audit_bundle.py` で実行できること。終了コードは、すべてのチェックが通れば 0、1つでも失敗すれば 0以外。結果は標準出力に1行ずつ出し、最後に `AUDIT: PASS` または `AUDIT: FAIL` を出すこと。

1. **SHA256 一致検証**：バンドルのファイル（SPEC-CLEAN.md、`dev-probe/v4_4_1_solver.py`、`dev-probe/test_unit_solver.py`、ARCHIVE-50-ITEMS.md）の SHA256 を、マニフェスト（SPEC-CLEAN.md §2.1 の表とヘッダ）に書かれた値と照合する。不一致があれば FAIL。
2. **旧回次文字列の 0件チェック**：現行の SPEC-CLEAN.md の指示部分（履歴として明示した箇所を除く）に、旧回次（R14／R13 など）の表記が現行指示として残っていないことを確認する。履歴として明示した箇所（「当時」「履歴として残す」と書かれた行）は対象外。現行指示としての残存が1件でもあれば FAIL。
3. **50項目アンカーの有効性・無効リストとの不整合チェック**：SPEC-CLEAN.md の 50項目アンカー（§2.5 の D1〜D7 と §6 の来歴表の参照）が、ARCHIVE-50-ITEMS.md の無効リスト #1〜#59 と矛盾していないことを確認する。具体的には、無効リストにある項目が現行の契約として使われていないこと、およびアンカーの指す行番号・見出しが実ファイルに存在することを確認する。不整合があれば FAIL。
4. **単体テストの実行とパス確認**：`dev-probe` で `python -m unittest test_unit_solver` を実行し、31 tests がすべて Pass することを確認する。1件でも失敗すれば FAIL。

## 欠陥を捕まえられることの自己テスト（必須）

R15 の netcheck が 50/50・0件を返しながら ε_b のセルをまたぐ二重計上を見逃した実例がある。監査スクリプトは、欠陥を見逃さないことを**自己テストで示す**こと。

- ε_b の二重計上を再現した壊れたコピー（`assign_global_dedupe` を外し、(c) の ε_b 拡張だけを残した版）に対して、スクリプトが FAIL を返すことを確認する。壊れたコピーはテスト用の別フォルダに置き、本物のファイルを壊さないこと。
- 自己テストの結果は done.txt に記録すること。

## 守ること

- **31 tests は全て通したままにすること**。audit_bundle.py の追加で既存のテストを壊さないこと。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストは使わない（読まない・見ない）。開発用治具だけを使う。
- **One-Way Ratchet**：許容差（0.5 px／5%）と E ≤ 1.0 の定義と配分ルールは変えない。audit_bundle.py は監査スクリプトであり、契約を変更しない。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0325-audit-bundle\done.txt`（内容：audit_bundle.py の SHA256、4つのチェックそれぞれの確認方法と結果、自己テスト（壊れたコピーへの FAIL）の結果、単体テストの結果（全テスト数と Pass 数））。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md・v4_4_1_solver.py・test_unit_solver.py・ARCHIVE-50-ITEMS.md・PLAN-V4-4-1-PROBE-FIRST.md は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
