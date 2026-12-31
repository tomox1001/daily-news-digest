# HTML Structure Reference

## Overview

This document describes the exact HTML structure for the news digest output. The output is a single self-contained HTML file with embedded CSS (no external dependencies except Google Fonts).

## File Structure

```
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>Daily News Digest — [DATE]</title>
  <style>[CSS from assets/template.css]</style>
</head>
<body>
  <header class="hero">...</header>
  <main class="container">
    <section class="top-picks">...</section>   [今日の3本]
    <!-- SECTION 1: 開発プロセスのAIネイティブ化 -->        [2 cards]
    <!-- SECTION 2: 原価と外部委託費の最適化 -->           [1–2 cards]
    <!-- SECTION 3: AX支援 ｜ 他社の商材と顧客の事例 -->    [1–2 cards]
    <!-- SECTION 4: AI活用の原理原則 -->                   [0–1 card]
    <!-- SECTION 5: 対応が要るモデルとツールの変更 -->      [0–1 card]
    <!-- SECTION 6: AIセキュリティ -->                     [0–1 card]
    <!-- SECTION 7: 国内企業動向 -->                       [0–1 card]
    <!-- SECTION 8: 政策・規制 -->                         [0–1 card]
    <!-- SECTION 9: 育成とマネジメントの型 -->              [0–1 card, Mon: up to 2]
  </main>
  <footer class="footer">...</footer>
</body>
</html>
```

## Hero Header

```html
<header class="hero">
  <div class="hero-content">
    <div class="hero-badge">
      <span class="pulse"></span>
      DAILY INTELLIGENCE BRIEF
    </div>
    <h1>News Digest</h1>
    <p class="date">[YYYY]年[M]月[D]日（[曜日]）｜ 開発プロセス × 原価 × AX支援 × AI活用の原理原則 × セキュリティ × 国内企業動向 × 政策・規制 × 育成</p>
  </div>
</header>
```

市場指標の帯（market-strip）は2026-12-31に廃止した。ヒーローヘッダーに入れない。

## 今日の3本

`<main class="container">` の先頭、最初の節の前に置く。その日の判断に使える順に3本を選ぶ（選び方は SKILL.md Step 3）。

```html
<section class="top-picks">
  <h2>今日の3本</h2>
  <ol>
    <li><a href="#card-[NN]">[カードの見出し]</a><span>[先に読む理由を1文]</span></li>
    <li><a href="#card-[NN]">[カードの見出し]</a><span>[先に読む理由を1文]</span></li>
    <li><a href="#card-[NN]">[カードの見出し]</a><span>[先に読む理由を1文]</span></li>
  </ol>
</section>
```

- リンク先は本文のカードの `id`（`card-01` の形）。カードの `<article class="news-card" id="card-[NN]">` に `id="card-[NN]"` を付ける
- カードが3枚に満たない日は、ある枚数だけ並べる
- 理由の1文に社内の固有名や個人名を書かない

## Section Header

```html
<!-- SECTION N: [Section Title] -->
<div class="section-header">
  <div class="section-icon" style="background: var(--gradient-N);">[EMOJI]</div>
  <div>
    <h2>[Section Title in Japanese]</h2>
    <span class="sub">[English subtitle] — [Date range] Sources</span>
  </div>
</div>
```

Section assignments (this order is fixed and intentional):

| # | Section | Gradient | Emoji | Tag Classes |
|---|---------|----------|-------|-------------|
| 1 | 開発プロセスのAIネイティブ化 | gradient-1 | 🛠️ | tag-tech, tag-research |
| 2 | 原価と外部委託費の最適化 | gradient-2 | 💴 | tag-market, tag-research |
| 3 | AX支援 ｜ 他社の商材と顧客の事例 | gradient-3 | 🧭 | tag-market, tag-research |
| 4 | AI活用の原理原則 | gradient-4 | 📐 | tag-research, tag-tech |
| 5 | 対応が要るモデルとツールの変更 | gradient-1 | ⏰ | tag-breaking, tag-tech |
| 6 | AIセキュリティ | gradient-2 | 🛡️ | tag-breaking, tag-tech |
| 7 | 国内企業動向 | gradient-1 | 🏢 | tag-market, tag-breaking |
| 8 | 政策・規制 | gradient-2 | 🌏 | tag-policy |
| 9 | 育成とマネジメントの型 | gradient-3 | 📚 | tag-hr, tag-research |

（2026-12-31更新: 14節を9節に組み替えた。番号は表示順。SKILL.md の節の表が正本。0枚の節は見出しごと省く）

## News Card

```html
<article class="news-card" id="card-[NN]">
  <div class="card-accent" style="background: var(--gradient-N);"></div>
  <span class="number">[01–10]</span>
  <div class="card-tag [tag-class]">[EMOJI] [Date]</div>
  <h3>[Headline in Japanese]</h3>
  <p class="summary">
    [3–5 sentence summary with <strong> tags on key data points and phrases]
  </p>
  <div class="metrics">
    <!-- 2–4 metric pills -->
    <div class="metric">
      <span class="metric-label">[Label]</span>
      <span class="metric-value [up|down]">[Value]</span>
    </div>
  </div>
  <div class="impact-grid">
    <div class="impact-box lm-impact">
      <div class="impact-label">📊 判断への接続</div>
      <p class="impact-text"><strong>[ラベル]</strong>｜[どの判断の、何の材料になるか。1〜2文]</p>
    </div>
    <div class="impact-box hr-impact">
      <div class="impact-label">🤝 渡すなら</div>
      <p class="impact-text">[渡す先の役割]へ。添える問いは「[問いを1つ]」。</p>
    </div>
  </div>
  <div class="card-footer">
    <a class="source-link" href="[URL]" target="_blank">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M18 13v6a2 2 0 01-2 2H5a2 2 0 01-2-2V8a2 2 0 012-2h6"/>
        <polyline points="15,3 21,3 21,9"/>
        <line x1="10" y1="14" x2="21" y2="3"/>
      </svg>
      [Source Name] — [Article title abbreviated] ([Date])
    </a>
    <button class="share-btn" onclick="var s=this.querySelector('span');var c=this.closest('.news-card');navigator.clipboard.writeText(c.querySelector('h3').textContent.trim()+'\n'+c.querySelector('.source-link').href).then(function(){s.textContent='✓ 完了';this.classList.add('copied');setTimeout(function(){s.textContent='コピー';this.classList.remove('copied');}.bind(this),2000);}.bind(this));"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M10 13a5 5 0 007.54.54l3-3a5 5 0 00-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 00-7.54-.54l-3 3a5 5 0 007.07 7.07l1.71-1.71"/></svg><span>コピー</span></button>
  </div>
</article>
```

### Product Hunt Card Notes

Product Hunt cards follow the same structure but with these specifics:
- Tag class: `tag-tech`
- Gradient: `gradient-4`
- Metrics should include: Upvote数, コメント数, カテゴリ, 価格モデル
- Summary should cover: what the product does, its differentiator, pricing model
- Source link should point to the Product Hunt page or the product's official site

### Tag Classes

| Tag Class | Color | Use Case |
|-----------|-------|----------|
| tag-breaking | Red | Breaking/urgent news |
| tag-market | Blue | Market/financial data |
| tag-policy | Purple | Policy/regulation |
| tag-tech | Cyan | Technology/innovation |
| tag-hr | Green | HR/labor/workforce |
| tag-research | Orange | Research/reports |

### Gradient Assignments

Vary gradients across cards for visual diversity:
- gradient-1: Blue → Purple (primary, AI/tech)
- gradient-2: Orange → Red (alerts, market, BPO)
- gradient-3: Green → Cyan (positive, growth, enterprise)
- gradient-4: Purple → Red (policy, Product Hunt)

### Impact Analysis Boxes

EVERY card must have both impact boxes (CSS classes `lm-impact` / `hr-impact` are unchanged; the labels and content rules changed on 2026-12-31):
1. **判断への接続** (lm-impact): 先頭に SKILL.md Step 0 のラベル（`原価` / `AX` / `開発プロセス` / `AI活用の基準` / `セキュリティ統括` / `育成` / `結節`）を `<strong>` で置き、どの判断の、何の材料になるかを1〜2文で書く。使える場面がなければ「参考」と書いて終える
2. **渡すなら** (hr-impact): 渡す先の役割（原価の担当、AXの納品の担当、AXの営業に関わる人、開発プロセスの担当、CSIRT、育成の担当、AI研修を設計する人）と、渡すときに添える問いを1つ書く。個人名は書かない。渡す先がなければ「手元で使う記事」と書き、何に使うかを1文で添える

Do not write「注目すべき」「重要である」「〜すべき」「〜の検討が急務」— these hide who changes what. 打ち手はダイジェストが決めない。「会議で共有する」「1枚添える」のような定型の打ち手は書かない。

Example:
```html
<p class="impact-text"><strong>原価</strong>｜AIの利用料は、課金方式が変わった時点で棚卸しの基準が要ることを示す。やめる基準を持つ会社が17%という数字は、棚卸しを先に行う理由の説明に使える。</p>
<p class="impact-text">原価の担当へ。添える問いは「残す基準を、利用回数と成果のどちらで決めるか」。</p>
```

公開ページのため、分析ボックスに顧客名・メンバー名・内部の価格や数値目標・社内コード名を書かない（SKILL.md Step 0 の「公開ページに書かない情報」を参照）。

```html
```

### Metrics Pills

Each card should have 2–4 metrics. Guidelines:
- Use specific numbers from the article
- Add "up" or "down" class to metric-value when directional
- Keep labels short (3–5 characters Japanese, or abbreviated English)
- Values should be formatted consistently (use ¥, $, %, etc.)

## Footer

```html
<footer class="footer">
  <div class="disclaimer">
    <p style="margin-bottom: 12px; color: var(--text); font-weight: 600; font-size: 14px;">
      Daily Intelligence Brief
    </p>
    <p>本レポートは公開情報源に基づくAI生成サマリーであり、
    投資助言や法的助言を構成するものではありません。
    正確性については各出典をご確認ください。</p>
    <p style="margin-top: 12px; opacity: 0.5;">
      Generated by Claude — [YYYY]年[M]月[D]日 — For internal use
    </p>
  </div>
</footer>
```

## Content Guidelines

### Language
- Headlines: Japanese
- Summaries: Japanese (with English terms/names kept as-is)
- Impact analysis: Japanese
- Source links: Match the original article language
- Metric labels: Japanese or abbreviated English

### Writing Style
- Summaries should be dense with data points, not vague
- Use bold (`<strong>`) for: dollar amounts, percentages, key statistics, company names in context, key phrases
- Each summary should tell a complete story in 3–5 sentences
- Impact boxes should be actionable, not just descriptive

### Card Count
- Target: 8 cards, maximum 10 (SKILL.md の節の表が正本)
- Section 1: 2 / Section 2: 1–2 / Section 3: 1–2 / Section 4: 週2〜3 / Sections 5, 6, 8: 0–1 / Section 7: 1（なければ0）/ Section 9: 0–1（月曜は2まで）
- 裏取りできる記事がない節は0枚にし、枚数を埋めない

### Card Numbering
- Cards are numbered sequentially 01–10 across all sections
- Section 1 starts at 01, Section 2 continues from where Section 1 ended, etc.
- The number appears as a large watermark in the top-right corner of each card
- Section comments in HTML follow the pattern: `<!-- SECTION N: [Title] -->`
- Card comments follow the pattern: `<!-- Card N: [Title] -->`
