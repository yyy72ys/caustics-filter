# BRIEF-CF0336-GATE2-R2-COLD：Gate 2 再実行（cf-0335）の冷たい読み

- 作成：2026-12-07（cf-0336）
- 根拠：Gate 2 再実行（cf-0335）は FAIL で着地（0/3,123画素、e_a／e_d′／E は未評価）。冷たい読み（別ジョブ）で実行を検証する。cf-0331（Gate 2）の冷たい読み（cf-0334）が PASS で着地した型と同じ。
- 図書館から拾ったもの：目録の「外部チェック＝dsh 新規セッションの冷たい読み（型）」（CATALOG.md L319–324）。**このジョブは別ジョブ（pc-dsh-detached）として発注する**。PROTOCOL v4.94 どおり、入れ子にしない。**入れ子で dsh を起動しないこと**（cf-0321／cf-0323 の実例：入れ子は MISSING_CREDENTIAL／EPERM で死ぬ）。このジョブ自体が外側のセッションであり、ファイルを読み、スクリプトを実行するだけである。

## 目的

Gate 2 再実行（cf-0335）の実行と記録された FAIL が正しいかを、冷たい読みで検証する。問うこと：「cf-0335 の FAIL は、封印されたソルバー／設定での本番評価の正しい結果か？　それとも実行の誤りか？」

## やること

1. **封印を確認する**。新しい封印マニフェスト GATE1-SEAL-MANIFEST-R2.md の表と、実ファイルの SHA256／行数を照合する。対象は10件：SPEC-CLEAN.md v1.4（SHA 3807EFD5…、470行）、audit_bundle.py（SHA 2EE19AC1…、1024行）、dev-probe/v4_4_1_solver.py（SHA CE030B3C…、2785行）、dev-probe/test_unit_solver.py（SHA D49A4528…、1884行）、gate2_harness_r2.py（SHA AA517B31…、2252行）、ARCHIVE-50-ITEMS.md（SHA 49719A33…、186行）、本番評価設定ファイル 4件（PRESET-main.json 053B254C…、production-patches.json 11BE196C…、evaluation-pixels.json 68AD10EB…、production-seeds.json 2CD1E4DA…、すべて不変）。1バイトでも変われば、封印が破れている。
2. **監査を実行する**。python audit_bundle.py を実行し、AUDIT: PASS になることを確認する。C1（4/4）、C2（0 hits）、C3（21/21・wiring 2/2）、C4（59/59 テスト）を確認する。
3. **開発検証を再現する**。新しいハーネス gate2_harness_r2.py で --dev-validate を実行し、DEV VALIDATION: PASS（36/36 チェック）になることを確認する。開発値（e_a=0.013、e_b2=1.04e-9、e_d′=0.0298、E=0.0429、138画素中 1画素評価）が再現されることを確認する。
4. **結果ファイルを確認する**。production/results/ に 3件の結果ファイルがあること（gate2_results.json 6F5F8E74…／18,961 B、gate2_per_pixel.csv A614CE82…／707,431 B、gate2_report.md 63151BD4…／4,504 B）を確認する。結果ファイルのヘッダにマニフェスト SHA（C697E961…）と UTC/JST 開始・終了（19:17:21 JST／20:04:04 JST）が印字されていることを確認する。
5. **FAIL 判定の正しさを確認する**。gate2_results.json の verdict=FAIL、E=None、e_a=None、e_d′=None、pixels_evaluated_total=0、e_b2=1.04039429155156e-09、d_prime pixels_compared_total=0 を確認する。CSV は 9,369行、すべて grid="prod"、すべて status="excluded"、除外理由の件数（footprint 5,586、chief_root_not_converged 2,630、chief_q_outside 1,147、no_chief_backprojection 6）が done.txt §6 の値と一致することを確認する。
6. **一発の原則を確認する**。本番評価が1回だけ実行されたことを確認する（D:\mutaro-work\dsh-jobs\cf-0335-gate2-r2.out を読む。kill・再実行がないこと）。cf-0334 の冷たい読み N1 の教訓（本番呼び出しを途中で kill して最適化してはいけない）が守られていることを確認する。
7. **アーカイブを確認する**。production/results-archive/cf0331-fail/ に 3件の古い cf-0331 結果があること（gate2_results.json C1D043F2…／20,851 B、gate2_per_pixel.csv 3EBCD137…／682,395 B、gate2_report.md 4DDCBEBE…／4,309 B、バイト同一）を確認する。
8. **残るリスク R1〜R8 を確認する**。done.txt §7 の R1〜R8 が記録されていることを確認する。特に R5（production_result_cache.json が production/results/ の外に書かれている。18,793 B、SHA 484EC100…）と R7（マニフェスト §11.2 のハーネス SHA 接頭辞 AF6B73E5… は §2 と実ファイル AA517B31… と食い違う。ファイルを直すのではなくマニフェストを訂正すること）を確認する。
9. **判定を出す**。判定は **PASS**（Gate 2 再実行の FAIL は正しい。封印されたソルバー／設定での本番評価の正しい結果であり、実行の誤りではない）または **FAIL**（実行の誤りがある。ブロッカーの指摘を列挙する）。

## 守ること

- **読み取り専用**。本番テスト（3）・（b2）・（d′）は実行しないこと。本番水面実現値は生成しないこと。書くのは完了マーカーだけ。
- **本番評価設定ファイル 4件は変更しないこと。** PRESET-main.json、production-patches.json、evaluation-pixels.json、production-seeds.json は、Gate 1 で封印されたものである。
- **許容差（0.5 px／5%／E<=1）と E の配分式（E = e_a + e_b2 + e_d′ ≤ 1.0）は変えないこと。** これらは凍結されている。
- **冷たい読みはこのブリーフに入れない**。cf-0336 が着地した後に、部屋が別ジョブとして発注する。
- **中間報告でターンを終えることを禁止する**。完了の印は `offline\out\cf0336-gate2-r2-cold\done.txt`（内容：封印の確認結果（10件の SHA 照合）、監査の結果（C1〜C4）、開発検証の再現結果（36/36 チェック、e_a／e_b2／e_d′／E）、結果ファイルの SHA256、FAIL 判定の正しさの確認、一発の原則の確認、アーカイブの確認、残るリスク R1〜R8 の確認、判定（PASS／FAIL）とその理由）。

## 実行環境

- 作業場所：`D:\yohey2026\dsh\muse\caustics-filter`（dsh の作業場所。書き込みはこの配下に限る）。
- モデル：`opencode-go/deepseek-v4.1-flash`（pc-dsh-detached の既定）。
- 参照資料の転送：SPEC-CLEAN.md v1.4・audit_bundle.py・v4_4_1_solver.py・test_unit_solver.py・gate2_harness_r2.py・GATE1-SEAL-MANIFEST-R2.md・ARCHIVE-50-ITEMS.md・本番評価設定ファイル 4件・cf-0335 の done.txt・gate2_results.json・gate2_per_pixel.csv・gate2_report.md・cf-0331 のアーカイブ 3件は、発注前に PC へ転送し SHA で確認すること（転送なしで発注するとワーカーは exit 0 のまま STATUS: BLOCKED で終わる）。
