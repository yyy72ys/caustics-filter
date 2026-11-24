# LESSONS.md — 波の部屋の教訓（正本はこのファイル1つ。道具ごとの NOTES は一次記録）

- 2026-11-21 R15 未登録：次の一手が統合書の文章にだけあり台帳項目でなかったため、巡回が回収できず約9時間止まった。closeout の場面で次の一手を必ず台帳項目（resume_action つき）にする。文章だけのものは存在しないものとして扱われる（カタログ A3）。
- 2026-11-21 R6 垂直窓：草案の数値が草案自身の式で再現しなかった（差 0.2–0.8 mm）。数値を本人へ出す前に、草案の式と入力で再計算して裏を取る。水平方向の6数は完全一致、垂直の3数だけずれていた（カタログ B1/B2）。
- 2026-11-20 Grok 脚ドライバ：前提（起動 URL の形・読み戻し・完了検出）が実挙動と複数箇所でずれ、症状ごとの修理が続いた。前提の総点検を1件の仕事として立てる（カタログ E3、メイン側の残件）。
- 2026-11-20 報告の訂正：grok.com/ への航行で得た /c/<id> を「新規スレッド」と報告したが既存スレッドだった。URL の新規性はスレッドの中身（タイトル・会話）で実測確認してから報告する。
- 2026-11-22 GPT 脚の初回回答が短い要約表のみ：正式回答が出るまで同スレッドで続きを要求する。短い要約表を脚ファイルにしない。正式回答は末尾まで完結していることを確認してから回収する（cf-0216、ω R2 GPT 脚）。

## 2026-11-22 cf-0218（CONFIRM-R7）
- 標準ドライバ（grok-leg-it.js／aistudio-leg-9224.js／各 recover）は「最初の該当タブ」を掴む仕様。他部屋のタブが同じプロファイルにある状態で並行駆動すると混信の危険があるため、今回は tab_id 固定変種ドライバを PC 側に作って使った。今後も並行駆動時は tab_id 固定を既定にする。
- ラリープロンプトの要約引用は草案実物と照合してから送る。CONFIRM-R7 ではプロンプト K1 要約の ※R7 (f)(g) が草案実物（594–595行）と食い違い、Gemini に指摘された。次回プロンプト作成時の照合を R8 条件3に組み込んだ。
- Gemini 脚の false-done は同型5回目（done 申告の responseLen ≒ プロンプト文字数）。着地判定は recover ×2 バイト一致のみ。

## 2026-11-22 cf-0222（CONFIRM-R8）
- Grok 回収は生成中のスレッドへ page.goto しない。航行が 60 秒でタイムアウトして回収が死ぬ。航行なし変種（grok-recover-cf0222b.js、SKIP_GOTO）で安定 3 回の実績あり。以後は回収変種を航行なしで作る。
- Gemini は CHUNK 19000 で chunk 3・4 が 6〜11 分固着して 2 回死んだ。CHUNK 8000 版（aistudio-leg-9224-cf0222b.js）で 17 チャンク・128,297 字一致で貼り付け成功。60 KB 超の貼り付けは status 更新が遅れる（chunk 7 で約7分無更新でもタブ側は進行）ため、進捗はタブ側のコンポーザー文字数で実測する。
- 9223・9224 の DevTools HTTP が両方約25分ハングしたが介入せず回復した（cf-0218 の約40分ハングと同型）。ハングは待つ。介入はしない。
- Gemini 脚の false-done は同型6回目（done 申告の responseLen ≒ プロンプトのエコー）。着地判定は recover ×2 バイト一致のみ。
- GPT はパート16直後に正式審査ではなく草案ファイルの添付を要求してきた。同スレッドで「添付なし、資料1＋資料2のみで書け」と返して正式回答を取得した。添付要求が来ても方針は変えない。
- 統合側の実物照合は Gemini の新規指摘を草案の行番号で裏取りする形が効いた。L_vol,branch の二重計上・※R6 (d) の旧文残存・σ_t=0 の 0/0・#31 の「第7回用」残存はすべて草案実物で確認できた。脚の指摘は鵜呑みにせず、行番号つきで草案実物と照合する。
- netcheck の検証範囲は R7（m = 1..12）と R8（m = 1..10）で違う。GPT・Grok が両方指摘した。次回は検証範囲を草案・netcheck・プロンプトで同じ数字に揃えるか、違う場合はその旨を明示する。

## Astra の作法（2026-11-22、pc-env 経由の本人決定・ルール変更）
- Astra の相談・監査が着地したら、判断変更の有無にかかわらず1行報告する。**宛先は 2026-11-23 の本人指示で変更：pc-env チャットへのメッセージではなく `~/workspace/pc-worker/astra-rally-design/LANDINGS.log` へ1行追記する**。書式は「日時／種別 cold・session／トークン／判断変更の有無／タスク化の中身／発火したトリガー T1・T2・T3・任意」。問題がある時だけ従来どおり pc-env へ知らせる。旧ルール（判断変更の時だけ）は廃止。本人の指摘「終わったことが届かない形はまずい」による変更。
- ゲートウェイ（8741）は 2026-11-22 夕方に復旧済み（原因は VM 入れ替えで /etc のユニットとプロキシ環境ファイルが消えたこと。自己修復の見張り5分ごとが pc-env 側で稼働）。次回からはゲートウェイ経路（astra_mcp_client.py）を通常どおり使う。初回相談はゲートウェイ無応答のため直接ヘルパー astra_call.py で送った（request_id 3295d700fc7b4499807f769798e466db）。
- セッション送信は短いプロンプト＋短答指示にする（初回送信は全文パックで推論が出力上限 2,000 を使い切り、8,058 トークン消費して回答が空だった）。
- **文脈パックで Astra へ届くのは goal／frozen_question／constraints／current_hypothesis／state_delta／artifact_refs だけ。excerpts は送られない（2026-11-23 日次監修で判明。session-002 の抜粋3件も未達で、回答は質問文の材料だけで出ていた）。次回から材料は artifact_refs の excerpt_or_summary か question 本文に入れること。正本は USAGE-DRAFT。**
- **AI Studio 権限エラーの扱い（2026-11-23 21:26 本人指示・全局）**：権限エラー（「権限が拒否されました」、応答約147 B）が出たら、ページをリフレッシュして再トライする。CONFIRM 系の Gemini 脚でもエラーで即死にせず、リフレッシュ＋再トライを挟む。それでも引っかかったらメインへ報告する。従来の「連打せず間隔を空けて再試行」は、このリフレッシュ再トライに置き換える（再トライの回数は1回を既定とし、それでも駄目なら報告して止める）。
- **受領照合（2026-11-23 夜から有効、契約 research-fix-receipt-collation-20261129、pc-env 実施）**：(1) 文脈パックで描画されないキー（excerpts／facts／decisions／open_issues 等）を送るとゲートウェイが送信前に BAD_PACK で拒否する（課金なし）。材料は artifact_refs[].excerpt_or_summary か state_delta へ寄せる。拒否が出たら「材料が届いていない」サインとして扱う。(2) パックに required_materials（{id, version, anchor, proof}、引用は材料の実物から機械で取る。`astra_receipt.py manifest`）を入れると、ゲートウェイが回答冒頭に Receipt（ID・版・引用2つの引き写し）を必須化し、台帳 events に記録する。回答は使い始める前に `astra_receipt.py check` で照合する。ID の復唱だけは不合格。FAIL の材料は本文で再送し、その材料に依存する判定だけ保留する。(3) ラリー脚（ブラウザ席）にも同じ形を適用する：プロンプト冒頭に材料リスト（ID・版・引用2つ）と Receipt 指示を置き、回収した回答は check で PASS してから統合に使う。FAIL の脚は不足した材料だけを本文で再送する（差分のみ）。正本は ~/workspace/pc-worker/research-overhaul/RECEIPT-COLLATION.md。
- **停滞の自動遷移（2026-11-23、契約 research-fix-auto-stall-transition-20261129）**：ラリーのラウンドが終わるたびに rally_rounds.py へ1行記録する（案件IDと条件キーは PROTOCOL v4.10）。同じ条件が2ラウンド連続未達で FIRE_RESEARCH（調べ直し＋T3 セッション）、その後証拠なし2ラウンドで STOP。T3 の発火は自己申告でなくこの台帳の機械数えで決まる。正本は ~/workspace/pc-worker/research-overhaul/STALL-TRANSITION.md。
- **主張単位の物差しと裁定記録（2026-11-23 夜から有効、契約 research-fix-claim-unit-yardstick-20261129、pc-env 実施）**：判定は撃つ前に claim {id, target, pass, fail, unverified} へ分解して固定する（当室の CONFIRM では K1〜K8 と最低条件が claim）。各席は claim ごとに verdict＋材料からの引用を返し、受け側は verdict_sheet.py record で引用を回答実物と照合する。裁定は verdict_sheet.py adjudicate で claim ごとに記録し（割れはそのまま残す）、証拠照合済みの裏付けが無い claim は pass／fail で閉じられない。独立系統は元情報源で数える（同じパックを読んだ GPT と Grok は1系統）。正本は ~/workspace/pc-worker/research-overhaul/CLAIM-UNIT.md、PROTOCOL v4.11。
- **リサーチの経路記録（2026-11-23 夜から有効、契約 research-fix-route-record-20261129、pc-env 実施）**：リサーチは問いを1行で固定し、順路（図書館 → グローバルリンク → 一次情報 → 二次情報）で歩き、一次と二次は往復する（本人訂正 2026-11-24 01:00：二次で当たりを付けて一次で裏を取り、一次で出た新しい名前・論点を二次で広げ直してまた一次へ。経路記録には往復が分かる形で書く）。記録の保持は、週次の反省で型へ蒸留した後に生の記録をアーカイブへ回して消さない形（全部を毎回読まないことで重さを解く）。closeout には経路記録（問い／歩いた順／見なかった所／主張ごとの一次情報の有無／「無い」結論は4点形）が必須で、無い closeout は「調べた」と数えない。一次情報の無い主張は「未検証」と明記した時だけ閉じられる。適用は CONFIRM の前提リサーチから。正本は ~/workspace/pc-worker/research-overhaul/ROUTE.md、PROTOCOL v4.12。
- **session cdb41ef6 は 2026-11-23 04:35 に close 済み（receipt、turns 1、total 2,095 トークン）。decision_summary は V4 完成の道筋の採用内容と cf-0227／cf-0228／cf-0229 の完了・PROTOCOL v4.6 への反映。**

- 後始末規則（2026-11-22 本人指示）：着地した助言はその場で (a) 台帳タスク化 (b) 仕組みへ反映 (c) WAITING_USER 化 (d) 不採用理由の記録、のどれかに変える。「判断材料として記録」だけは着地に数えない。着地報告（LANDINGS.log への1行）にはタスク化の中身を含める。第1回・第2回への適用は cf-0227／cf-0228／cf-0229 の新設と PROTOCOL v4.6 への反映で実施済み。
- **モデル名ゲートは道具側で閉じた（2026-11-22、J2b cf-0219 の日次課題4）**: bare 名（deepseek-v4.1-flash）は起動後 7 秒で Invalid model reference で死ぬ罠だったが、pc-env が pc-oc-detached／pc-oc 両方のラッパーに発射前ゲートを入れた（opencode-go/deepseek-v4.1-flash か opencode-go/muse-spark-1.3-contributor 以外は exit 2 で即落とす。VM 側ラッパー実物と TOOLS.md で確認済み）。ブリーフの警告は保険として残してよい。
- **watch はジョブ自身が書く delivery 側の証拠を向ける（2026-11-22、J2b 前段 cf-0219 の誤検知）**: 台帳 watch がラッパーの oc-jobs ログ（pc_file）を向いていたため、opencode セッション終了（20:50）でログが止まったのをフックが停滞と誤読した。デタッチされた本体はその後も走行し、delivery 側の REPORT（15,514 B @21:36:13）・numbers JSON・.done／.exit（@21:35:05）が完了の証拠。watch の対象はラッパーのログではなく、ジョブ自身が書く delivery 側の .done／REPORT にする。ラッパーの .exit はセッションの終了であってジョブの終了ではない（AGENTS.md 16行目の規則と同根）。

## 2026-11-23 cf-0234（CONFIRM-R16 脚 STALL）
- `browser.pages()` は全タブに attach するため、他部屋の wedge タブ 1 個で driver 全体が死ぬ。根治は `browser.targets()` + `target.page()` で pin した自分のタブだけ attach すること。cf-0234 の 4 ファイル（grok-leg-it-cf0234.js／aistudio-leg-9224-cf0234.js／grok-recover-cf0234.js／recover-gem-pinned-cf0234.js）を書換え、PC へ転送・SHA256 照合済み。**共有 driver（grok-leg-it.js／aistudio-leg-9224.js／各 recover）にも同じ修正を入れること。旧パターンの driver を使う他部屋は同じ罠に落ちる。**
- v19 再レンダー走行中の PC 高負荷（CPU ~79%、空き RAM ~1.2–1.5 GB）では、10〜30 分保持する CDP セッションが途中で詰まる。短いセッション（new-chat 等）は通る。脚の再試行は再レンダー着地後に回す。闇雲な再試行はしない。
- Gemini 脚の再試行時は paste 前に composer を確認し、残っていれば clear すること（chunk 1 の insertText が timeout すると 8000 字が部分的に残る）。
- 9224 の wedge タブ（6A4F94E2… か grok anchor 6070A77A…）は未解決。patch 済み driver は影響を受けないが、旧 driver では `browser.pages()` を殺す。
- **Astra 呼び出しトリガー T1〜T3（2026-11-23 本人決定、pc-env 経由で通知、PROTOCOL v4.7 に規則化）**：T1 ラリーで席が割れた／差し戻しになったら cold を自動で1本。T2 本人への最終提案・不可逆な変更の直前は cold 監査が必須ゲート。T3 同じ失敗が2回目（research-on-stall の発火と同時）に session で壁打ち。正本は ~/workspace/pc-worker/astra-rally-design/USAGE-DRAFT.md のトリガーの節。発火に本人の確認は不要。
- **VM 再起動で /tmp は消える。ドライバ原稿は workspace に置く（2026-11-23、cf-0233 再試行）**: VM が約 02:46 に再起動し /tmp/cf0233-retry/ が消滅、ローカルの -retry ドライバ原稿が失われた。PC 側の転送済みファイルは SHA256 照合済みで無事だった。ドライバ原稿・作業物は /tmp に置かず workspace 配下（例：~/workspace/caustics-filter/retry-cf0233/）に置く。

- **タブ自動掃除（tab-sweep）への対応（2026-11-24 03:17 pc-env 周知）**：9223・9224・9226 の page タブは、席の台帳（seat-vessel ledger.json）の ACTIVE 行に tab_id の申告が無いと、持ち主なし30分で自動で閉じられる（長時間 paste の途中でも閉じられる。アンカータブは対象外）。脚は必ず claimRecordOnly で claim してからタブを開き、tab_id と conversation_url を台帳に記録し、実行中は heartbeat を維持、終了時は自分のタブを閉じてから release する。旧型ドライバ（cf0241 系・cf0234 系の mktab 方式）は claim をしないため、そのまま使うと30分でタブを閉じられる。使う前に claim の段を足すこと。

- **席台帳は PC クラッシュで詰まる（2026-11-24 05:51 メインの確認）**：クラッシュ時に `ledger.json.lock`（1バイト）が残り、withLock の mkdir 排他が毎回弾かれて ledger.json は更新停止する。withLock のリトライ経路は未定義の `AtomicsWait` を呼んでいて競合時は即死するバグもある。さらに SeatVesselSweep の定期タスク自体が PC に存在せず、sweep.js を回すプロセスも無かったため、ハートビート途絶＋リース期限切れの ACTIVE 行（cf-0241 の r5-resume 行）が71分残置した。PC クラッシュの後に脚を再発射する前は、席台帳の残置行とロックファイルの有無を確認する（メインが 05:51 にロック削除＋sweep 1回実行で台帳 0行へ復旧済み）。【2026-11-24 08:05 pc-env の恒久直しで更新】withLock の AtomicsWait 未定義バグは sleepSync()（Atomics.wait）へ修正され、10分超の古いロックは sweep が自動で外す（新鮮なロックは除去しない）。SeatVesselSweep の定期タスクも作り直され、06:10:01 と 06:20:00 の2回連続の自力発火で退出行の除去を確認済み（テスト4件全通過）。正本 ~/workspace/pc-worker/seat-migration/SEAT-SWEEP-FIX-20261124.md。発射前の確認は「seat-sweep.log の最新発火時刻を見て sweep が回っていること＋ledger.json に古い ACTIVE 行が無いこと」の2点でよく、手でロックを消す段は要らない。sweep の生存は 2026-11-24 08:46 に seat-sweep.log の最新発火（08:40:17 JST の sweep JSON 行）で確認済み（schtasks /query は壊れていて一覧では見えないため、確認は seat-sweep.log で行う）。

## 脚の発射は席の速さで決める（2026-11-24 09:08、pc-env との相談で決定）
- R9 Gemini 脚の paste 同型死3回（r3・r5・r5-resume）の相談で決まった方法。撃つ前に席の速さを測り、速い時だけ撃つ。重い時は待つ。
- 門は発射前の /json/version の応答時間（数秒で 200 なら速い、遅い・タイムアウトなら重い）。小さい試し貼りでもよい。
- 根拠：R5 Gemini 脚が 2026-11-24 09:02:47 に 15チャンク（113,849字）を約4〜5分で貼り切り、response.txt 238,464 B が 09:03:28 に着地。r5 の1チャンク10〜16分・/json/list タイムアウトと対照的。「今の負荷でも貼れる」が実測で出た。サイズ説は r4（全19チャンク貼り切り）と cf-0248 試験 B（127KB・17チャンク完走）が潰している。

## Grok 脚は事前 claim をしない（2026-11-24 09:10、R5 Grok 脚の逸脱から）
- 現行汎用ドライバ grok-leg-it.js は kit.claimSeat で席を内部 claim する（席名はブリーフ指定と同一に導出される）。事前に claimRecordOnly で claim を入れると、ドライバの claim が DENY（seat in use）で死ぬ。
- Grok 脚の確立した形は R16 式：mktab → grok-nav で GROK_OK → GROK_TAB_ID ピンでドライバを回し、ドライバ内で claim・heartbeat・終了時のタブ閉鎖＋release を実施。タブの未申告時間は約1分で tab-sweep の30分窓の十分内側。別立ての heartbeat も不要（ドライバが60秒間隔の heartbeat を内蔵）。
- 発注ブリーフに「claim 先行」と書く時は、ドライバが内部 claim する型か外部 claim が要る型かを先に確認すること。

## Gemini 脚：新規スレッドは前置きを1本送ってから撃つ（2026-11-24 09:16、R5 Gemini 脚）
- /prompts/new_chat にはスレッド ID が無いため、そのままではドライバが paste 後の THREAD_MISMATCH で死ぬ。短い前置き（「これから確認ラリーのプロンプトを送ります。」）を1本送って /prompts/<id> を作ってから脚を撃つ。スクリプトは cf0239-gemini/nav-newthread-cf0239-gemini.js。
## ドライバの done は誤判定がありうる（2026-11-24 09:16、R5 Gemini 脚）
- 脚自身の response.txt（238,464 B）はプロンプト側のターン（113,869 字≒プロンプト 113,849 字）を拾っていた。真のモデル応答（17,894 字）は recover ×2 で取った。着地判定は recover ×2 のみで行う（従来の決まりの実例）。脚の response.txt のバイト数を着地の証拠として報告しないこと。
## 席が軽い時の paste は速い（2026-11-24 09:16、R5 Gemini 脚）
- 15/15 チャンク・113,849 字を約2分で完了（PC 空きメモリ 3.3 GB）。R9 の約10分/チャンクは席の固着＋PC 高負荷の下での話。席の速さゲート（発射前に /json/version の応答時間で測る）の裏取りになる。

## seat-sweep.log の置き場は D:\mutaro-work\seat-sweep.log（2026-11-24 09:37 実測）
- D:\mutaro-work\bot\seat-sweep.log には無い。発射前の sweep 生存確認は D:\mutaro-work\seat-sweep.log の LastWriteTime で見る（2026-11-24 09:30:01 に発火を確認）。

## CDP の死活は PC 内から pc-run 経由で見る。VM から CDP への curl は証拠にならない（2026-11-24 12:33 メイン実測・12:35 所有再確認）
- 12:32 巡回が「VM からトンネルプロキシ経由で PC 9223／9224 へ curl して exit 52（空応答）」をトンネル断の証拠として「67分継続」と記録したが誤り。Chrome の CDP は PC の 127.0.0.1 に束縛されているため、VM からの curl はトンネルが生きていても常に空応答になる。CDP の死活は PC 内からの確認（pc-run 経由の Invoke-WebRequest）が正しい方法。
- ただし 11:26〜11:31 の pc-run 失敗（proxy closed during CONNECT、サブエージェント 3回・所有 1回）は実測であり、その時間帯の経路の不通は本物だった。不通は一過性で、12:33 メイン実測と 12:35 所有再確認で pc-run は正常、LastBootUpTime は 04:51:36 のまま（PC の再起動なし）。単発の失敗窓を「継続」と外挿してはいけない。再測してから断定する。
- ノート PC だけは別件で本当に不通（メイン PC からの ping 2/2 タイムアウト、09:27 から継続）。ノートの死活はメイン PC からの ping で見る。
