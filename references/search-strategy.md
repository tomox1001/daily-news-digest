# Search Strategy Reference

## Overview

9つの節の検索戦略を定める。節の定義、枚数、採る基準、ラベルは SKILL.md が正本で、ここには検索語、取得元、カードの書き方を置く。
1日の目安は8枚、上限は10枚。読者が当Qに集中するテーマは SKILL.md Step 0 のとおり `memory/context/current-focus.md` が正本。

2026-12-31に全面的に書き直した（2027年1Qから適用）。旧版（14節）は git の履歴にある。
このファイルは公開リポジトリにあるため、検索語にも記入例にも社内の固有名、顧客名、内部の数値目標を入れない。

節ごとに3〜4件の検索を並列で実行する。検索語の `[日付]` には当日の日付（英語の検索では月日と年）を必ず入れる。

## 全節共通の入口

```
WebFetch: https://aiagentstore.ai/ai-agent-news/this-week
```

AIエージェント関連の週次のまとめ。Section 1・2・4 の検索語を決める前に、当週の話題を把握するために読む。カードの出典には使わず、元記事に当たる。

## Section 1: 開発プロセスのAIネイティブ化（毎日2枚）

ラベル: `開発プロセス`

```
"spec-driven development" OR "software factory" coding agents case study [日付]
"product engineer" OR requirements AI agents engineering team process change [日付]
"code review" OR QA bottleneck AI-generated code lead time study [日付]
AI駆動開発 要件定義 エンジニア 事例 OR 開発プロセス 刷新 [日付]
少人数 OR 若手 開発チーム AIエージェント 体制 事例 [日付]
```

取得元:
- The Pragmatic Engineer、Simon Willison、InfoQ、Thoughtworks、martinfowler.com
- モデル提供元とGitHubの技術ブログ、大手テック企業の開発者向けブログ
- DORA、DX（getdx.com）、arXiv cs.SE
- 国内企業の技術ブログ（年末やアドベントカレンダーの時期は、CTOや開発責任者の振り返りが多い）

カードの書き方:
- 見出しは、誰が、どの工程を、どう変え、何がどれだけ変わったかを言い切る
- 概要には、体制（人数、役割の分け方、人が必ず見る工程）と数字（PR数、リードタイム、不具合率、デプロイ頻度）を入れる。記事に人数や効果の数字がなければ「記事にない」と書く
- 目標と実績を混ぜない（「20〜30人分を狙う」は目標）
- arXiv は査読前と明記し、本文を読んでいない数字は使わない

## Section 2: 原価と外部委託費の最適化（毎日1〜2枚、鮮度の目安は2週間）

ラベル: `原価`

```
業務委託 OR 派遣 OR アウトソーシング 見直し 内製化 AIエージェント 削減 事例 [日付]
RPA OR iPaaS 内製化 OR 置き換え コーディングエージェント OR Playwright 事例 [日付]
SaaS ライセンス 見直し OR 席数 削減 AIエージェント 課金 [日付]
"outsourcing" contract renegotiation OR insourcing AI agents cost savings [日付]
"AI spend" OR "token budget" OR FinOps enterprise AI cost governance [日付]
```

取得元:
- HFS Research、Everest Group、Gartner、Deloitteのシェアードサービス調査、FinOps Foundation
- 日経クロステック、ITmedia、TechTargetジャパン、CIO Dive
- 各社のIR、価格ページ、PR TIMES
- `domestic_watch.py` の出力のうち、BPO・RPAのグループとキーワードフィード「業務委託 見直し AI 内製化」

カードの書き方:
- 概要には、何の費用が、いくらからいくらへ、どの手順で変わったかを書く。削減額が記事になければ「記事にない」と書く
- 売り手の宣伝ではなく、払う側（発注者、CIO、CFO、調達）の発言や数字がある記事を選ぶ
- 減らなかった事例、費用が増えた事例も採る
- 2026-12-31の試行では、外部委託を社内とAIに戻した事例とRPAの内製置き換えの事例は、1週間以内では見つからなかった。見つからない日が続く場合は、検索語を直す提案をSlack通知ではなく作業ログに残す

## Section 3: AX支援 ｜ 他社の商材と顧客の事例（毎日1〜2枚）

ラベル: `AX`

```
AIトランスフォーメーション OR AX 支援サービス 提供開始 [日付]
生成AI 伴走支援 OR 内製化支援 OR AIエージェント導入支援 コンサルティング [日付]
生成AI 研修 OR 診断 から 伴走 OR 開発 追加受注 OR 全社展開 事例 [日付]
AI transformation consulting offering launch OR pricing OR "forward deployed" [日付]
```

顧客の経営層に話せる調査（週2枚まで）:

```
生成AI 導入 成果 OR 定着 調査 企業 [日付]
enterprise AI adoption survey value OR barriers [日付]
```

取得元:
- 総合コンサルとSIの一次発表、国内のAI支援事業者と研修事業者のリリース、サービスページ、決算説明資料
- モデル提供元のパートナー制度と導入支援チームの発表
- PR TIMES、市場調査（IDC Japan、ITR、矢野経済研究所、Gartner）
- `domestic_watch.py` の出力のうち、AI・DX支援と研修・リスキリングのグループ、キーワードフィード（AX支援、AIエージェント導入支援、AI駆動開発 支援）

カードの書き方:
- 概要には、提供内容、対象、価格と契約形態、体制、公表されている成果を書く。料金の記載がなければ「料金はリリースに記載がない」と書く
- 入口の商材と次の商材のつながり、標準の範囲と追加の範囲の区切り方が読めれば必ず書く
- 分析ボックスに社内の商材名、価格、顧客名を書かない
- セミナー告知、ホワイトペーパー配布、根拠のない自己申告は採らない

## Section 4: AI活用の原理原則（週2〜3枚）

ラベル: `AI活用の基準`

```
"agent harness" OR "context engineering" best practices engineering blog [日付]
"evals" LLM application evaluation method guide [日付]
manager AI adoption OR proficiency survey OR study [日付]
AIエージェント 評価 OR ハーネス 設計 知見 [日付]
```

取得元:
- モデル提供元の技術文書と技術ブログ
- Hamel Husain、Simon Willison、One Useful Thing（Ethan Mollick）
- MIT Sloan Management Review、arXiv

カードの書き方:
- 概要には手順（何を、どの順で確かめるか）か測定結果を入れる
- 記事が引く第三者の数字は、引用であることと、原典を確かめたかどうかを書く
- ベンダーの記事は、製品の宣伝部分を除いて手順だけを要約する
- この節は鮮度の目安を2週間にしてよい

## Section 5: 対応が要るモデルとツールの変更（0〜1枚）

ラベル: `開発プロセス` または `原価`

```
LLM API deprecation OR retirement OR pricing change [日付]
モデル 提供終了 OR 料金改定 OR 利用上限 変更 生成AI API [日付]
```

取得元（一次情報で確かめる）:
- モデル提供元の deprecations、changelog、リリースノート、価格ページ
- 業務で使うSaaSとクラウドの告知（API上限、課金方式、契約条件の変更）

カードの書き方:
- 見出しに期限（日付）を入れる。概要には、何が、いつ、誰に影響するか、取れる対応を書く
- 既に載せた停止日や料金改定は載せない

## Section 6: AIセキュリティ（0〜1枚）

ラベル: `セキュリティ統括`

```
MCP server OR coding agent vulnerability CVE patch [日付]
AIエージェント 利用ガイドライン 企業 策定 OR 改定 [日付]
AI governance enterprise agent policy OR "ISO 42001" OR NIST update [日付]
生成AI セキュリティ 注意喚起 OR ガイドライン [日付]
```

取得元（一次情報を優先）:
- 標準と公的機関: NIST、CISA、OWASP GenAI Security Project、ISO、JPCERT/CC、IPA
- 発見者とベンダーのアドバイザリ、モデル提供元の告知
- 専門メディアは一次情報の有無を確かめてから使う

カードの書き方:
- 概要には、何が起きるか、影響を受ける構成、期限や修正版の有無、取れる対処を書く
- 「判断への接続」には、対処の要否が何で決まるかを書く
- 攻撃の再現手順やエクスプロイトコードは書き写さない
- 手口の細部、被害件数だけの事件報道、製品の宣伝は採らない

## Section 7: 国内企業動向（毎日1枚、なければ0枚）

ラベル: `結節`

**正本:** `references/domestic-watchlist.json`。企業の追加と削除はこのJSONだけを編集する。

```bash
python3 scripts/domestic_watch.py fetch --hours 168 --markdown --out /tmp/domestic-watch.json
```

- 直接競合グループの、資金調達・M&A・上場、決算・業績修正、新商品・新機能、大型導入・提携、経営層の人事・組織変更を選ぶ
- 一覧の日時は元記事の公開日と一致しないことがある。元記事で公開日を確かめる
- Google News のリンクは転送URLで本文が取れない。社名と題名で検索し直し、元記事（プレスリリースは PR TIMES の元リリース、上場企業の決算は適時開示かIRページ）に到達する
- セミナー告知、単発のメディア掲載告知、受賞歴の焼き直し、採用広報、連携先が発表しただけの小さな機能連携は採らない
- スクリプトが失敗した場合は、直接競合8社について `WebSearch "[企業名] [today's date]"` を実行する

カードの書き方:
- 見出しは、企業名、何をしたか、規模
- 概要は事実（誰が、何を、いくらで）を3〜5文
- 「他社が10倍と言っている」系の自己申告は、数値の根拠（工程、計測方法）が記事内にない限りメトリクスに使わない

## Section 8: 政策・規制（0〜1枚）

ラベル: `AX`・`セキュリティ統括`・`原価`

```
AI法 OR AI事業者ガイドライン OR 個人情報保護法 ガイドライン 改定 [日付]
リスキリング 助成金 OR 人材開発支援助成金 生成AI [日付]
労働者派遣法 OR 業務委託 OR フリーランス法 改正 OR 勧告 企業 対応 [日付]
```

取得元: 厚生労働省、公正取引委員会、個人情報保護委員会、経済産業省、デジタル庁の一次発表。

カードの書き方:
- 概要には、何が、いつから、誰に適用されるかを書く
- 勧告や処分の記事は、違反の内容と人数や金額を発表のとおりに書く
- マクロ経済、内閣人事、人的資本開示、賃上げ政策は採らない

## Section 9: 育成とマネジメントの型（0〜1枚、月曜は2枚まで）

ラベル: `育成`

```
"delegation" OR "decision criteria" OR "strategy communication" manager research [日付]
"junior engineers" AI onboarding OR apprenticeship OR career ladder [日付]
"tech lead" OR "staff engineer" role AI agents [日付]
若手エンジニア 育成 AI時代 OR テックリード 育成 OR プロダクトエンジニア 要件定義 [日付]
```

取得元:
- Harvard Business Review（hbr.org、dhbr.diamond.jp）、MIT Sloan Management Review
- LeadDev、martinfowler.com、国内のEMやVPoEの発信

月曜に確かめるニュースレター（過去1週間分）:

| ソース | URL |
|--------|-----|
| The Pragmatic Engineer | newsletter.pragmaticengineer.com |
| Lenny's Newsletter | lennysnewsletter.com |
| One Useful Thing | oneusefulthing.org |
| platformengineering.org | platformengineering.org/blog |

カードの書き方:
- 題材は3つだけ（任せ方と方針の示し方、ジュニアとテックリードの育成、要件定義やプロダクト判断を担う育成）。当たらない記事は採らない
- 概要には、枠組みの項目か調査の数字を入れる
- 有料記事は公開部分だけを要約し、その旨を書く。英語の記事は日本語で要約する

## Kawanoピックアップ — Xブックマーク収集

Step 2.5 で使用するXブックマーク取得コマンド：

```bash
# 直近30件のブックマークを取得（JSON形式）
~/.local/bin/twitter bookmarks --max 30 --json

# 日付フィルタリング（前日以降）
~/.local/bin/twitter bookmarks --max 30 --json | jq '[.data[] | select(.time >= "YYYY-MM-DDT00:00:00Z")]'

# コンパクト表示（LLMコンテキスト節約）
~/.local/bin/twitter -c bookmarks --max 30
```

選定基準：
- ブックマーク日時が **当日または前日** のものを対象とする
- 投稿本文に含まれるURLを優先的に抽出し、WebFetch/WebSearchで内容を確認する
- X投稿そのものがコンテンツの場合（スレッド・長文等）は投稿URLをソースリンクとして使用する
- 重複URL（Slack DM側にも同じURLがある場合）は1件に統合する

注意：
- `~/.local/bin/twitter` はフルパスで指定する（PATH未設定のため）
- 認証はブラウザCookieから自動取得（Chrome/Arc等でx.comにログイン済みであること）

## Freshness Filtering

**記事の鮮度は優先基準で、採否を決める唯一の基準ではない。**

- **最優先**: 24時間以内に公開された記事
- **優先**: 1週間以内の記事（Section 2 と Section 4 は2週間以内）
- **使ってよい**: 目安を超える記事も、定量データ、分析の深さ、新規性があれば採用できる。公開日を必ず明記し、何が新しく採用に値するかを概要で一言添える
- **禁止**: 既報の完全な再掲と重複（過去7日分のダイジェストと照合して除く）

1. 検索語に当日の日付を必ず入れる
2. 公開日が明示されていない記事は採用しない。ページの「確認日」や「更新日」を公開日として扱わない
3. 元記事の日付を必ず目視確認する
4. 古い話に新しい続報がある場合は、両方の日付を書き「続報」タグを付ける
5. 調査の一次発表が目安より前で、新しい報道を受けて採る場合は、発表日と採った理由を概要に書く

## Quality Criteria

- **Quantitative data**: 具体的な数字が1〜2個以上ある
- **Named sources**: 発言者、公式の発表、調査の主体が特定できる
- **Relevance**: 9つの節の採る基準（SKILL.md）のどれかに当たる
- **Analytical depth**: 見出しだけでなく、手順、体制、条件が読める
