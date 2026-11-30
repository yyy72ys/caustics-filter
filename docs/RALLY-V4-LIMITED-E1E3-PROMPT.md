# 限定条件 V4 — 表現ゲート E1–E3 判定プロンプト（Gemini 席）

- 案件: cf-0282（限定条件 V4 の表現ゲート）
- 定義の出典: `BRIEF-V4-LIMITED-COMPLETION.md` §5（表現ゲート — 合格条件）。下記の判定基準は同節の文面どおり。
- 対象: v19 の再描画ピース `delivery/v4-limited-rerender/piece-8s-v19-rerender.mp4` の中間静止画
- 添付画像:
  - 候補静止画: 再描画の `frame-0096.png`（915,083 B、SHA256 97f3c33bde2dc186be6151c961d1bf6ccad7367ccc01c840255aa926f66ae7fc）
  - 基礎写真: `moth-on-bark.jpg`（SHA256 a2cd6a1b409520aa9d557bfe6ab85bb129cf3f0316802491b506eca7a6f399c2）
- 注意: 定義ブリーフ §5 が挙げる候補静止画のハッシュ（41b3c3d58c0340d9…、918,820 B）は v19 原本の frame-0096.png のものである。今回判定する静止画は再描画の frame-0096.png（上記ハッシュ）であり、こちらを判定対象とすること。原本と再描画を取り違えないこと。

## 目的文（プロジェクトの stated aim）

E1 の判定基準に含まれる目的: 「the image makes the viewer ask what it is」——画像が見る者に「これは何だろう」と思わせること。

## 判定基準（BRIEF §5 の文面どおり）

| id | criterion | what the seat judges |
| --- | --- | --- |
| E1 distortion | The subject is distorted past recognition at first glance, yet the image makes the viewer ask what it is (the project's stated aim) | against the base photo and the aim statement |
| E2 no lattice | No visible axis-parallel grid / lattice lines in the frame | against the candidate still, full frame |
| E3 no physical absurdity | No caustic or warp pattern that reads as detached from the water motion (e.g. caustics floating off the substrate, warp unrelated to the wave field) | against the candidate still |

合格条件: 3基準すべてに "pass" の判定が出ること。理由は判定記録に verbatim で引用する。

## あなたの役割

あなたは視覚判定者である。添付された2枚の画像（候補静止画と基礎写真）だけを根拠に、E1〜E3 のそれぞれを判定すること。物理ゲート（P1〜P7）の判定は対象外であり、数値の再計算はしないこと。推測で補わず、見えたものだけを根拠に書くこと。

## 回答形式（厳守）

- E1: pass または fail。理由を具体的に書くこと。まず一見して被写体が何に見えるか（基礎写真と対照して、何がどれだけ分からないか）を書くこと。
- E2: pass または fail。理由を具体的に書くこと。画面全体を見て、軸平行の格子・格子線が見えるかどうかを書くこと。
- E3: pass または fail。理由を具体的に書くこと。水の動きから浮いた焦線や、波の場と無関係なワープが見えるかどうかを書くこと。
- 最後に1行で総合判定: 「総合: pass」または「総合: fail」。
- 回答は日本語で書くこと。
- 回答が途中で切れたら、続きを要求して補完すること。
