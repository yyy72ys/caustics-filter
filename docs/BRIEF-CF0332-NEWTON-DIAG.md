# BRIEF-CF0332-NEWTON-DIAG：Newton 収束失敗の診断（Gate 2 の STOP級ソルバー所見）

- 作成：2026-12-07（cf-0332）
- 根拠：cf-0331（Gate 2）は FAIL。本番水面実現値（P0／P1／P2）の全画素で、Newton が 1根も収束しなかった（P0 215,076／P1 213,420／P2 213,960 cell-pupil groups、非収束試行 約107万件／パッチ）。ロックされたソルバー（bilinear facet＋full Newton step＋bounded grace、0.714 mm 格子）の問題。Gate 2 でソルバー・damping／grace・m>=2 規則・許容差を変更して修正してはいけない。修正には新しい Gate 1 封印が必要。Gate 2 の記録は `offline/out/cf0331-gate2/done.txt`（7,003 B）と `production/results/gate2_results.json`（20,851 B）。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。**このジョブは別ジョブ（pc-dsh-detached）として発注する**。PROTOCOL v4.94 どおり、入れ子にしない。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。このジョブ自体が外側のセッションであり、ファイルを読み、スクリプトを実行するだけである。

## 目的

Gate 2 の STOP級ソルバー所見（Newton の根の収束失敗）を診断する。問うこと：「なぜ本番水面で Newton が 1根も収束しなかったのか？」原因を特定し、修正の提案を出す。**このジョブではソルバーを修正しないこと。** 診断だけを行う。修正は次の Gate 1 改訂（cf-0333）で行う。

## 読むファイル（これだけ）

- `dev-probe/v4_4_1_solver.py`（2,468行、SHA `7E6C40D1…`）— Newton 反復のコードを読む。特に根を求める関数（Newton 反復の初期推定、ステップ、収束判定、grace の扱い）と、bilinear facet の定義を読む。
- `offline/out/cf0331-gate2/gate2_harness.py`（68,142 B）— Gate 2 ハーネスの本番実行のコードを読む。特に本番水面実現値の生成（P0／P1／P2）と、根を求める呼び出しの部分を読む。
- `production/results/gate2_results.json`（20,851 B、SHA `C1D043F2…`）— Gate 2 の結果を読む。特に test3 の root_stats（groups、no_root_groups、root_count、newton_nonconverged）と、excluded_by_reason（footprint_no_water_intersection、no_applied_subrays）を読む。
- `production/results/gate2_per_pixel.csv`（682,395 B、SHA `3EBCD137…`）— 画素ごとの状態／理由の記録を読む。特に `no_applied_subrays` の画素の分布（どの画素で、どの理由で）と、`footprint_no_water_intersection` の画素の分布を読む。
- `production/production-patches.json`（177行、SHA `11BE196C…`）— 本番水面の定義を読む。特に P0／P1／P2 のパッチ定義（中心、サイズ、格子ノード数、ノード間隔、基本曲率 κ、成分の位相シード、波長、振幅、方向）を読む。
- `production/production-seeds.json`（21行、SHA `2CD1E4DA…`）— 本番シードを読む。
- `SPEC-CLEAN.md`（428行、SHA `23C0B789…`）— ソルバーの契約を読む。特に Newton 反復の仕様（§2.1、§5.1）と、bilinear facet の定義を読む。
- Gate 2 の証拠（検証のためだけに読む）：`offline/out/cf0331-gate2/done.txt`、`dev_validation.json`。
- **読んではいけないもの**：本番評価画素リスト（`production/evaluation-pixels.json`）を評価の入力として使わないこと（診断のために画素の分布を読むのはよいが、画素リストをテストや検証の入力として使わないこと）。ネットワークも使わない。ファイルを変更しないこと。

## やること

1. ソルバーの Newton 反復のコードを読む。根を求める関数の初期推定、ステップ、収束判定、grace の扱いを、SPEC の仕様と照合する。SPEC とコードが一致しているかを確認する。一致していない場合は、その箇所を記録する。
2. 本番水面のデータを読み、Newton が収束しない原因の仮説を立てる。特に次の点を調べる。
   - 本番水面の粗さ：パッチの格子間隔（0.714 mm）と、コサイン摂動の振幅（0.0002／0.0001／6e-05 m）と波長（0.08／0.05／0.032 m）から、水面の傾きと曲率を計算する。bilinear facet の近似誤差が、Newton の収束を妨げるほど大きいかを評価する。
   - Newton 反復の初期推定：初期推定が、収束域の外にあるかを評価する。初期推定の誤差が、Newton の収束を妨げるほど大きいかを評価する。
   - Newton 反復のステップ：full Newton step（damping=False）が、収束を妨げるほど大きいかを評価する。damping が必要かを評価する。
   - Newton 反復の収束判定：収束判定が厳しすぎるかを評価する。収束判定の閾値が、bilinear facet の近似誤差よりも小さいかを評価する。
   - grace の扱い：bounded grace が、Newton の収束を妨げるかを評価する。grace の範囲が、根の位置を捉えるのに十分かを評価する。
3. 開発データで再現実験を行う。**本番データは使わないこと。** 制御された開発用パッチ（同じ κ、同じ摂動の振幅／波長、同じ格子間隔）を作成し、Newton が収束しないことを再現する。再現実験では、仮説を1つずつ切り分ける（例：摂動の振幅を小さくしたら収束するか、格子間隔を細かくしたら収束するか、damping を入れたら収束するか、初期推定を変えたら収束するか）。
4. 原因を特定する。原因が (a) Newton 反復のバグ（ヤコビアン、ステップ、収束判定の誤り）、(b) 本番水面が bilinear facet 近似に対して粗すぎる／曲率が高すぎる、(c) Newton 反復に damping が必要、(d) 初期推定が悪い、(e) その他、のどれかを、証拠とともに記録する。複数の原因が重なっている場合は、その旨を記録する。
5. 修正の提案を出す。ソルバーのどこをどう変えるか、SPEC の変更が必要か、テストの追加が必要か、を記録する。修正の提案は、Gate 1 改訂（cf-0333）への入力として使う。

## 守ること

- **ソルバーを修正しないこと。** 診断だけを行う。修正は次の Gate 1 改訂（cf-0333）で行う。
- **本番データは使わないこと。** 再現実験は開発データで行う。本番評価画素リスト（`production/evaluation-pixels.json`）を評価の入力として使わないこと（診断のために画素の分布を読むのはよいが、画素リストをテストや検証の入力として使わないこと）。
- **ファイルを変更しないこと。** 読むだけ、実行するだけである。ただし、再現実験のための開発用スクリプト（例：`offline/out/cf0332-newton-diag/repro_*.py`）は、診断の証拠として作成してよい。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0332-newton-diag\done.txt`（内容：読んだファイルの SHA256 と行数、Newton 反復のコードの読み戻し（SPEC との照合）、本番水面のデータの読み戻し（粗さ・傾き・曲率の計算）、再現実験の結果（仮説の切り分け）、原因の特定と証拠、修正の提案）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る。ただし読むファイルの変更は禁止）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md・v4_4_1_solver.py・test_unit_solver.py・gate2_harness.py・gate2_results.json・gate2_per_pixel.csv・production-patches.json・production-seeds.json・cf-0331 の done.txt・dev_validation.json は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
