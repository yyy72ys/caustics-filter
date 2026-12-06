# BRIEF — cf-0275-r20-1-ext gen2（公式検証の再実施）

- 親項目：FOLLOWUPS cf-0275（RUNNING のまま）。gen1 は条件付き PASS（下記）で閉じていない。
- 発火条件：PC の idle が生読取で 1800 秒超、かつコミット率 85% 以下。pc-idle.json が 07:37:16 以降凍結中のため、凍結値を根拠にしないこと。生読取の方法が確立するまで発火しない。

## なぜ gen2 が要るか（gen1 の限界）

- gen1（job cf-0275-r20-1-ext、pid 25456、exit 0、終了 2026-12-06 08:32:11 JST、所要 3277秒）は、再構成した T-01..T-18 で 18/18 PASS（numbers 5960188e…、summary passed 18/18、verdict PASS）。期待値は事前凍結（EXPECTED.json ff6cfdc8…）で、合格線の事後変更なし。独立実装＋独立参照コードとの一致も確認済み。
- ただし gen1 は**公式の検証ではない**。作業者は 07:47:41 に規定の入力が無いと記録し、再構成へ進んだ。規定の入力（公式テストリスト、cf-0268 設計メモ、cf-0268 se_repro.py、REPORT-SE-REPRO）は、救済転送（07:58–08:03）で PC のミラーパスへ届いていたが、作業者は走行開始（08:17）までに再確認しなかった。
- gen1 の成果物は副産物として有効（再構成スイートの 18/18 PASS、ブロック推定量の緊張の記録 §6）。delivery/r20-1-ext/ へ引き取り済み（done.txt の SHA 一覧と全件照合済み）。gen2 はこれを上書きせず、別ディレクトリ offline/out/r20-1-ext-gen2/ へ出す。

## 規定の入力（PC 上で実在確認済み、2026-12-06 09:0x）

| ファイル | PC パス | SHA256 |
| --- | --- | --- |
| 公式テストリスト T-01..T-18 | `D:\yohey2026\dsh\muse\caustics-filter\DESIGN-V4-1-15-R20-1-TEST-LIST.md` | `46B4B14E6F499BC4ABC41EFD1763ADE43BAD2F863139BB7D0E0471C2915127AD` |
| cf-0268 設計メモ | `D:\yohey2026\dsh\muse\caustics-filter\cf0268-se-repro\DESIGN-SE-REPRO-20261126.md` | `18CD8A1AADC8AA0D7BFAF805BA568FF237BC73EF1EF7669ECE18214CF94688A4` |
| cf-0268 se_repro.py | `D:\yohey2026\dsh\muse\caustics-filter\cf0268-se-repro\se_repro.py` | `B85BE3A5451245FC6541C282DDE535B7E5704BD3D5D0A98F92DB6D403378C566` |
| REPORT-SE-REPRO | `D:\yohey2026\dsh\muse\caustics-filter\cf0268-se-repro\REPORT-SE-REPRO-20261126.md` | `EC53ECE169AFCFC8155D74D13646859F50841C785D984EBDE626C1199A7B0927` |
| R20 草案 | `D:\yohey2026\dsh\muse\caustics-filter\DESIGN-V4-1-15-R20-DRAFT-WORK.md` | `ECA2A84C8A1F321905BE8F16E7D2326638447F642E982AA7082B518C4DE45778` |

## gen2 の作業

1. 上の5件を SHA 照合で確認する。1件でも読めない／SHA が合わない場合は**その場で止まり、BLOCKED として報告する。再構成はしない**（gen1 と同じ迂回は禁止）。
2. 公式テストリスト T-01..T-18 をそのまま使う。gen1 の再構成リスト（TEST-LIST-RECONSTRUCTED.md、e26a0fbb…）と公式リストを突き合わせ、差分があれば記録し、公式リストを正とする。
3. cf-0268 の se_repro.py（基底形）と gen1 の候補実装（PC offline/out/r20-1-ext/work/se_repro.py、SHA 382a20f9…）を、手順・数値の両面で直接比較する。基底形の数値が取れる箇所は数値で比較し、取れない箇所はその旨を記録する。
4. 公式 T-01..T-18 を実行し、事前固定の期待値・許容差に対する合否を出す。合格線は走行後に動かさない。
5. gen1 の副産物（ブロック推定量の緊張 §6）は、gen2 の報告にも引き継いで記録する（仕様側の所見として）。

## 成果物・発注形

- 作業場所：PC offline スタック `D:\yohey2026\dsh\muse\caustics-filter\offline`。成果物は PC offline/out/r20-1-ext-gen2/（REPORT・numbers JSON・checkpoint.json・progress.log・done.txt（SHA256 一覧））。
- ジョブ名：cf-0275-r20-1-ext-gen2。モデル：opencode-go/deepseek-v4.1-flash。EXPECT_MIN=60。
- 入力は待たない。ブロッカーは記録して最後まで走る。再発注はしない。
- 図書館から拾ったもの：LIBRARY.md L2-3 の cf-0268 SE 再現の型（独立実装＋事前固定＋境界テスト）。今回はその型の本家（cf-0268 自身）を使う。
