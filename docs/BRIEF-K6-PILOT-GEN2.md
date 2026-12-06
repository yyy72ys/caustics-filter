# BRIEF — cf-0295-k6-pilot gen2（R9 K6 パイロットの正式実施）

- 親項目：FOLLOWUPS cf-0295（RUNNING のまま。Stage 2 も走行中）。gen1 は NO-GO（プロキシ測定のみ）で閉じていない。
- 発火条件：PC の idle が生読取で 1800 秒超、かつコミット率 85% 以下。pc-idle.json が 07:37:16 以降凍結中のため、凍結値を根拠にしないこと。

## なぜ gen2 が要るか（gen1 の限界）

- gen1（job cf-0295-k6-pilot、pid 1140、exit 0、終了 2026-12-06 08:47:53 JST、所要 3820秒）は、R9 の定義書類が PC に無かったため、v19 生産パスでの 96フレームのプロキシ測定に留まった。判定は **NO-GO**。
- プロキシ測定の数値（副産物として有効）：p50 13.68 s/フレームで 17,280フレームの投影は 65.8 h（4 h ゲートの 16.4倍）、平均 19.40 s/フレームで 93.2 h。最速フレームでも 46.4 h。ピーク RSS は約 1.0 GB（10% 余裕で 1.123 GB）。開始時空き RAM は 0.958 GB で、厳密な読みでは RSS ゲートも FAIL、総容量 15.92 GB の読みでは PASS。R9 の M=64 実装が p50 で 16.4倍以上の高速化を出せば 4 h ゲートは通るが、それは未測定の設計主張。
- gen1 成果物は delivery/cf0295-k6-pilot/ へ引き取り済み（done.txt の SHA 一覧と全件照合済み、REPORT aa311d1c…、numbers 16a4bb5e…、raw-manifest に 96フレーム記載。raw/ の PNG 96枚は PC 側に残し、マニフェストで管理）。

## 規定の入力（PC 上で実在・SHA 一致を確認済み、2026-12-06 09:1x）

| ファイル | PC パス | SHA256 |
| --- | --- | --- |
| R9 草案 | `D:\yohey2026\dsh\muse\caustics-filter\DESIGN-OMEGA-UNQUANT-EXPERIMENT-R9-DRAFT-WORK.md` | `CE7F0ACD0E807D5B248EF3A8E26DA6814212331C776E5A86129B5B608C8F026C` |
| R9 再調査計画 | `D:\yohey2026\dsh\muse\caustics-filter\R9-REINVESTIGATION-PLAN.md` | `21696D5C8937A16B1297FFF5C6FCB022C6193E4297EB7930BDC27F5B905F89A4` |
| COND2 調査報告書 | `D:\yohey2026\dsh\muse\caustics-filter\cf0295-cond2\COND2-INVESTIGATION-REPORT.md` | `0E515E9C41456135617377FAA2A0636CA2F21D547DDD4B0BD46335C381042B56` |

## gen2 の作業

1. 上の3件を SHA 照合で確認する。1件でも読めない／SHA が合わない場合は**その場で止まり、BLOCKED として報告する。プロキシ測定への迂回はしない**（gen1 と同じ迂回は禁止）。
2. R9 草案 §7 の定義どおりにパイロットを実施する：seed 1 の2条件を 32 s で先行実施（2ユニット×768フレーム=1,536フレーム）、wall/フレームとピーク RSS を実測し、外挿総 wall ≤4時間・ピーク RSS が利用可能 RAM 以内がゲート（外挿は ×17,280 フレーム）。逐次実行のみ。パイロットなしに本走を走らせない。本走はこのジョブでは実行しない。
3. ピーク RSS の式と RAM 閾値（開始時空き RAM か総容量か）は草案の定義を使う。草案に定義が無ければ、その旨を記録し、両方の読みを併記する（gen1 §3.3 の形）。
4. 測定はできるだけ静かな機械で実施する（gen1 は他ジョブとの競合でフレーム時間が 10 s→16 s へ膨らんだ）。

## 成果物・発注形

- 作業場所：PC offline スタック `D:\yohey2026\dsh\muse\caustics-filter\offline`。成果物は PC offline/out/cf0295-k6-pilot-gen2/（REPORT・numbers JSON・checkpoint.json・progress.log・done.txt（SHA256 一覧））。
- ジョブ名：cf-0295-k6-pilot-gen2。モデル：opencode-go/deepseek-v4.1-flash。EXPECT_MIN=60。
- 入力は待たない。ブロッカーは記録して最後まで走る。再発注はしない。
- 図書館から拾ったもの：なし（R9 草案・COND2・再調査計画の3件が規定の入力。図書館の目録に R9 の代替資料は無い）。
