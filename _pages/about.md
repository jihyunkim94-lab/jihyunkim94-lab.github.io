---
layout: about
title: Home
permalink: /
nav: false
nav_order: 1
subtitle: Department of Intelligence Semiconductor Engineering, Ajou University
news: true
selected_papers: true
social: true
announcements:
  enabled: true
  scrollable: false
  limit: 5
latest_posts:
  enabled: false
---
<style>
/* 사이트 공통 디자인 (assets/kimlab/kimlab.css) — 반드시 이 블록의 첫 줄 */
@import url("/assets/kimlab/kimlab.css?v=20261212b");

/* ===== Home 전용 ===== */

/* 소개 문단 */
.kimlab-text p {
  font-size: 1rem;
  line-height: 1.75;
  margin: 0 0 1.1rem 0;
  color: var(--k-text);
}
.kimlab-text p strong { font-weight: 600; }

/* 슬라이더 — margin 첫 값(-120px)이 높이를 결정 (더 올리려면 -140px) */
.kimlab-intro::after { content: ""; display: block; clear: both; }
.kimlab-slider { float: right; width: 300px; max-width: 100%; margin: -120px 0 1.5rem 2.4rem; }
.kimlab-slides { display: grid; }
.kimlab-slide {
  grid-area: 1 / 1;
  visibility: hidden;
  opacity: 0;
  transition: opacity 0.45s ease;
  pointer-events: none;
}
.kimlab-slide.active { visibility: visible; opacity: 1; pointer-events: auto; }
/* 논문 이미지 — 살짝 둥근 모서리 + 얇은 테두리선 + 아주 옅은 그림자
   · 둥글기: border-radius (예전 값 6px / 더 둥글게 10px / 각지게 0)
   · 테두리선: 흰 논문 페이지의 가장자리를 배경과 구분
   · 그림자를 빼려면 box-shadow 의 두 번째 값(0 10px …)을 지우면 됨 */
.kimlab-slide img {
  width: 100%;
  aspect-ratio: 1 / 1.386;
  object-fit: cover;
  object-position: top center;
  border-radius: 8px;
  box-shadow:
    0 0 0 1px var(--k-line),
    0 10px 28px -14px rgba(0, 0, 0, 0.28);
  display: block;
}
html[data-theme="dark"] .kimlab-slide img {
  box-shadow:
    0 0 0 1px rgba(252, 252, 252, 0.12),
    0 12px 32px -14px rgba(0, 0, 0, 0.7);
}
.kimlab-cap { font-size: 0.82rem; line-height: 1.45; margin-top: 0.75rem; color: var(--k-text); }
.kimlab-cap .tag {
  display: block;
  font-size: 0.76rem;
  font-weight: 500;
  letter-spacing: 0;
  color: var(--k-mute);
  margin-bottom: 0.3rem;
}
.kimlab-cap .ttl { font-weight: 500; }
.kimlab-cap .src { color: var(--k-sub); }

/* 슬라이더 조작부 — 테두리 없는 화살표 + 얇은 막대 표시 */
.kimlab-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 0.8rem;
  padding-top: 0.6rem;
  border-top: 1px solid var(--k-line);
}
.kimlab-btn {
  border: none;
  background: transparent;
  color: var(--k-text);
  padding: 0.1rem 0;
  font-size: 0.95rem;
  line-height: 1;
  cursor: pointer;
  transition: opacity 0.15s ease;
}
.kimlab-btn:hover { opacity: 0.45; }
.kimlab-dots { display: flex; gap: 0.35rem; align-items: center; }
.kimlab-dot {
  width: 14px;
  height: 1px;
  border-radius: 0;
  background: var(--k-line-strong);
  opacity: 0.3;
  cursor: pointer;
  transition: opacity 0.2s ease, width 0.2s ease;
}
.kimlab-dot.on { opacity: 1; width: 22px; }

/* 모바일 — 소개 글 먼저, 슬라이더 다음 */
@media (max-width: 768px) {
  .kimlab-intro { display: flex; flex-direction: column; }
  .kimlab-text { order: 1; }
  .kimlab-slider {
    order: 2;
    float: none;
    width: 100%;
    max-width: 320px;
    margin: 1.8rem auto 0.5rem auto;
  }
  .kimlab-text p { font-size: 0.95rem; }
}
@media (prefers-reduced-motion: reduce) {
  .kimlab-slide, .kimlab-dot { transition: none; }
}
</style>

<div class="kimlab-intro">

  <div class="kimlab-slider">
    <div class="kimlab-slides">
      <div class="kimlab-slide active">
        <img src="{{ '/assets/img/featured/paper1.png' | relative_url }}" alt="">
        <div class="kimlab-cap">
          <span class="tag">Featured work</span>
          <span class="ttl">Sub-stoichiometric zirconium oxide as a solution-processed dielectric for reconfigurable electronics</span><br>
          <span class="src"><em>Nature Electronics</em> 8, 461–473 (2025)</span>
        </div>
      </div>
      <div class="kimlab-slide">
        <img src="{{ '/assets/img/featured/paper2.png' | relative_url }}" alt="">
        <div class="kimlab-cap">
          <span class="tag">Cover article</span>
          <span class="ttl">Orthogonal photopatterning of two-dimensional percolated network films for wafer-scale heterostructures</span><br>
          <span class="src"><em>Nature Electronics</em> — March 2025 cover</span>
        </div>
      </div>
      <div class="kimlab-slide">
        <img src="{{ '/assets/img/featured/paper3.png' | relative_url }}" alt="">
        <div class="kimlab-cap">
          <span class="tag">Featured work</span>
          <span class="ttl">Orthogonal photopatterning of two-dimensional percolated network films for wafer-scale heterostructures</span><br>
          <span class="src"><em>Nature Electronics</em> 8, 235–243 (2025)</span>
        </div>
      </div>
      <div class="kimlab-slide">
        <img src="{{ '/assets/img/featured/paper4.png' | relative_url }}" alt="">
        <div class="kimlab-cap">
          <span class="tag">Featured work</span>
          <span class="ttl">Wafer-scale transistor arrays fabricated using slot-die printing of molybdenum disulfide and sodium-embedded alumina</span><br>
          <span class="src"><em>Nature Electronics</em> 6, 443–450 (2023)</span>
        </div>
      </div>
      <div class="kimlab-slide">
        <img src="{{ '/assets/img/featured/paper5.png' | relative_url }}" alt="">
        <div class="kimlab-cap">
          <span class="tag">Cover article</span>
          <span class="ttl">All-solution-processed van der Waals heterostructures for wafer-scale electronics</span><br>
          <span class="src"><em>Advanced Materials</em> — 2022 cover</span>
        </div>
      </div>
    </div>
    <div class="kimlab-nav">
      <button class="kimlab-btn kimlab-prev" aria-label="previous">&larr;</button>
      <div class="kimlab-dots">
        <span class="kimlab-dot on"></span><span class="kimlab-dot"></span><span class="kimlab-dot"></span><span class="kimlab-dot"></span><span class="kimlab-dot"></span>
      </div>
      <button class="kimlab-btn kimlab-next" aria-label="next">&rarr;</button>
    </div>
  </div>

  <div class="kimlab-text">
    <p>Kim Lab designs materials at the <strong>atomic scale</strong> and engineers them into <strong>scalable, reproducible platforms</strong> for next-generation electronics.</p>
    <p>Our guiding question: how do we translate control at the level of individual atomic layers into materials that can be made reliably, repeatedly, and at scale — and what devices become possible once we can? Answering it means working across materials characterizations, thin-film engineering, and device physics.</p>
    <p>We are always looking for curious students who want to build things that do not exist yet.</p>
  </div>

</div>

<div style="clear: both;"></div>

<script>
(function () {
  var root = document.querySelector(".kimlab-slider");
  if (!root) return;
  var slides = root.querySelectorAll(".kimlab-slide");
  var dots = root.querySelectorAll(".kimlab-dot");
  var i = 0;
  function show(n) {
    i = (n + slides.length) % slides.length;
    slides.forEach(function (s, k) { s.classList.toggle("active", k === i); });
    dots.forEach(function (d, k) { d.classList.toggle("on", k === i); });
  }
  root.querySelector(".kimlab-prev").addEventListener("click", function () { show(i - 1); });
  root.querySelector(".kimlab-next").addEventListener("click", function () { show(i + 1); });
  dots.forEach(function (d, k) { d.addEventListener("click", function () { show(k); }); });
  setInterval(function () { show(i + 1); }, 6000);
})();
</script>

<script>
(function () {
  function addBrand() {
    var nav = document.querySelector("#navbar") || document.querySelector("nav.navbar");
    if (!nav) return;
    if (nav.querySelector(".navbar-brand")) return;
    var host = nav.querySelector(".container")
            || nav.querySelector(".container-fluid")
            || nav;
    var a = document.createElement("a");
    a.className = "navbar-brand title font-weight-lighter";
    a.href = "{{ '/' | relative_url }}";
    a.textContent = "{{ site.title | default: 'Kim Lab' }}";
    host.insertBefore(a, host.firstChild);
  }
  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", addBrand);
  } else {
    addBrand();
  }
})();
</script>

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

  // "selected publications" 목록 위에 공동 제1저자 범례를 삽입
  function addPubNote() {
    var pubs = document.querySelector(".publications");
    if (!pubs || document.querySelector(".pub-note")) return;
    var note = document.createElement("div");
    note.className = "pub-note";
    note.innerHTML = "\u2020 These authors contributed equally. &nbsp;&nbsp;* Corresponding author.";
    pubs.parentNode.insertBefore(note, pubs);
  }
  function runPubs() { addPubNote(); addCovers(); }
  if (document.readyState === "loading") {
    document.addEventListener("DOMContentLoaded", runPubs);
  } else {
    runPubs();
  }
})();
</script>
