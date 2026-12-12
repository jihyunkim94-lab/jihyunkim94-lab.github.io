---
layout: page
permalink: /people/
title: Team
nav: true
nav_order: 2
---
<style>
/* 사이트 공통 디자인 (assets/kimlab/kimlab.css) — 반드시 이 블록의 첫 줄 */
@import url("/assets/kimlab/kimlab.css?v=20261212b");

/* ===== Team 전용 ===== */

/* 대분류 라벨(.tm-group) 스타일은 공통 파일에서 — 첫 라벨만 위 여백/선 제거 */
.tm-group.first {
  border-top: none !important;
  padding-top: 0 !important;
  margin-top: 0.4rem !important;
}
.tm-note {
  font-size: 0.98rem;
  line-height: 1.5;
  color: var(--k-mute);
  margin: 0;
}

/* ===== PI 헤더: 이름 ~ 연락처 + 사진 =====
   사진 높이는 텍스트 블록을 따라가고, top 값으로 위치만 조정 */
.pi-header {
  display: flex;
  align-items: stretch;
  justify-content: space-between;
  gap: 2rem;
  margin-bottom: 1.4rem;
}
.pi-header-text { flex: 1 1 auto; min-width: 0; }
.pi-photo-wrap {
  flex: 0 0 auto;
  align-self: stretch;
  aspect-ratio: 1 / 1;              /* 원형 사진 */
  height: auto;
  max-height: 160px;
  min-height: 120px;
  margin-right: 0;                  /* 오른쪽 끝을 Home 슬라이더와 같은 선에 */
  position: relative;
  top: -0.3rem;
  border-radius: 50%;               /* 각진 사진으로 바꾸려면 0 */
  overflow: hidden;
  background-color: var(--global-bg-color);
}
.pi-photo {
  width: 100%;
  height: 100%;
  display: block;
  object-fit: cover;
  object-position: center 25%;
}
.pi-namerow { display: flex; align-items: baseline; gap: 1.1rem; margin-bottom: 0.45rem; flex-wrap: wrap; }
.pi-name {
  font-size: 1.38rem;               /* Inter Bold — 크기는 이전(1.5rem)보다 살짝 작게 */
  font-weight: 700;
  letter-spacing: -0.025em;
  line-height: 1.2;
  margin: 0;
  color: var(--k-text);
}
/* CV · Scholar — 아이콘 대신 텍스트 링크 */
.pi-links { display: flex; align-items: baseline; gap: 1rem; }
.pi-links a {
  font-size: 0.86rem;
  font-weight: 500;
  letter-spacing: -0.005em;
  line-height: 1.4;
  color: var(--k-text) !important;
  text-decoration: none !important;
  border-bottom: 1px solid currentColor;
  padding-bottom: 1px;
  transition: opacity 0.15s ease;
}
.pi-links a:hover { opacity: 0.5; }
.pi-role { font-size: 1rem; line-height: 1.55; margin-bottom: 1rem; color: var(--k-sub); }
.pi-contact { font-size: 1rem; line-height: 1.6; margin-bottom: 0; color: var(--k-text); }
.pi-contact + .pi-contact { margin-top: 0.15rem; }
.pi-contact .label {
  display: inline-block;
  width: 64px;
  font-size: 0.88rem;
  font-weight: 500;
  color: var(--k-mute);
}
/* 한글은 자간을 좁히고 한 단계 굵게 */
.pi-kr { letter-spacing: -0.025em; font-weight: 500; }

/* ===== 이력 표 — 글자 크기·날짜 열 너비를 News 와 같게 ===== */
.pi-table { width: 100%; border-collapse: collapse; font-size: 0.98rem; }
.pi-table td {
  padding: 0.4rem 0;
  vertical-align: top;
  border: none;
  line-height: 1.55;
  color: var(--k-text);
}
.pi-table td.when {
  width: 156px;
  white-space: nowrap;
  padding-right: 1rem;
  font-size: 0.88rem;
  font-weight: 500;
  font-variant-numeric: tabular-nums;
  padding-top: 0.47rem;
}
.pi-end { clear: both; }

/* 지도교수 표기 — 이름은 포인트 컬러(본인 이름과 같은 보라) */
.pi-adv { font-size: 0.88rem; white-space: nowrap; color: var(--k-mute); }
.pi-adv a {
  color: var(--k-accent) !important;
  font-weight: 500;
  text-decoration: none !important;
  transition: opacity 0.15s ease;
}
.pi-adv a:hover { opacity: 0.6; text-decoration: underline !important; text-underline-offset: 2px; }

/* Open Positions 본문 */
.tm-body { font-size: 1rem; line-height: 1.75; color: var(--k-text); }

/* ===== 모바일: 배치는 그대로, 크기만 축소 ===== */
@media (max-width: 700px) {
  .pi-header { gap: 1rem; margin-bottom: 1.1rem; }
  .pi-photo-wrap { max-height: 130px; min-height: 96px; margin-right: 0; top: -0.2rem; }
  .pi-name { font-size: 1.2rem; }
  .pi-namerow { gap: 0.8rem; }
  .pi-role { font-size: 0.92rem; line-height: 1.45; margin-bottom: 0.7rem; }
  .pi-contact { font-size: 0.92rem; }
  .pi-contact .label { width: 56px; font-size: 0.82rem; }
  .pi-table { font-size: 0.9rem; }
  .pi-table td.when { width: 118px; font-size: 0.82rem; padding-right: 0.7rem; }
  .pi-adv { display: block; margin-top: 0.1rem; white-space: normal; font-size: 0.82rem; }
  .tm-body { font-size: 0.95rem; }
  .tm-note { font-size: 0.92rem; }
}
</style>

<div class="tm-group first">Principal investigator</div>

<div class="pi-header">
  <div class="pi-header-text">
    <div class="pi-namerow">
      <span class="pi-name">Jihyun Kim, Ph.D.</span>
      <span class="pi-links">
        <a href="{{ '/assets/pdf/CV_JIHYUN_KIM.pdf' | relative_url }}" target="_blank" title="Curriculum Vitae">CV</a>
        <a href="https://scholar.google.com/citations?hl=ko&user=68-RYuUAAAAJ" target="_blank" title="Google Scholar">Google Scholar</a>
      </span>
    </div>
    <div class="pi-role">
      Assistant Professor<br>
      Dept. of Intelligence Semiconductor Engineering, Ajou University
    </div>
    <div class="pi-contact">
      <span class="label">Email</span> <a href="mailto:jhkim94@ajou.ac.kr">jhkim94@ajou.ac.kr</a>
    </div>
    <div class="pi-contact">
      <span class="label">Office</span> <span class="pi-kr">에너지센터 213호</span>
    </div>
  </div>
  <div class="pi-photo-wrap">
    <img class="pi-photo" src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Jihyun Kim">
  </div>
</div>

<div class="pi-section">Professional position</div>
<table class="pi-table">
  <tr>
    <td class="when">2026.09 – Present</td>
    <td>Assistant Professor, Department of Intelligence Semiconductor Engineering, Ajou University, Republic of Korea</td>
  </tr>
  <tr>
    <td class="when">2025.09 – 2026.08</td>
    <td>Postdoctoral Fellow, Research Laboratory of Electronics, Massachusetts Institute of Technology, United States
      <span class="pi-adv">(Advisor: <a href="https://sites.google.com/view/scheema/home" target="_blank" rel="noopener noreferrer">Prof. Suraj Cheema</a>)</span></td>
  </tr>
  <tr>
    <td class="when">2025.03 – 2025.08</td>
    <td>Postdoctoral Fellow, Department of Chemical and Biomolecular Engineering, Yonsei University, Republic of Korea
      <span class="pi-adv">(Advisor: <a href="https://sites.google.com/yonsei.ac.kr/mfmp/home" target="_blank" rel="noopener noreferrer">Prof. Joohoon Kang</a>)</span></td>
  </tr>
</table>

<div class="pi-section">Education</div>
<table class="pi-table">
  <tr>
    <td class="when">2019.03 – 2025.02</td>
    <td>M.S. &amp; Ph.D., Department of Advanced Materials Science and Engineering, Sungkyunkwan University, Republic of Korea
      <span class="pi-adv">(Advisor: <a href="https://sites.google.com/yonsei.ac.kr/mfmp/home" target="_blank" rel="noopener noreferrer">Prof. Joohoon Kang</a>)</span></td>
  </tr>
  <tr>
    <td class="when">2013.03 – 2019.02</td>
    <td>B.S., School of Chemical Engineering, Sungkyunkwan University, Republic of Korea</td>
  </tr>
</table>

<div class="pi-end"></div>

<div class="tm-group">Graduate students</div>
<div class="tm-note">Recruiting — see Open positions below.</div>

<div class="tm-group">Undergraduate researchers</div>
<div class="tm-note">Recruiting — see Open positions below.</div>

<div class="tm-group">Open positions</div>

<div class="tm-body">
Kim Lab is recruiting <strong>graduate students</strong> (M.S. / Ph.D.) and <strong>undergraduate interns</strong> starting September 2026. We welcome students with backgrounds in electrical engineering, materials science, chemical engineering, chemistry, or physics — and, more importantly, a willingness to learn what they do not yet know.
</div>
