# BRIEF — cf-0338 Gate 1 改訂（B1 修正＋幾何・所有権・テスト・封印）

- 親項目：FOLLOWUPS cf-0338（READY。depends_on cf-0336、cf-0337。両方とも着地済み）。
- 発火条件：cf-0336（冷たい読み、FAIL／B1）と cf-0337（幾何診断、DIAGNOSIS COMPLETE）が着地済みであること。PC の idle は生読取で確認すること（重い計算ではないが、発射ゲートの記録のため）。
- 図書館から拾ったもの：cf-0336 の冷たい読み（B1：chief Newton 解法が画素非依存）と cf-0337 の幾何診断（horizon／annulus／所有権）が規定の入力。図書館の目録に Gate 1 改訂の代替資料は無い。

## なぜ Gate 1 改訂が要るか

- Gate 2 再実行（cf-0335）は FAIL（0/3,123画素、e_a／e_d′／E は未評価）。
- cf-0336 の冷たい読みは COLD-READ VERDICT: FAIL。記録された FAIL は機械的には整合するが、本番評価自体が無効。B1：chief Newton の residual()（v4_4_1_solver.py 542-554行）は画素中心 q を含まない。q は Newton seed としてのみ入る。すべてのシードが同じ固定根に収束する。127件の Q 行すべてが同じ q_chief を共有（~1e-15）。固定 q は画素 (1019,755) にあり、本番 32 px 格子に含まれない。
- cf-0337 の幾何診断は STATUS: DIAGNOSIS COMPLETE。3つのブロッカーはすべて幾何的だが、独立したソルバーのバグではない。
  - フットプリント切断は κ=−5 クレスト放物面の接線 horizon（chief-ray horizon r=639.760 px、17.548°）。可視水面キャップ半径 0.632456 m。1.28 m パッチ縁は horizon より 0.045 px 内側。無限パッチでも同じ horizon で切れる。静的な camera_footprint_check（1.035 m × 0.759 m「余裕で収まる」）は平面・ピンホール近似で誤り。
  - Newton 環状部 r=229..641 px は cf-0332 の bilinear 曲率原因ではない（v1.4 で修正済み。解析 J=145.5 vs bilinear |J|=1.014）。第2のブロッカー：chief 残差が固定瞳孔点 U=C を使い q_p を含まないことによるもの。根は中心 glitter 点（dev 再構成：4.304 mm、-0.376 mm）。
  - q 所有権は固定点選択規則であり、カバレッジ定義ではない。q_chief は（区分的に）定数：dev 649 サンプルで1つの根、q_chief=(-8.709,-0.761) px（std 3e-10 px）。定数写像は最大で1つの固定画素しか持たない。dev の固定画素は (1015,751) で、32 px 格子に含まれない（最近傍 (1024,751)、9.21 px 離れている）。126/126 の中心画素が chief_q_outside_pixel。
  - 注：cf-0336 の固定画素 (1019,755) と cf-0337 の固定画素 (1015,751) は数 px 違う。cf-0337 は dev 位相を文書の式から導出しており、ハーネスの dev シード系列と同一ではないため。構造（1つの根、定数 q_chief、最大1つの固定画素、格子はそれを含まない）は一致している。テストは構造（固定点の疎性）を検証し、特定の画素座標に依存しないこと。
- 対処：cf-0335 の再実行はしない。許容差を緩めない。反復回数を増やすことや許容差を広げることは許された修正ではない。Gate 1 改訂で chief 解法・幾何・所有権を直し、新しい封印（R3）を作る。

## 規定の入力（PC 上で実在・SHA 一致を確認済み）

| ファイル | PC パス | SHA256（接頭辞） |
| --- | --- | --- |
| SPEC-CLEAN.md v1.4 | `D:\yohey2026\dsh\muse\caustics-filter\SPEC-CLEAN.md` | `3807EFD5…`（470行） |
| audit_bundle.py | `D:\yohey2026\dsh\muse\caustics-filter\audit_bundle.py` | `2EE19AC1…`（1,024行） |
| v4_4_1_solver.py | `D:\yohey2026\dsh\muse\caustics-filter\dev-probe\v4_4_1_solver.py` | `CE030B3C…`（2,785行） |
| test_unit_solver.py | `D:\yohey2026\dsh\muse\caustics-filter\dev-probe\test_unit_solver.py` | `D49A4528…`（1,884行） |
| gate2_harness_r2.py | `D:\yohey2026\dsh\muse\caustics-filter\offline\out\cf0333-gate1-rev\gate2_harness_r2.py` | `AA517B31…`（2,252行） |
| GATE1-SEAL-MANIFEST-R2.md | `D:\yohey2026\dsh\muse\caustics-filter\GATE1-SEAL-MANIFEST-R2.md` | `C697E961…` |
| cf-0336 done.txt | `D:\yohey2026\dsh\muse\caustics-filter\offline\out\cf0336-gate2-r2-cold\done.txt` | `EA829624…`（23,418 B、406行） |
| cf-0337 done.txt | `D:\yohey2026\dsh\muse\caustics-filter\offline\out\cf0337-geometry-diag\done.txt` | `B14A7160…`（35,755 B、649行） |
| cf-0337 repro（9件） | `D:\yohey2026\dsh\muse\caustics-filter\offline\out\cf0337-geometry-diag\repro_*.py／*.json` | done.txt §5 の SHA 一覧どおり |

## cf-0338 の作業（優先順位順、cf-0337 §4 の P0〜P4＋cf-0336 の B1／B6）

### P0. 幾何／評価ドメイン／静的チェック（フットプリント外れに対応）
1. 意図したドメインを決める。κ=−5、h_a=1.0 m、点太陽のもとで、2048×1503 の全クロップは覆えない。可視キャップは半径 0.632456 m、specular 像は中心の数 px のみ。既定は (i) 評価画素リストを可視キャップと照らされた caustic に制限すること。物理設定（κ、h_a、PRESET）は変えない。決定と理由を SPEC に記録すること。
2. (ii) 幾何／照明を変える形（h_a を上げる、|κ| を下げる、パッチを広げる／移す、有限の太陽円盤や拡散 BRDF をモデル化する）は、(i) が実施不能と分かった場合の代替案として記録だけし、実装しない。(ii) は物理設定の変更であり、部屋の判断が要る。
3. production-patches.json の camera_footprint_check を曲面計算に置き換える。v_f（f ではない）を使い、chief-ray の水面交点を求め、horizon／キャップを報告する：r_horizon = 0.632456 m（639.760 px）、パッチ縁 = 639.715 px（horizon より 0.045 px 内側）、radial margin = 7.544 mm、全クロップの角の角度 = 32.12° vs horizon 17.55°。「1.035 m × 0.759 m の全クロップが 0.123／0.260 m の余裕で収まる」という主張は削除する。平面・ピンホール-at-f の artifact である。

### P1. 所有権／カバレッジ定義（chief_q_outside_pixel に対応）
1. q_chief-in-pixel を妥当性ゲートではなく診断にする。画素は、意図したドメイン内にあり、その開口フットプリントに水面／照明の交点がある場合に有効とする。4つの瞳孔サブ光線は構成上所有する。q_chief が外にある場合は chief_q_outside_pixel として記録するが、その理由だけで画素を落とさない。
2. 契約が chief specular サンプルをなお要求する場合は、照らされた caustic の内部でのみ適用する。全フットプリントに要求しない。固定点集合（最大で K 画素）をカバレッジ集合として使わない。
3. 開口フットプリントが有効だが q_chief が外にある画素が評価されるテストを追加する（現在の規則の固定点の疎性を文書化する）。

### P2. chief 根／シーディング／測定モデル（chief_root_not_converged に対応。chief_q_outside_pixel を減らす）
1. B1 の直し：chief 解法を画素依存にする。残差に q を含めるか、q-U 光線に沿って解く形にする（cf-0336 §7.1 の residual() 542-554行が直す対象。q は seed としてだけでなく制約として入ること）。
2. caustic 画素では specular 根で seed し、q_chief を検証する。caustic の外の画素では固定 U の根を試みない。
3. blur 測定に画素局所の chief サンプルが要る場合は、backproject した chief 水面点をサンプルとして使い、4つの瞳孔サブ光線をそれに対して解く（または画素依存の反射光線方程式を明記する）。固定 U の残差がすべての source 画素の近くに根を出すことを期待しない。
4. 解析セル内モデルと C1 Hermite facet は残す。annulus では問題ではない（J=145.5、~1 ではない）。

### P3. horizon／grazing ガード（r~641 の chief_root_not_converged と no_chief_backprojection に対応）
1. 接線／判別式ガードを追加する。chief-ray の判別式が <=0 の場合、または光線が fold の grazing 余裕内にある場合は、その画素を horizon／no-water として分類し、Newton を実行しない。2つの交点は r=639.760 px で合流する。その先に物理的な根はない。
2. grazing 帯で収束を強制するために escape_factor や grace を広げない。外挿根を作ることになる。

### P4. SPEC／マニフェスト／テスト／再封印（全クラスに対応。検証）
1. SPEC を v1.5 へ更新する。§1.3／§1.4／§5.2 に horizon／キャップ定義、評価ドメイン定義、所有権定義、幾何フットプリント・照明・所有権の区別を書く。P0 のドメイン決定と理由、P1 の所有権定義、P2 の画素依存 chief 解法、P3 の horizon ガードを明記する。15行の来歴表を更新する。
2. テスト T9〜 を追加する：horizon 半径 639.760 px、キャップ／パッチ幾何と 0.045 px の縁、0.36 mm 摂動 bound のもとでのフットプリント集合の P0／P1／P2 同一性、q_chief の固定点の疎性、specular 像の広がり、静的チェックと曲面計算の一致。B6：T4 が単一の固定 q 画素で通らないようにする（11×11 ブロックの画素がすべて独立した根を持つことを要求する等）。T6 は合成 q ではなくソルバーの根を使う。
3. 新しい封印（R3）を作成する。GATE1-SEAL-MANIFEST-R3.md を作り、SPEC v1.5、audit_bundle.py、ソルバー、テスト、ハーネス、ARCHIVE-50-ITEMS.md、本番評価設定ファイル（変更があれば新しい SHA、変更がなければ従来の SHA）の SHA256 と行数を固定する。
4. R5：production_result_cache.json を production/results/ の外に書かない（除去またはゲート）。R7：マニフェスト §11.2 のハーネス SHA 接頭辞 AF6B73E5… を AA517B31… に訂正する（ファイルを直すのではなくマニフェストを訂正する）。R6：レポートの系統ラベル（cf-0331／cf-0333）を直す（cosmetic）。

## 絶対規則

1. 本番テスト（3）・（b2）・（d′）や本番水面実現値は実行しない。開発データ（dev seed 20261207）のみ。
2. 凍結契約は変えない：許容差 0.5 px／5%、E = e_a + e_b2 + e_d′ ≤ 1.0、E の式。MAX_ITER、EPS_G／EPS_STEP、escape_factor、grace、damping の変更は修正にならない。cf-0335 の再実行はしない。
3. 本番評価設定ファイル 4件（PRESET-main.json、production-patches.json、evaluation-pixels.json、production-seeds.json）を変更する場合は、新しい Gate 1 封印（R3）で SHA を固定し、変更理由を SPEC に記録すること。変更しないファイルは SHA 不変を確認すること。
4. 冷たい読みは別ジョブで回す。入れ子で起動しないこと。このジョブの中で冷たい読みを起動しないこと。
5. 報告ファイルへの書き込みは追記のみ。全文書き換えは禁止。
6. このジョブの完了後、新しい封印（R3）の冷たい読みと Gate 2 再実行は発火しない。ブレーカー数えが 3件目で帯（3〜5回）に入っており、判定型の発注は相談→計画引き直しを経るまでロックされている。cf-0338 の closeout は、冷たい読みを READY として登録するだけにする。相談の段は部屋・メインの仕事。

## 成果物・発注形

- 作業場所：PC offline スタック `D:\yohey2026\dsh\muse\caustics-filter\offline`。成果物は PC offline/out/cf0338-gate1-rev/（done.txt（SHA256 一覧）、GATE1-SEAL-MANIFEST-R3.md、更新された SPEC v1.5、ソルバー、テスト、ハーネス、監査ログ）。
- ジョブ名：cf-0338-gate1-rev。モデル：opencode-go/deepseek-v4.1-flash。EXPECT_MIN=90。
- 入力は待たない。ブロッカーは記録して最後まで走る。再発注はしない。
- 完了の印：PC offline/out/cf0338-gate1-rev/done.txt。内容：P0〜P4 の実施結果（各項目の変更点と SHA）、新しい封印 R3 の内容、SPEC v1.5 の変更点、テスト T9〜 の結果（既存 59件も含む全件数）、監査結果（AUDIT: PASS／FAIL）、開発検証の再現結果、残るリスク。
