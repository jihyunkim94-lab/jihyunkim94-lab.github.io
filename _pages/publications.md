---
layout: page
permalink: /publications/
title: Publications
nav: true
nav_order: 4
---

<style>
/* 사이트 공통 디자인 (assets/kimlab/kimlab.css) — 반드시 이 블록의 첫 줄 */
@import url("/assets/kimlab/kimlab.css?v=20261212b");

/* ===== Publications 전용 — 논문 목록 스타일은 공통 파일에서 ===== */

/* 논문 번호 (자동 계산) — 왼쪽 열 */
.publications ol.bibliography > li { position: relative; padding-left: 3rem !important; }
.publications ol.bibliography > li[data-num]::before {
  content: attr(data-num);
  position: absolute;
  left: 0;
  top: 1.2rem;
  width: 2rem;
  font-size: 0.82rem;
  font-weight: 500;
  letter-spacing: 0;
  font-variant-numeric: tabular-nums;
  color: var(--k-mute);
}
.publications ol.bibliography > li:first-child[data-num]::before { top: 0.36rem; }

/* accepted / in press 표시 */
.publications .periodical + .periodical {
  font-size: 0.82rem !important;
  font-weight: 500 !important;
  font-style: italic;
  color: var(--k-mute) !important;
  margin-top: 0.15rem;
}
.publications .periodical + .periodical::first-letter { text-transform: uppercase; }  /* accepted → Accepted */
.publications .periodical:empty { display: none; }

/* 연도 라벨 사이 간격 */
.publications h2.bibliography:first-child { margin-top: 0.4rem !important; }

@media (max-width: 700px) {
  .publications ol.bibliography > li { padding-left: 2.2rem !important; }
  .publications ol.bibliography > li[data-num]::before { width: 1.6rem; font-size: 0.76rem; }
}
</style>

<div class="publications">
{% bibliography %}
</div>

<script>
(function () {
  function run() {
    var root = document.querySelector(".publications");
    if (!root) return;
    var items = Array.prototype.slice.call(root.querySelectorAll("ol.bibliography > li"));
    var n = items.length;
    items.forEach(function (li, i) { li.setAttribute("data-num", n - i); });
  }
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", run);
  else run();
})();
</script>
