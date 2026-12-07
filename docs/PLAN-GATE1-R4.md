# PLAN — Gate 1 改訂 R4（q_chief 同一性の修正と再封印）

- 起源：cf-0342 の冷たい読み FAIL（q_chief は瞳 0 で U=(0,0) ではない）と、G3 相談 cf-0346（会話レーン、Gemini 9224、2ターン）の診断・計画引き直し。
- 相談の記録：`delivery/g3-consult/CONSULT-RECORD.md`。冷たい読みの正本：`offline/out/cf0342-r3-cold/COLD-READ-R3.md`。
- ブレーカー G3：数え3・帯再入り。ロック解除条件（相談→計画引き直し）は本書で満たす。判定型（Gate 2 実行）の再開は R4 の冷たい読み PASS の後。

## 診断（相談で確定した構造原因）

1. テストの自己参照：T12 は瞳 0 を固定Uとして使い、T16 は実装の出力 q_chief をオラクルにした。定義（U=(0,0) の残差条件）を直接主張する物理オラクルが無かった。
2. R2→R3 のリファクタ：q_chief の役割がゲート／シードから診断専用へ格下げされた時に、solve_specular_image の最初の瞳 q_arr[0] を流用する近道が起き、SPEC・マニフェストの定義文が取り残された。
3. 仕様の過剰主張と事後状態だけの検証の組（F2・F4）：未使用引数が見かけの同一性を保ち、否定命題（「一切走らせない」）は事後状態（n_pred=0）でしか検査されていなかった。
4. 静的監査の盲点：audit_bundle.py は文字列とアンカーの整合しか見ず、意味論の乖離はすり抜ける。

## 決定

- (a) を採用：q_chief を真の U=(0,0) 大域 specular 診断量に戻す。(b)（定義を瞳 0 へ書き換える）は不採用 — chief ray は定義上 U=(0,0) の光線で、瞳 0 は周辺光線であり、誤称を仕様として固定しない。正しい U=0 値は R2 の q_chief と 3e-16 m で一致し、R2 との比較可能性が保たれる。q_chief は診断専用なので、chief_local・サブレイ・E には影響しない。

## 実装修正（R4）

1. **F1（q_chief）**：solve_specular_image に、4瞳ループとは別枠で U=(0,0) の大域 specular 根を解く（R2 ハーネス 1021–1046行の形）。結果は "q_chief"（必要なら "chief_root"）へ格納する。**4瞳の q_arr・roots・q_mean・blur_radius_m には一切触らない**（U=0 の着弾点を5点目として混ぜると照明境界と T13 が壊れ、E まで変わる）。
2. **F2（未使用引数）**：newton_solve_pixel のシグネチャから未使用の grace／escape_factor を削除する。SPEC とマニフェストの記述は「収束基準 EPS_G／EPS_STEP／MAX_ITER と damping は newton_solve と同一。cell_bounds=None のため grace/escape 分岐は非適用」と事実どおりに直す。
3. **F4（実行順序）**：evaluate_pixel_forward の順序を「pixel_cap_status（spec 不要）→ 非 inside_cap なら即リターン → spec の遅延取得（spec is None の時だけ solve_specular_image、水面キャッシュ）→ pixel_illumination_status → footprint → chief／subrays」に変える。SPEC 115行目の「この2つ」は outside_visible_cap と horizon_grazing で、この2状態では大域 solve も走らない。no_illumination は照明判定に大域 spec を使うため、スキップされるのは画素単位の Newton のみ。
   - スキーマ確認（必須）：非 inside_cap 画素の返り値 dict と dev 検証 JSON／CSV ライターが、spec 無しリターンで q_chief／chief_q_outside_pixel を None／False として壊れないことを確認する。下流が全行に q_chief の数値存在を要求するなら、cap 外行は None 許容へ直す。
   - 前提確認：solve_specular_image が共有 RNG を消費していないことを確認する（消費している場合、cap 外画素でのスキップが後段の乱数状態をずらす）。
4. **F5／F6／F7（手続き）**：マニフェストの配置場所とブリーフ記載パスを一致させる。マニフェストに production-patches.json の R2 からの差分（camera_footprint_check ブロック＋source メタデータ1行のみ、それ以外はビット不変）を明記する。テストログは PowerShell の stderr バナーが混ざらない取り方で再取得する。
5. **マニフェスト §5 の誤記訂正**：q_chief の "fallback/seed source" を削除し、「記録専用の U=(0,0) 診断量（シードは chief_local、フォールバックは spec["roots"][k]）」へ直す。

## テスト設計の変更（定義に錨を打つ）

1. **T12 改修**：瞳選択を offsets[0] から cam.pupil_point(0.0, 0.0) へ変え、独立シードを U=(0,0) 根に更新する。物理オラクルとして、返された q_chief と chief_root に対して sensor_residual(..., 0.0, 0.0, q_chief) < EPS_G を直接主張する。ネガティブアサーションとして ||q_chief − q_arr[0]|| > 1e-5（瞳 0 へのすり替えの再発で即 FAIL）も入れる。
2. **T16 補強**：q_chief を無条件に信じず、U=(0,0) の残差条件を満たすことを確認してから画素固有 chief との差異を見る。
3. **T17 改修（スパイ検証）**：キャッシュ順序の罠を避ける。cap 外2画素は、キャッシュが空の surf に対して spec=None で呼び、solve_specular_image／newton_solve／newton_solve_pixel の呼び出し増分がすべて 0 であることを主張する。no_illumination 画素は、大域 spec は走ってよいが newton_solve_pixel と画素単位 newton_solve の増分が 0 であることを主張する。同じ surf で inside_cap 画素を先に評価してキャッシュを埋めた状態で cap 外を測らない。
4. **T18 新規（半画素規約）**：pixel_center_q／corner_q／pixel_q_bounds／pixel_of_q の専用テスト。四隅の中点＝中心、隣接画素のコーナー一致（二重 +0.5 の不在）、pixel_of_q(pixel_center_q(u,v)) == (u,v) の往復。
5. **封印前チェックリスト**：SPEC の強い主張（「U=(0,0) 固定」「一切走らせない」「〜と同一」）ごとに、それを直接検証するテスト名とアサーション行を1対1で対応付ける欄を設ける。対応するテストが書けない主張は、死んだ仕様として封印前に直す。

## 期待される数値の変化

- 順序変更（F4）では E・e_a・e_b2・e_d′・ドメイン件数は変わらない（評価済み画素では同じ経路が走る。前提は RNG 非消費の確認）。
- F1 では dev 検証 JSON の q_chief 座標（(-3.809, -4.124) px 相当）と chief_q_outside_pixel 件数（80 のままか 81 になるかは、U=0 の q_chief を含む画素の有無による）だけが変わる。E とドメイン件数（138／132／81／51／6）は変わらない。

## 段取り

1. cf-0347：Gate 1 改訂 R4 の実装（上記の実装修正＋テスト変更＋SPEC v1.6＋再封印 R4＋開発検証の再実行）。実装作業であり判定型ではない。
2. cf-0348：R4 の冷たい読み（別ジョブ、入れ子起動なし）。判定は Gate 1 合格／不合格。
3. cf-0343：cf-0348 PASS の後に Gate 2 R4 を一発実行する（現行の cf-0343 は封印 R3 前提のため、R4 封印に合わせて差し替える）。

## 不変条件

- 線・許容差・本番設定（PRESET／評価画素／シード）は変えない。production-patches.json は触らない。
- gen3／gen4（cf-0276 系）のゲート形は本計画の対象外。
