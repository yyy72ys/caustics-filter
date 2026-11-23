# BRIEF — 床ライン Step 1 診断をノート PC で回す段取り

- 経緯：cf-0247（床ライン前提見直し）の Step 1 診断は PC の idle ゲート（>1800 秒）待ちだった。本人決定（2026-11-23 21:16）「床の診断をノートで回す段取りを作る」。診断の中身（(a) セルあたり点数 (b) NaN 穴の連結成分 (c) 集計セル 4mm/10mm 感度）は BRIEF-BED-PREMISE-REVISION.md の Step 1 のまま変えない。変えるのは計算場所だけ。
- あわせて、これは「重い計算のノート振り分け実測」の1本目（壁時間を numbers に記録する）。

## 置き場

- ノート PC（DESKTOP-GN1P467、i7-8550U、16 GB、D: 空き約 650 GB）：作業場 `D:\mutaro-work\caustics-bed-diag\`（inputs\ と out\）。
- スクリプト正本：`~/workspace/caustics-filter/bed-diag-laptop/diag_bed_v2.py`（自己完結。PC 原本 prep_v4_2_10.py / run_bed_sec6_v2.py の中核を verbatim コピーし、同一性は Gate A / Gate C で機械照合する）。

## 入力（PC → VM → ノート、2ホップとも scp -O、各ファイル SHA256 照合）

- 点群：Run1_Post.pts (215,478,752 B) / Run2_Post.pts (220,961,560 B) / Run3_Post.pts (214,101,962 B)。PC の置き場は `data\dem-alt\`。
- ラスタ：raster-run1-post.npy (46,933,808 B、out\v4-2-10) / raster-run2-post.npy (43,976,664 B) / raster-run3-post.npy (43,757,088 B、ともに out\bed-sec6-v2)。
- フレーム：prep-manifest.json（Run1 のフレームと原点）/ frame-run2.json / frame-run3.json。
- 照合参照：numbers-V2.json（Gate C 用。VM の delivery/bed-sec6/ 正本から）。
- ハッシュの正本は diag_bed_v2.py の EXPECTED_SHA（PC 実測値）。スクリプトは開始時に全入力の SHA256 を再計算し、1つでも合わなければ計算に入らず止まる。

## 環境（ノート側、2026-11-23 実測・整備済み）

- Python（numpy 2.1.1 既存）に scipy 1.15.3 と pandas 2.3.3 を pip で追加（無償）。pandas の read_csv float32 は V2 の parse_pts と同一経路。

## 診断の門（機械照合、人の注意に依存しない）

- Gate A：点群を数え直した占有セル（count>0）が、保存ラスタの有限セルと全セル一致すること（フレーム・ビニングのコピーが実データで同一である証明）。不一致なら (a)(b) を信用しない。
- Gate C：集計セル 2 mm（f=1）の slide 再計算が numbers-V2.json の候補数 8,458 とプール中央値 0.30701952 を再現すること（slide コピーの証明）。これが通って初めて f=2 / f=5 の感度数値を読む。

## 発射と見張り

- 発射：lap-run から WMI Win32_Process.Create でデタッチ（SSH セッションの子にしない）。コマンドは `python D:\mutaro-work\caustics-bed-diag\diag_bed_v2.py`、進捗は out\progress.log、完了は out\done.txt。
- 確認：新しい lap-run セッションから「プロセス生存＋progress.log 前進」を2回見る。成果物（numbers / REPORT）は out\ に export-then-check で書かれる。
- 戻し：完了後、out\ の numbers-V2-DIAG.json と REPORT-V2-DIAG.md を VM の `delivery/bed-sec6/` へ回収し、SHA256 を照合してから読む。

## この後の段取り（Step 2 以降は従来どおり）

- 診断が着地したら、前提候補 A〜E を診断結果で1つに絞る検討を本人へ（BRIEF-BED-PREMISE-REVISION.md Step 2）。診断だけで前提は決めない。
