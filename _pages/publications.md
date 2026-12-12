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

/* 아주대 이후 논문 경계 — 해당 논문 아래 선 위에 작은 라벨
   (경계 번호·문구는 아래 <script> 의 ERA_FROM / ERA_LABEL 에서 수정) */
.publications ol.bibliography > li[data-era] {
  border-bottom: 1px solid var(--k-line-strong);
  padding-bottom: 2rem !important;            /* 라벨 위 간격 */
}
.publications ol.bibliography > li[data-era] + li { padding-top: 2.2rem !important; }   /* 라벨 아래 간격 */
.publications ol.bibliography > li[data-era] + li[data-num]::before { top: 2.35rem; }  /* 번호를 제목 줄에 맞춤 */
.publications ol.bibliography > li[data-era]::after {
  content: attr(data-era);
  position: absolute;
  left: 0;
  bottom: 0;
  transform: translateY(50%);
  padding: 0 0.65rem 0 0;
  background: var(--global-bg-color);
  font-size: 0.8rem;
  font-weight: 500;
  letter-spacing: -0.005em;
  line-height: 1.4;
  color: var(--k-sub);
}

/* 맨 위 범례 († 공동 제1저자 · * 교신저자) — Home 의 Selected publications 와 같은 모양 */
.pub-note-top { margin: -1.4rem 0 1rem 0 !important; }

/* 연도 라벨 사이 간격 */
.publications h2.bibliography:first-child { margin-top: 0.4rem !important; }

@media (max-width: 700px) {
  .publications ol.bibliography > li { padding-left: 2.2rem !important; }
  .publications ol.bibliography > li[data-era]::after { font-size: 0.74rem; }
  .publications ol.bibliography > li[data-era] { padding-bottom: 1.6rem !important; }
  .publications ol.bibliography > li[data-era] + li { padding-top: 1.8rem !important; }
  .publications ol.bibliography > li[data-era] + li[data-num]::before { top: 1.95rem; }
  .publications ol.bibliography > li[data-num]::before { width: 1.6rem; font-size: 0.76rem; }
}
</style>

<div class="pub-note pub-note-top">&dagger; These authors contributed equally. &nbsp;&nbsp;* Corresponding author.</div>

<div class="publications">
{% bibliography %}
</div>

<script>
(function () {
  // 표지 논문(Cover) 표시 — papers.bib 의 논문 키를 적으면 제목 끝에 Cover 표시가 붙음
  // (Home: about.md / Publications: publications.md 두 곳의 목록을 같게 유지)
  // CV 의 "Highlighted in (Front/Back) Cover Image" 7편
  var COVERS = [
    "min2026indium",          // Adv. Funct. Mater. 2026 — Front cover
    "kim2026multilevel",      // Adv. Opt. Mater. 2026 — Front cover
    "kwak2025orthogonal",     // Nat. Electron. 2025 — Front cover
    "yun2022bluephotodetector", // Adv. Mater. 2022 — Front cover
    "cho2022ptnanoflowers",   // Small Sci. 2022 — Front cover
    "kim2022allsolution",     // Adv. Mater. 2022 — Back cover
    "kim2022areaselective"    // Nano Lett. 2022 — Cover
  ];
  function addCovers() {
    COVERS.forEach(function (key) {
      var el = document.getElementById(key);
      var li = el && el.closest("li");
      var title = li && li.querySelector(".title");
      if (!title || title.querySelector(".pub-cover")) return;
      var tag = document.createElement("span");
      tag.className = "pub-cover";
      tag.textContent = "Cover";
      title.appendChild(tag);
    });
  }

  function run() {
    var root = document.querySelector(".publications");
    if (!root) return;
    var items = Array.prototype.slice.call(root.querySelectorAll("ol.bibliography > li"));
    var n = items.length;
    items.forEach(function (li, i) { li.setAttribute("data-num", n - i); });

    // 아주대 이후 논문 경계: ERA_FROM 번 논문 아래에 라벨 표시
    var ERA_FROM = 43;
    var ERA_LABEL = "\u2191  Kim Lab \u00b7 Ajou University";
    var first = root.querySelector('ol.bibliography > li[data-num="' + ERA_FROM + '"]');
    if (first) first.setAttribute("data-era", ERA_LABEL);

    addCovers();
  }
  if (document.readyState === "loading") document.addEventListener("DOMContentLoaded", run);
  else run();
})();
</script>
