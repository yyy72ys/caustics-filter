# BRIEF — cf-0342：Gate 1 改訂 R3 の冷たい読み

- ジョブ名：`cf-0342-r3-cold`
- モデル：`opencode-go/deepseek-v4.1-flash`
- 作業場所（PC）：`D:\yohey2026\dsh\muse\caustics-filter`（成果物は `offline/out/cf0342-r3-cold/`）
- 発注元：波の部屋（cf-0342）。軽い読み取りジョブ（重い計算なし）。
- 図書館から拾ったもの：なし（目録を Gate 1／cold read／封印で引いたが該当なし）。

## 1. 対象と目的

- 対象は Gate 1 改訂 R3 の封印：`offline/out/cf0338-gate1-rev/sealed/GATE1-SEAL-MANIFEST-R3.md`（187行、SHA256 54D3BC373DA30F45689364451199CB891508B740CA90C5B62050A604DC11E964）と、封印された6件＋本番設定3件。
- 目的：cf-0338 の「Gate 1 revision R3 complete for review」が、封印の主張どおりに正しいかを、成果物だけを読んで冷たく判定する。cf-0338 を作ったセッションの文脈を持たない前提で読むこと。
- 冷たい読みは別ジョブで回す。入れ子で dsh を起動しないこと。

## 2. 判定の軸（B1 が本当に直っているか）

冷たい読みの中心は、cf-0336 で指摘された B1（chief Newton が画素非依存）と、cf-0337 のフットプリント切断が、R3 で実際に直っているかである。

1. **封印の照合**：マニフェストの10行（SPEC-CLEAN.md v1.5、audit_bundle.py、v4_4_1_solver.py、test_unit_solver.py、gate2_harness_r3.py、ARCHIVE-50-ITEMS.md、PRESET-main.json、evaluation-pixels.json、production-seeds.json、production-patches.json）について、SHA256 と行数を実物で再計算し、1件でも不一致があれば FAIL。
2. **B1 修正の実在**：`sensor_residual(frame, cam, x, y, u_t, u_s, q_t, q_s)` が画素中心 q を引数に持ち、`forward_to_sensor(S,U) - q` の形であることをソースで確認する。`newton_solve_pixel` が画素依存の chief 残差を使うこと。4瞳孔サブ光線が chief_local から ±12セル内で解かれる順路であること。固定 U=(0,0) の specular 診断（`q_chief`）が有効性ゲートでなく記録専用であること。
3. **半画素規約**：corner_q が `[u−c_x, u+1−c_x]·pitch`、中心が `(u+0.5−c_x)·pitch` で、+0.5 の二重加算が無いこと。
4. **horizon ガード**：`pixel_cap_status` が outside_visible_cap／horizon_grazing／no_illumination を Newton 前に返すこと。escape_factor／grace／MAX_ITER／EPS／damping が広げられていないこと。
5. **テストの網羅（B12）**：T9〜T17 が horizon／キャップ／フットプリント同一性／q_chief 疎性／specular 広がり／静的チェック／照明画素評価／chief 残差の画素依存性／ガードを網羅しているか、テスト名と中身で確認する。T4 が単一固定 q 画素で通らない形か、T6 がソルバーの根を使う形かも確認する。開発検証の E の計算（e_a・e_b2・e_d′ の合計）が `dev_validation_r3.json` から再計算できるか確認する（E=0.6732263992806962 が主張値）。
6. **監査と開発検証**：`audit_r3.log`（AUDIT: PASS、C1〜C4）と `unit_tests_r3.log`（68件 OK）を読み、監査の C2/C3 が実バンドルで回っているか確認する。開発検証 127 checks の内容を読み、E の内訳が本番 E ではなく開発値であることが明記されているか確認する。
7. **本番設定の不変性**：PRESET-main.json・evaluation-pixels.json・production-seeds.json が封印どおりで、production-patches.json の変更が camera_footprint_check の曲面化のみであること。

## 3. 禁止事項

- 封印されたファイル（sealed/ 配下と production/ の本番設定）を編集しない。読むだけ。
- Gate 2 の再実行はしない。本番評価はしない。許容差を緩めない。
- 判定は PASS／FAIL の二値で出し、根拠をファイル名・行数・SHA・数値で書く。曖昧な「ほぼ正しい」は FAIL 側に倒す。

## 4. 成果物

- PC 側 `offline/out/cf0342-r3-cold/`：`COLD-READ-R3.md`（判定・根拠・指摘一覧）、`done.txt`（STATUS: COLD-READ PASS または FAIL、封印照合結果、判定根拠）。
- 報告ファイルへの書き込みは追記のみ（ファイル全体の書き換え禁止）。

## 5. 発注形

```
CHAT_ID=0d14cce2-0301-4f87-aa7a-e90ed2700d80 EXPECT_MIN=30 ~/workspace/bin/pc-dsh-detached "<task text>" "D:\yohey2026\dsh\muse\caustics-filter" cf-0342-r3-cold
```

- task text には本ブリーフ名・モデル名・ジョブ名・§2 の判定軸を明記する。ブリーフは発注前に PC へ転送し SHA 照合する。
- 発注と同ターンに LEDGER 登録（pc-dsh-detached が行う）と FOLLOWUPS cf-0342 の RUNNING 化を行う。
- バックストップ：軽いジョブのため、発注時に runonce のバックストップを置く（発注から約60分後）。
