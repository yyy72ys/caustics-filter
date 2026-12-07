# BRIEF-CF0335-GATE2-R2：Gate 2 再実行（新しい Gate 1 封印 R2 での一発本番・最終裁定）

- 作成：2026-12-07（cf-0335）
- 根拠：Gate 1 改訂（cf-0333）は PASS。新しい封印は GATE1-SEAL-MANIFEST-R2.md（SHA C697E961…）。Gate 2 の再実行へ進む。cf-0331（Gate 2）は FAIL（Newton 収束失敗）で着地した。cf-0332（Newton 診断）は原因を特定した（bilinear facet の曲率欠落＋探索・対応付けのブロッカー）。cf-0333（Gate 1 改訂）はソルバーを修正し（解析セル内モデル＋C1 Hermite facet、瞳孔ごとの backprojection＋開口 union、4つの独立した瞳孔サブ光線＋q_chief 所有権）、SPEC v1.4 を更新し、テスト T1〜T8 を追加し、新しい封印を作成した。Gate 2 の再実行は、修正後のソルバーで本番評価を実行し、E ≤ 1.0 を判定する。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。**このジョブは別ジョブ（pc-dsh-detached）として発注する**。PROTOCOL v4.94 どおり、入れ子にしない。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。このジョブ自体が外側のセッションであり、ファイルを読み、スクリプトを実行するだけである。

## 目的

修正後のソルバーで本番評価を実行し、E ≤ 1.0 を判定する。問うこと：「修正後のソルバーは、本番水面で根を収束させ、画素を評価し、E ≤ 1.0 を満たすか？」

## やること

1. **古い cf-0331 FAIL 結果をアーカイブする**。production/results/ にある 3件（gate2_results.json、gate2_per_pixel.csv、gate2_report.md）を、production/results-archive/cf0331-fail/ へ移動する（削除ではなくアーカイブ。証拠として残す）。移動後、production/results/ が空であることを確認する（ファイル数 0、ディレクトリ数 0）。
2. **封印を確認する**。新しい封印マニフェスト GATE1-SEAL-MANIFEST-R2.md の表と、実ファイルの SHA256／行数を照合する。対象：SPEC-CLEAN.md v1.4（SHA 3807EFD5…、470行）、audit_bundle.py（SHA 2EE19AC1…、1024行）、dev-probe/v4_4_1_solver.py（SHA CE030B3C…、2785行）、dev-probe/test_unit_solver.py（SHA D49A4528…、1884行）、gate2_harness_r2.py（SHA AA517B31…）、ARCHIVE-50-ITEMS.md（SHA 49719A33…、不変）、本番評価設定ファイル 4件（PRESET-main.json 053B254C…、production-patches.json 11BE196C…、evaluation-pixels.json 68AD10EB…、production-seeds.json 2CD1E4DA…、すべて不変）。1バイトでも変われば、新しい Gate 1 封印なしでは本番評価を実行しないこと。
3. **開発データで検証する**。新しいハーネス gate2_harness_r2.py で開発検証を実行し、DEV VALIDATION: PASS（36/36 チェック）になることを確認する。開発値（e_a=0.013、e_b2=1.04e-9、e_d′=0.0298、E=0.0429、138画素中 1画素評価）が再現されることを確認する。開発検証が通らなければ、本番評価を実行しないこと。
4. **本番評価を一度だけ実行する**。新しいハーネス gate2_harness_r2.py で本番評価を実行する。評価条件は PRESET-main.json（main-v2：h_a=1.0 m、f=34.78906 mm、s_f=1.6 m、N=1.4、κ=−5 /m、tol=max(0.5 px, 5%)、E=e_a+e_b2+e_d′≤1.0、b2 段階列 (2.8,4)→(4.0,16)→(5.6,64)、dense 2倍／N_u=16、cos 0/30/40°）と production-patches.json（P0/P1/P2、1.28 m 四方、1793×1793 ノード、0.714 mm、splitmix64 位相シード）と evaluation-pixels.json（3,123画素、32 px 格子＋境界＋アンカー）と production-seeds.json（マスター CF0329A1B2C3D4E5）である。**本番評価は一度だけ実行すること**。一発の原則：本番呼び出しを途中で kill して最適化してはいけない（cf-0334 の冷たい読み N1 の教訓）。最適化が必要なら本番実行の前に行うこと。レポート整形でクラッシュした場合は、バグを修正し、開発データでの検証を再実行して通り、本番評価を一度だけ再実行すること（本番結果が存在する前の再実行であり、ブリーフの許容ケース）。
5. **結果を記録する**。production/results/ に 3件の結果ファイルを書く（gate2_results.json、gate2_per_pixel.csv、gate2_report.md）。結果ファイルのヘッダにマニフェスト SHA（C697E961…）と UTC/JST 開始・終了を印字する。結果ファイルの SHA256 を記録する。
6. **判定を出す**。契約（SPEC §1.2／§5.2、凍結）：E = e_a + e_b2 + e_d′ ≤ 1.0。個別上限 e_a ≤ 1、e_b2 ≤ 1、e_d′ ≤ 1 もすべて満たすこと。個別上限だけでは合格としない。未確定・未評価は合格扱いしない。結果を見て閾値を緩めた遡及合格は認めない。判定は **PASS**（E ≤ 1.0 を満たす。すべての項が評価され、すべての個別上限を満たす）または **FAIL**（E ≤ 1.0 を満たさない。またはいずれかの項が未評価。ブロッカーの指摘を列挙する）。
7. **残るリスクを測る**。開発カバレッジは疎い（138画素中 1画素だけが照らされる）。Gate 2 は本番の pixels_evaluated／除外件数を報告し、数画素の結果を合格と呼ばず診断すること。除外理由の件数（footprint_no_water_intersection、no_applied_subrays、chief_q_outside_pixel、chief_root_not_converged）を記録すること。

## 守ること

- **本番評価設定ファイル 4件は変更しないこと。** PRESET-main.json、production-patches.json、evaluation-pixels.json、production-seeds.json は、Gate 1 で封印されたものである。変更すれば新しい Gate 1 封印が必要になる。
- **許容差（0.5 px／5%／E<=1）と E の配分式（E = e_a + e_b2 + e_d′ ≤ 1.0）は変えないこと。** これらは凍結されている。
- **本番評価は一度だけ実行すること。** 一発の原則。cf-0334 の冷たい読み N1 の教訓：本番呼び出しを途中で kill して最適化してはいけない。最適化が必要なら本番実行の前に行うこと。
- **Holdout 分離**：本番の PRESET 評価条件群・本番水面実現値・本番評価画素リストを、テストや検証の入力として使わないこと（封印マニフェストへの記録と、静的な比較は除く）。開発検証は開発データ（開発シード 20261207）で行うこと。
- **冷たい読みはこのブリーフに入れない**。cf-0335 が着地した後に、部屋が別ジョブ（cf-0336）として発注する。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0335-gate2-r2\done.txt`（内容：封印の確認結果（8件の SHA 照合）、開発検証の結果（36/36 チェック、e_a／e_b2／e_d′／E）、本番評価の実行記録（開始・終了時刻、UTC/JST）、結果ファイルの SHA256、判定（PASS／FAIL）とその理由、pixels_evaluated／除外件数、残るリスクの測定結果）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md v1.4・audit_bundle.py・v4_4_1_solver.py・test_unit_solver.py・gate2_harness_r2.py・GATE1-SEAL-MANIFEST-R2.md・ARCHIVE-50-ITEMS.md・本番評価設定ファイル 4件・cf-0333 の done.txt・dev_validation_r2.json・cf-0332 の done.txt・cf-0334 の done.txt は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
