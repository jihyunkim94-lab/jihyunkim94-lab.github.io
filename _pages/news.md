---
layout: page
permalink: /news/
title: News
description: Updates from Kim Lab
nav: true
nav_order: 5
---
<style>
/* 사이트 공통 디자인 (assets/kimlab/kimlab.css) — 반드시 이 블록의 첫 줄 */
@import url("/assets/kimlab/kimlab.css?v=20261212");

/* ===== News 전용 — 연도 라벨(.nw-year) 스타일은 공통 파일에서 ===== */
.nw-list { margin-top: 0; }
.nw-list .nw-year:first-child { margin-top: 0.4rem !important; }
.nw-row {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
  padding: 0.8rem 0;
  border-bottom: 1px solid var(--k-line);
  font-size: 0.9rem;
  line-height: 1.6;
}
.nw-row .when {
  flex: 0 0 130px;
  white-space: nowrap;
  padding-top: 0.15rem;
  font-size: 0.66rem;
  font-weight: 500;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  font-variant-numeric: tabular-nums;
  color: var(--k-sub);
}
.nw-row .what {
  flex: 1 1 auto;
  min-width: 0;
  color: var(--k-text);
  overflow-wrap: break-word;
  word-break: break-word;
}
.nw-row .what p { margin: 0; }
.nw-empty { font-size: 0.88rem; color: var(--k-mute); margin-top: 1rem; }
@media (max-width: 700px) {
  .nw-row { flex-direction: column; gap: 0.25rem; padding: 0.75rem 0; font-size: 0.86rem; }
  .nw-row .when { flex: none; padding-top: 0; font-size: 0.62rem; }
}
</style>

<div class="nw-list">
{% assign items = site.news | sort: "date" | reverse %}
{% if items.size == 0 %}
  <div class="nw-empty">No news yet.</div>
{% else %}
  {% assign current_year = "" %}
  {% for item in items %}
    {% assign y = item.date | date: "%Y" %}
    {% if y != current_year %}
      {% assign current_year = y %}
      <div class="nw-year">{{ y }}</div>
    {% endif %}
    <div class="nw-row">
      <div class="when">{{ item.date | date: "%b %d, %Y" }}</div>
      <div class="what">
        {% if item.inline %}
          {{ item.content | markdownify | remove: "<p>" | remove: "</p>" }}
        {% else %}
          <a href="{{ item.url | relative_url }}">{{ item.title }}</a>
        {% endif %}
      </div>
    </div>
  {% endfor %}
{% endif %}
</div>
