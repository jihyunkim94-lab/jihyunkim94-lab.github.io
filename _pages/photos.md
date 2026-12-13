---
layout: page
permalink: /photos/
title: Photos
description:
nav: true
nav_order: 6
---
<style>
/* 사이트 공통 디자인 (assets/kimlab/kimlab.css) — 반드시 이 블록의 첫 줄 */
@import url("/assets/kimlab/kimlab.css?v=20261212b");

/* ===== Photos 전용 — 연도 라벨(.ph-year) 스타일은 공통 파일에서 ===== */
.ph-year:first-of-type { margin-top: 0.4rem !important; }
.ph-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem 1.4rem;
  margin-bottom: 0.5rem;
}
/* 사진이 한 장 / 두 장인 해 — 크기 상한 */
.ph-grid:has(> .ph-item:only-child) { grid-template-columns: minmax(0, 320px); }
.ph-grid:has(> .ph-item:nth-child(2):last-child) { grid-template-columns: repeat(2, minmax(0, 320px)); }
/* YAML 에서 wide: true 를 준 사진은 두 칸 차지 */
.ph-item.is-wide { grid-column: span 2; }

.ph-item { margin: 0; }
.ph-item img {
  width: 100%;
  aspect-ratio: 4 / 3;            /* YAML 의 ratio 값이 있으면 그것으로 덮어씀 */
  object-fit: cover;
  object-position: center;
  border-radius: 8px;             /* Home 논문 이미지 · Research 그림과 같은 둥글기 (각지게: 0) */
  box-shadow:
    0 0 0 1px var(--k-line),
    0 10px 28px -14px rgba(0, 0, 0, 0.28);
  display: block;
  cursor: zoom-in;
  transition: opacity 0.25s ease;
}
html[data-theme="dark"] .ph-item img {
  box-shadow:
    0 0 0 1px rgba(252, 252, 252, 0.12),
    0 12px 32px -14px rgba(0, 0, 0, 0.7);
}
.ph-item img:hover { opacity: 0.88; }
.ph-item figcaption {
  margin-top: 0.7rem;
  font-size: 0.9rem;
  line-height: 1.5;
  overflow-wrap: break-word;
  word-break: break-word;
}
.ph-item .ph-cap { display: block; font-weight: 500; color: var(--k-text); }
.ph-item .ph-date {
  display: block;
  margin-top: 0.25rem;
  font-size: 0.82rem;
  font-weight: 400;
  color: var(--k-mute);
}
.ph-empty { font-size: 0.95rem; color: var(--k-mute); margin-top: 1rem; }

/* 확대 보기 */
.ph-lightbox {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: none;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 1rem;
  padding: 2.5rem;
  background: rgba(12, 12, 12, 0.94);
  cursor: zoom-out;
}
.ph-lightbox.on { display: flex; }
.ph-lightbox .ph-lb-img { max-width: 92vw; max-height: 78vh; object-fit: contain; border-radius: 8px; }
.ph-lightbox .ph-lb-cap {
  color: #FCFCFC;
  font-size: 0.92rem;
  font-weight: 500;
  text-align: center;
  max-width: 70ch;
  line-height: 1.6;
}
.ph-lightbox .ph-lb-close {
  position: absolute;
  top: 1rem;
  right: 1.4rem;
  color: #FCFCFC;
  font-size: 1.6rem;
  font-weight: 300;
  line-height: 1;
  background: none;
  border: none;
  cursor: pointer;
  opacity: 0.7;
}
.ph-lightbox .ph-lb-close:hover { opacity: 1; }
@media (max-width: 700px) {
  .ph-grid { grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 1.4rem 0.8rem; }
  .ph-grid:has(> .ph-item:only-child),
  .ph-grid:has(> .ph-item:nth-child(2):last-child) { grid-template-columns: minmax(0, 1fr); }
  .ph-item.is-wide { grid-column: span 1; }
}
@media (prefers-reduced-motion: reduce) { .ph-item img { transition: none; } }
</style>
{% assign gallery = site.data.gallery %}
{% if gallery and gallery.size > 0 %}
  {% assign photos = gallery | sort: "date" | reverse %}
  {% assign years = photos | group_by_exp: "p", "p.date | date: '%Y'" %}
  {% for yr in years %}
  <div class="ph-year">{{ yr.name }}</div>
  <div class="ph-grid">
    {% for p in yr.items %}
    <figure class="ph-item{% if p.wide %} is-wide{% endif %}">
      <img src="{{ '/assets/img/gallery/' | append: p.image | relative_url }}"
           alt="{{ p.caption | default: 'Kim Lab photo' }}"
           data-caption="{{ p.caption }}"
           {% if p.ratio or p.focus %}style="{% if p.ratio %}aspect-ratio: {{ p.ratio }};{% endif %}{% if p.focus %}object-position: {{ p.focus }};{% endif %}"{% endif %}
           loading="lazy">
      <figcaption>
        {% if p.caption %}<span class="ph-cap">{{ p.caption }}</span>{% endif %}
        {% if p.date %}<span class="ph-date">{{ p.date | date: "%b %d, %Y" }}</span>{% endif %}
      </figcaption>
    </figure>
    {% endfor %}
  </div>
  {% endfor %}
{% else %}
  <div class="ph-empty">Photos coming soon.</div>
{% endif %}
<div class="ph-lightbox" id="phLightbox">
  <button class="ph-lb-close" type="button" aria-label="close">&times;</button>
  <img class="ph-lb-img" src="data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7" alt="">
  <div class="ph-lb-cap"></div>
</div>
<script>
(function () {
  var box = document.getElementById("phLightbox");
  if (!box) return;
  var boxImg = box.querySelector(".ph-lb-img");
  var boxCap = box.querySelector(".ph-lb-cap");
  var blank = boxImg.getAttribute("src");
  document.querySelectorAll(".ph-item img").forEach(function (img) {
    img.addEventListener("click", function () {
      boxImg.src = img.src;
      boxImg.alt = img.alt;
      boxCap.textContent = img.dataset.caption || "";
      box.classList.add("on");
      document.body.style.overflow = "hidden";
    });
  });
  function close() {
    box.classList.remove("on");
    boxImg.src = blank;
    document.body.style.overflow = "";
  }
  box.addEventListener("click", close);
  document.addEventListener("keydown", function (e) {
    if (e.key === "Escape" && box.classList.contains("on")) close();
  });
})();
</script>
