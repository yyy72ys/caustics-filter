# BRIEF — cf-0276 再実施 gen4（設計 (a) 事前固定の下で）

- ジョブ名：`cf-0276-j2b-r20-gen4`
- モデル：`opencode-go/deepseek-v4.1-flash`
- 作業場所（PC）：`D:\yohey2026\dsh\muse\caustics-filter`（成果物は `offline/out/cf0276-j2b-r20-gen4/`。gen3 の `offline/out/cf0276-j2b-r20/` は読み取り専用で上書きしない）
- 発注元：波の部屋（cf-0344）。発射ゲート：メイン PC の idle_sec > 1800（`D:\mutaro-work\pc-idle.json` の生読取で確認）。
- 図書館から拾ったもの：CF0341-DESIGN-FIXATION.md（本再実施の設計の正本）と CF0340-TAIL-DECOMP.md（根拠）。目録の道具は該当なし。

## 1. 根拠と不変条件

- 設計の正本：`CF0341-DESIGN-FIXATION.md`（SHA256 は発注時に読み直して provenance に記録）。gen4 のゲート形はこの文書で発射前に事前固定済み。
- 実施規則の土台：`BRIEF-CONFIRM-R20-J2B-RERUN-CF0276.md`（gen3 ブリーフ）の §2（実現数とシード）・§3（実施規則）・§4（スクリプトの扱い）・§5（段取り）をそのまま使う。本ブリーフは §3 のゲート集約形と記録要件だけを差し替える。
- 線・シード・期待値は gen3 と同一。R=16 固定、検証5シード＋新規11実現、差し替え・追加なし。
- gen3 の FAIL は FAIL のまま。本再実施は新しい実施であり、gen3 の結果を遡及で変えない。

## 2. ゲート形の差し替え（CF0341 の決定）

gen3 の合格条件から次を変更する。

1. 数値ゲートの `spot_all_pass`（16件全シードのスポットPASS必須）を**外す**。
2. 判定ゲートは：アンサンブル (i)（固定第4段、4統計量、SE 規則は gen3 と同一）＋検証5シードの |D_r| ≤ 線＋確認 (ii) 全 PASS＋gen3 で存在した他の数値ゲート項目（`spot_all_pass` を除く全件）。
3. スポットは全シードで計算・記録し（ラダー値、Δ_tail、符号型、r、(a)/(b) の成否。gen3 と同じ形式）、次の tripwire 2件を判定に入れる。どちらかに触れたら全体を FAIL とする。
   - 多数決 tripwire：スポットFAILシードが 9/16 以上。
   - 外れ値 tripwire：いずれかのシードで |Δ_tail| が全線（半分線の2倍）超過。
4. レポート冒頭に、スポットFAIL率と |Δ_tail|／半分線の最大倍率を明記する（tripwire に触れなくても省略しない）。

## 3. 記録要件（CF0340 §4-3）

- ラダー各段（M=1024／1536／2048／full）について、スポット dm2 へのビン別寄与を生成時に記録する。記録先は成果物ディレクトリ内の機械可読ファイル（JSON）とし、実現ごとに残す。npz を PC に残すだけの形にしない。
- 集計スクリプトは tripwire 判定を機械的に行い、判定材料（シード別 Δ_tail・半分線・全線・符号型・r）を numbers JSON に含める。

## 4. スクリプトの扱い

- gen3 の `run_j2b_precheck_r20.py` と集計スクリプトは編集しない。gen4 用の変種を別ファイルで作り（複製＋§2・§3 の変更のみ）、変更箇所の一覧を実行記録に残す。変種の SHA256 を provenance に記録する。
- provenance には本ブリーフ・CF0341-DESIGN-FIXATION.md・根拠草案（DESIGN-V4-1-15-R20-DRAFT-WORK.md、発注時の最新版）の SHA256 を含める。
- 再開ラッパー（シード単位チェックポイント）は gen3 と同じ形。ラッパーの SHA256 も記録する。

## 5. 段取りとコスト

1. パイロット：new01（`8326534251324296906`）を全段で回し、numbers JSON 構造・ビン別記録・tripwire 判定材料・done マーカーの出方と壁時間を確認する。パイロットが通らなければ全量へ進まない。
2. 全量：残り15実現（検証5シード先行、次に new02〜new11）。実現ごとに checkpoint と progress.log を更新する。
3. 集計：16実現で §2 のゲート判定を出す。集計だけの再計算は別スクリプトで行い、生の実現別数値を書き換えない。
4. gen3 の実測コスト：実現壁時間の合計 91,164 秒（約25.3時間）、ラッパー全体で約22.4時間。gen4 も同規模を見込む。長時間ジョブであり、バックストップ連鎖が必須。

## 6. 成果物

- PC 側 `offline/out/cf0276-j2b-r20-gen4/`：numbers JSON、REPORT、progress.log、done.txt、実現別 npz、ビン別寄与 JSON、パイロット報告。
- 完了の判定：成果物＋done マーカーの実在で判定する。ラッパーの exit だけでは完了としない。
- 報告ファイルへの書き込みは追記のみ（ファイル全体の書き換え禁止）。

## 7. 発注形

```
CHAT_ID=0d14cce2-0301-4f87-aa7a-e90ed2700d80 EXPECT_MIN=120 ~/workspace/bin/pc-dsh-detached "<task text>" "D:\yohey2026\dsh\muse\caustics-filter" cf-0276-j2b-r20-gen4
```

- task text には本ブリーフ名・モデル名・ジョブ名・§5 の段取りを明記する。ブリーフと CF0341-DESIGN-FIXATION.md と根拠草案は発注前に PC へ転送し SHA 照合する。
- 発注と同ターンに LEDGER 登録（pc-dsh-detached が行う）と FOLLOWUPS cf-0344 の RUNNING 化を行う。
