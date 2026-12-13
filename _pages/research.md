---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 3
---

{% raw %}
<style>
/* 사이트 공통 디자인 (assets/kimlab/kimlab.css) — 반드시 이 블록의 첫 줄 */
@import url("/assets/kimlab/kimlab.css?v=20261212b");

/* ===== Research 전용 ===== */

/* 장 제목 — 번호(01)는 작은 라벨로 위에
   크기·굵기는 Team 이름(Jihyun Kim, Ph.D.)과 동일: 1.38rem · Inter Bold */
h2.rs-sec {
  font-size: 1.38rem !important;
  font-weight: 700 !important;
  letter-spacing: -0.025em !important;
  line-height: 1.25 !important;
  color: var(--k-text) !important;
  border-top: 1px solid var(--k-line-strong) !important;
  padding-top: 1rem !important;
  margin: 3.4rem 0 1.3rem 0 !important;
  clear: both;
}
h2.rs-sec.first {
  border-top: none !important;
  padding-top: 0 !important;
  margin-top: 0.4rem !important;
}
h2.rs-sec .num {
  display: block;
  font-size: 0.82rem;
  font-weight: 500;
  letter-spacing: 0.04em;
  font-variant-numeric: tabular-nums;
  color: var(--k-mute);
  margin: 0 0 0.55rem 0;
}

/* 섹션 그림 — 본문 첫 줄에 맞춰 오른쪽
   Home 논문 이미지와 같은 처리: 둥근 모서리 + 얇은 테두리선 + 아주 옅은 그림자
   · 둥글기: border-radius (더 둥글게 10px / 각지게 0)
   · 크기를 키우려면 두 값을 같은 비율로 (예: 320px / 390px)      */
.rs-fig {
  float: right;
  width: fit-content;
  max-width: 280px;
  margin: 0.3rem 0 1.2rem 2rem;
  border-radius: 8px;
  overflow: hidden;
  line-height: 0;
  background-color: #FFFFFF;
  box-shadow:
    0 0 0 1px var(--k-line),
    0 10px 28px -14px rgba(0, 0, 0, 0.28);
}
html[data-theme="dark"] .rs-fig {
  box-shadow:
    0 0 0 1px rgba(252, 252, 252, 0.12),
    0 12px 32px -14px rgba(0, 0, 0, 0.7);
}
.rs-fig img {
  display: block;
  width: auto;
  height: auto;
  max-width: 280px;
  max-height: 340px;
}

/* 본문 */
.rs-prose p {
  font-size: 1rem;
  line-height: 1.75;
  margin: 0 0 1.1rem 0;
  color: var(--k-text);
}
.rs-lede { font-weight: 500; }
.rs-prose sup { font-size: 0.66em; line-height: 0; }
.rs-prose sup a {
  color: var(--k-mute) !important;
  text-decoration: none !important;
  font-variant-numeric: tabular-nums;
  font-weight: 500;
  padding: 0 0.05em;
}
.rs-prose sup a:hover { color: var(--k-text) !important; }

/* References */
.rs-refnote {
  font-size: 0.8rem;
  line-height: 1.5;
  color: var(--k-mute);
  margin: -0.4rem 0 0.9rem 0;
}
ol.rs-refs {
  margin: 0;
  padding-left: 1.6em;
  font-size: 0.86rem;
  line-height: 1.65;
  color: var(--k-sub);
}
ol.rs-refs li { margin-bottom: 0.55em; scroll-margin-top: 5rem; }
ol.rs-refs li::marker { color: var(--k-mute); font-variant-numeric: tabular-nums; }
ol.rs-refs .self { font-weight: 600; color: var(--k-text); }
ol.rs-refs .eq { font-size: 0.85em; vertical-align: super; line-height: 0; }

@media (max-width: 1000px) {
  .rs-fig { max-width: 235px; margin-left: 1.6rem; }
  .rs-fig img { max-width: 235px; max-height: 290px; }
}
@media (max-width: 700px) {
  h2.rs-sec { font-size: 1.2rem !important; margin: 2.6rem 0 1rem 0 !important; }
  .rs-prose p { font-size: 0.95rem; }
  ol.rs-refs { font-size: 0.82rem; }
  .rs-fig { float: none; width: fit-content; max-width: 100%; margin: 0.5rem auto 1.4rem auto; }
  .rs-fig img { max-width: 100%; max-height: 250px; }
}
</style>
{% endraw %}

<div class="rs-prose">
  <h2 class="rs-sec first">Vision</h2>
  <p>Computing is spreading from the Internet of Things toward an Internet of Everything, and silicon cannot follow it everywhere. A silicon chip takes a long time and enormous cost to bring into production, and it has to be built on a rigid surface &mdash; a poor fit for surfaces that bend, or for devices meant to be ubiquitous, item-level consumer electronics.</p>
  <p class="rs-lede">We build the technology that fills that gap: low-cost, high-performance electronics and intelligent sensors that can be made quickly, over large areas, and on almost any surface. Our approach starts with the material and works upward, in three stages.</p>

  <h2 class="rs-sec"><span class="num">01</span>Design the material</h2>
  <figure class="rs-fig">
    <img src="{{ '/assets/img/01-material.png' | relative_url }}" alt="Solution-processed van der Waals inks and controlled-composition dielectric" loading="lazy">
  </figure>
  <p>Every electronic device is built from three kinds of materials: conductors that carry current, semiconductors that switch it, and insulators that block it. We design and synthesize all three ourselves as nanomaterials, and our goal is to engineer their properties at the atomic scale.</p>
  <p>For example, controlling the stoichiometry, ion incorporation, and composition of a dielectric layer<sup><a href="#r1">1</a>&ndash;<a href="#r3">3</a></sup>, or the defect density and heterojunction design of a semiconducting channel<sup><a href="#r4">4</a>,<a href="#r5">5</a></sup>, lets us tune the electrical and optical characteristics of the material itself. We are now extending this design space toward finer control &mdash; over local composition, crystalline phase, and the interfaces between layers &mdash; in order to develop exotic material properties that conventional thin films do not offer.</p>

  <h2 class="rs-sec"><span class="num">02</span>Make it at scale</h2>
  <figure class="rs-fig">
    <img src="{{ '/assets/img/02-scale.png' | relative_url }}" alt="Wafer-scale photopatterned van der Waals thin films" loading="lazy">
  </figure>
  <p>A material is only useful if it can be produced uniformly and reproducibly across an entire wafer. To achieve this, we first disperse atomically thin (van der Waals) materials into high-quality inks with a variety of electronic properties<sup><a href="#r5">5</a></sup>. These inks can be integrated into a range of solution-based processes, including spin-coating, slot-die printing, and inkjet printing<sup><a href="#r2">2</a>,<a href="#r6">6</a></sup>, which makes the platform low-cost and scalable, with deposition completed across a full wafer in a matter of seconds. Together, these steps let us produce high-quality van der Waals thin films over wafer-scale areas.</p>
  <p>Printing covers flat surfaces well, and some applications additionally require integration into three-dimensional structures, capacitors being one example. For these, we use atomic layer deposition to grow the designed material one atomic layer at a time, so that it conforms to deep, high-aspect-ratio trenches<sup><a href="#r3">3</a></sup>. Printing for planar, large-area integration and ALD for three-dimensional integration together provide the process building blocks that a printed electronics platform requires.</p>

  <h2 class="rs-sec"><span class="num">03</span>Build the device</h2>
  <figure class="rs-fig">
    <img src="{{ '/assets/img/03-device.png' | relative_url }}" alt="Transistor arrays and a high-aspect-ratio capacitor structure" loading="lazy">
  </figure>
  <p>Using these scalable films, we develop advanced fabrication processes, such as photopatterning<sup><a href="#r7">7</a></sup>, to build high-performance transistor and photodetector arrays over large areas<sup><a href="#r2">2</a></sup>. We also work on next-generation devices, including retina-inspired neuromorphic sensors and optoelectronic synapses<sup><a href="#r4">4</a>,<a href="#r8">8</a>,<a href="#r9">9</a></sup>, using the same printed films. These have generally been demonstrated with complex device structures such as multiple gate terminals; we obtain them from structurally simple devices instead, letting the material properties we design at the atomic scale supply the behavior that would otherwise come from the device architecture.</p>
  <p>The three-dimensional structured films then serve a different purpose: next-generation capacitors that move past the limits of planar geometry &mdash; far more active area within the same footprint, and correspondingly higher charge storage<sup><a href="#r3">3</a></sup>.</p>
  <p>Our ultimate goal is to bring these devices together into a complete device platform: switching, sensing, and storage in a single working system, built end to end from the materials and processes we develop ourselves.</p>

  <h2 class="rs-sec">Looking ahead</h2>
  <p>These three axes converge on one thing: a printed electronics platform. What the Internet of Everything needs is electronics cheap enough to put anywhere, in the right form factor, and good enough to be worth putting there. That is what we are building.</p>

  <h2 class="rs-sec">References</h2>
  <div class="rs-refnote">&dagger; These authors contributed equally.</div>
  <ol class="rs-refs">
    <li id="r1">Kim, K.<span class="eq">&dagger;</span>, <span class="self">Kim, J.</span><span class="eq">&dagger;</span> <em>et al.</em> Sub-stoichiometric zirconium oxide as a solution-processed dielectric for reconfigurable electronics. <em>Nat. Electron.</em> <strong>8</strong>, 461&ndash;473 (2025).</li>
    <li id="r2">Kwon, Y. A.<span class="eq">&dagger;</span>, <span class="self">Kim, J.</span><span class="eq">&dagger;</span> <em>et al.</em> Wafer-scale transistor arrays fabricated using slot-die printing of molybdenum disulfide and sodium-embedded alumina. <em>Nat. Electron.</em> <strong>6</strong>, 443&ndash;450 (2023).</li>
    <li id="r3">Cheema, S. S. <em>et al.</em> Giant energy storage and power density negative capacitance superlattices. <em>Nature</em> <strong>629</strong>, 803&ndash;809 (2024).</li>
    <li id="r4"><span class="self">Kim, J.</span> <em>et al.</em> Multilevel optical programming of intrinsic vacancies in solution-processed MoS<sub>2</sub> films for retinomorphic color differentiation. <em>Adv. Opt. Mater.</em> (2026).</li>
    <li id="r5"><span class="self">Kim, J.</span> <em>et al.</em> All-solution-processed van der Waals heterostructures for wafer-scale electronics. <em>Adv. Mater.</em> <strong>34</strong>, 2106110 (2022).</li>
    <li id="r6">Song, O., Rhee, D., <span class="self">Kim, J.</span> <em>et al.</em> All inkjet-printed electronics based on electrochemically exfoliated two-dimensional metal, semiconductor, and dielectric. <em>npj 2D Mater. Appl.</em> <strong>6</strong>, 64 (2022).</li>
    <li id="r7">Kwak, I. C.<span class="eq">&dagger;</span>, <span class="self">Kim, J.</span><span class="eq">&dagger;</span> <em>et al.</em> Orthogonal photopatterning of two-dimensional percolated network films for wafer-scale heterostructures. <em>Nat. Electron.</em> <strong>8</strong>, 235&ndash;243 (2025).</li>
    <li id="r8"><span class="self">Kim, J.</span> <em>et al.</em> Multicolor optoelectronic synapse enabled by photon-modulated remote doping in solution-processed van der Waals heterostructures. <em>Adv. Funct. Mater.</em> (2025).</li>
    <li id="r9">Nam, K.<span class="eq">&dagger;</span>, <span class="self">Kim, J.</span><span class="eq">&dagger;</span>, Ji, S.<span class="eq">&dagger;</span> <em>et al.</em> Light-induced field-tunneling synapses in solution-processed van der Waals heterostructures for scalable, retina-inspired optical sensing. <em>Adv. Funct. Mater.</em> (2026).</li>
  </ol>
</div>
