# BRIEF-CF0323-GATE1-PREP：Gate 1 開始準備（SPEC-CLEAN.md の旧マニフェスト更新＋D2 診断専用 duplicates の修正）

- 作成：2026-12-07（cf-0323）
- 根拠：cf-0321 の done.txt §5.3/§6 と cold-read-2-report.md の非ブロッカー指摘のうち、Gate 1 の開始前に閉じるもの
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。Gate 1 の開始準備の変更が終わったら、冷たい読みを1回回す段をこのブリーフの段 3 に入れた。入れ子の dsh headless 起動は MISSING_CREDENTIAL で死ぬため、冷たい読みの発射形はランナー経由（`D:\mutaro-work\run-dsh-headless.ps1`）にする。ランナー経由でも起動できない場合は、隔離サブエージェントでの代替を明記すること（cf-0320／cf-0321 の実例どおり）。**注意**：cf-0321 では、ワーカーが DSH_HOME をワークスペース配下に設定して素の `dsh headless` を呼んだところ、入れ子の dsh-home の cordis.patch.yml が空（217 B、`[]`）で、プロファイルが deepseek-official へフォールバックし DEEPSEEK_API_KEY で死んだ。**DSH_HOME を手動で設定して素の dsh を呼ぶ形は取らないこと。ランナー経由で起動すること。**

## 目的

Gate 1 の開始前に、次の2件を閉じる。契約の合否判定ではない。Gate 1 はこの後に開始する。

## 変更する2件

### (a) SPEC-CLEAN.md の旧マニフェストの更新

- SPEC-CLEAN.md（412行、SHA `c65a406f…`）の §2.1／§5.1／§9 に残る旧 SHA・旧行数・旧テスト数・「D1-D7 未閉鎖」を、cf-0321 着地後の現行値へ更新する。
  - 参照コード：`v4_4_1_solver.py` は SHA `00e5e309…`、2,464行。`test_unit_solver.py` は SHA `dd418184…`、890行。単体テストは 30 tests。
  - 「D1-D7 未閉鎖」は「D1-D7 は Gate 0 で閉じた（cf-0321）」へ更新する。
  - §3.2 の「2.3%」は禁止重み `1/J_s` の差であり、局所 `g_u` と密トレースの差（3.6e-5）ではないことを明記する。
- SPEC-CLEAN.md の契約（許容差・E の定義・配分）は変えないこと。変えるのはマニフェストの参照値だけである。

### (b) D2 の診断専用 `assign_half_open_source_only` の duplicates の修正

- `assign_half_open_source_only` の duplicates が、in-grid 1 + out-of-grid 1 の場合に 1 を返す誤りを修正する（本来 0）。生産経路 `assign_global_dedupe` は正しい。
- 修正の確認方法：in-grid 1 + out-of-grid 1 の場合に duplicates が 0 になるテストを追加する。

## 守ること

- **30 tests は全て通したままにすること**。壊したら Gate 1 の開始準備は閉じない。変更後の単体テストは 30＋新規（D2 診断修正のテスト）で全て Pass すること。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストは使わない（読まない・見ない）。開発用治具だけを使う。
- **One-Way Ratchet**：許容差（0.5 px／5%）と E ≤ 1.0 の定義と配分ルールは変えない。変えるのは実装側とマニフェストの参照値だけである。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0323-gate1-prep\done.txt`（内容：SPEC-CLEAN.md の新旧 SHA・行数、変更した関数のリスト、新旧の SHA256、単体テストの結果（全テスト数と Pass 数）、(a)(b) それぞれの閉鎖の確認方法と結果）。

## 冷たい読み（段 3、必須）

- 変更が終わったら、冷たい読みを1回回す：dsh 新規セッションに SPEC-CLEAN.md＋変更後の `v4_4_1_solver.py`＋`test_unit_solver.py` だけを読ませて、(a)(b) の閉鎖が正しいかを批判させる。
- **起動の段**：入れ子の起動は素の `dsh` ではなく**ランナー経由**にする。形は `powershell -NoProfile -ExecutionPolicy Bypass -File D:\mutaro-work\run-dsh-headless.ps1 -TaskFile <タスクファイル> -OutFile <出力ファイル> -WorkDirFile <workdirファイル>`。WorkDirFile には cold-read のフォルダ（`D:\yohey2026\dsh\muse\caustics-filter\offline\out\cf0323-gate1-prep\cold-read`）を書いたファイルを渡すこと。ランナーがそのフォルダへ cd して dsh を起動する（`--profile headless`、`workspace-write` モード）。
- **DSH_HOME を手動で設定して素の dsh を呼ぶ形は取らないこと**（cf-0321 の実例：入れ子の dsh-home のパッチが空になり、deepseek-official へフォールバックして DEEPSEEK_API_KEY で死んだ）。
- ランナー経由でも起動できない場合は、隔離サブエージェントでの代替を明記すること（cf-0320／cf-0321 の実例どおり、置換は done.txt に正直に記録する）。
- 指摘があれば Gate 1 の前に直すか、既知の限界として受け入れる（受け入れは本人の判断）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md・v4_4_1_solver.py・test_unit_solver.py・cf-0321 の done.txt は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
