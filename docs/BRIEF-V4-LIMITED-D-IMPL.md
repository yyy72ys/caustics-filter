# BRIEF-V4-LIMITED-D-IMPL — 限定条件 V4 の輸送側見直し（D）段 1：D1・D6 の測定

Status: BRIEF (2026-11-23). Owner: cf-0242. Decision: user 2026-11-23 15:26 — 直し方は D（輸送側の根本見直し）。
Plan: `BRIEF-V4-LIMITED-D-PLAN.md`（段取り書）。このブリーフは段 1（D1・D6）の測定のみを発注する。段 2・段 3 は段 1 の結果を見てから発注する。

## 1. 目的

P6 の超過（frame 191 decoded smooth/x 64.2292 vs bar 63.6896、超過 +0.5396）の原因を、輸送側の変更に入る前に切り分ける。frame 191 だけが FAIL する理由と、P6 の物差し・bar の定義の正しさを、測定で示す。

## 2. 前提（読むべき実物）

- 再レンダーの最終報告書：`delivery/v4-limited-rerender/REPORT-V4-LIMITED-RERENDER-01.md`（23,661 B、SHA256 `7b4ec112…`）。§6（P6）と §6b（切り分け）を読むこと。
- numbers JSON：`delivery/v4-limited-rerender/numbers-v4-limited-rerender-01.json`（430,079 B、SHA256 `340efc43…`）。`p6_gline` を読むこと。
- 限定条件 V4 の定義ブリーフ：`BRIEF-V4-LIMITED-COMPLETION.md`（P6 の定義は §4）。
- 段取り書：`BRIEF-V4-LIMITED-D-PLAN.md`（§1〜§4 を読むこと）。

## 3. 測定 D1：frame 191 の特殊性の切り分け

- 全 192 フレームの decoded smooth/x を時系列で並べる。source PNG と decoded の両方で測る。
- 示すこと：(a) frame 191 が外れ値か、連続的な変動の頂点か。(b) frame 191 の前後（180〜191）の smooth/x の推移。(c) P1 のシーム残差（t=8 s vs t=0 s）との関係（frame 191 は t=7.958 s、最後のフレーム）。
- 物差し：Hann 窓なし生 FFT＋ウェッジマスク＋depth = 1000·RMS/mean。使う前に参照値（写真の smooth/x 63.6896）で再導出してから使うこと（全局ルール：検証手順は使う前に参照値で再導出する）。
- 測定は PC の offline スタックで行う。既存の `.py` は変更しない（P4 整合性）。新しいファイルはジョブ自身の runner と `out/` 配下に限る。

## 4. 測定 D6：P6 の物差し・bar の定義の再検証

- 示すこと：(a) bar が「写真の smooth/x 最大値（63.6896）」という 1 枚の静止画の値であることの妥当性。写真は 1 枚の静止画で、動画の全 192 フレームがその 1 枚の最大値を下回らなければならないという規則が、物理的に正しいかどうか。(b) decoded と source PNG のどちらで測るべきか（現行は decoded。decoded は source より低く出る：frame 191 で 64.2292 vs 66.2154）。(c) 写真の smooth/x と bark/x の値（63.6896／47.4095）が、写真の他の窓でも再現されるかどうか（窓の選び方の頑健性）。
- **物差し・bar の変更は行わない。** 検証のみ。変更が必要だという結論が出た場合は、その根拠を報告書に記録し、本人の判断を仰ぐ。

## 5. 成果物

- 報告書：`delivery/v4-limited-d1d6/REPORT-V4-LIMITED-D1D6.md`（D1・D6 の測定結果と結論を記録する）。
- numbers JSON：`delivery/v4-limited-d1d6/numbers-v4-limited-d1d6.json`（全 192 フレームの decoded／source smooth/x の時系列、D6 の検証数値）。
- checkpoint：`delivery/v4-limited-d1d6/checkpoint.json`（測定の再現に必要なパラメータとハッシュ）。

## 6. 合格条件（この測定ジョブのもの）

- D1 の (a)(b)(c) が数値で示されていること。
- D6 の (a)(b)(c) が数値で示されていること。
- 物差しは参照値で再導出した手順で使われていること。
- 既存の `.py` は変更されていないこと（P4 整合性）。
- 報告書に全数値が記録されていること。

## 7. 段 1 の結果の扱い

- 段 1 の結果は、段 2・段 3 へ進む前に本人へ報告する。特に D1 で「frame 191 の超過が波の自然な時間変動である」ことが示された場合、D の先に進む前に本人の判断を仰ぐ。
- 段 1 の測定で P6 の超過の原因が輸送側にないことが示された場合、D の段 2・段 3 は発注しない。

## 8. 実施の条件

- 実施は PC の offline スタック（dsh 経由）。モデルは `opencode-go/deepseek-v4.1-flash`。
- 監視は見積もり方式（初回チェックは予想所要時間＋少し、60 分は上限）。
- 本人がメイン PC を操作中の場合は発射しない（割り込ませないため）。発射前に PC のアイドル状態を確認すること。
