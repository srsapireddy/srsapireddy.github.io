---
title: "Research"
layout: single
permalink: /research/
author_profile: true
---

<style>

/* Uniform research image dimensions */
.research-wrap .r-photo {
  position: relative !important;
  width: 100% !important;
  height: 250px !important;
  aspect-ratio: unset !important;
  overflow: hidden !important;
  border-radius: 13px;
}

.research-wrap .r-photo img {
  position: absolute !important;
  inset: 0;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  max-height: none !important;
  object-fit: cover !important;
  object-position: center !important;
  margin: 0 !important;
}
  
.research-wrap{
  --blue:#1a73e8; --blue2:#0b5bd3; --isu:#DC143C; --navy:#0b1f44;
  --ink:#20304a; --muted:#5f6e82; --border:rgba(26,115,232,.17);
  --soft:#f4f8ff; --shadow:0 12px 32px rgba(11,31,68,.09);
  --radius:18px; color:var(--ink); min-width:0; line-height:1.65;
  animation:researchReveal .65s ease-out;
}
.research-wrap *,.research-wrap *::before,.research-wrap *::after{box-sizing:border-box}
.research-wrap a{color:var(--blue2);text-decoration:none}
.research-wrap a:hover{text-decoration:underline}
.research-wrap a:focus-visible,.research-wrap summary:focus-visible{outline:3px solid var(--blue);outline-offset:4px}
.research-wrap h1,.research-wrap h2,.research-wrap h3,.research-wrap p{margin-top:0}
.research-wrap h1,.research-wrap h2,.research-wrap h3{color:var(--navy)}
@keyframes researchReveal{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:translateY(0)}}
.research-wrap .r-hero{position:relative;isolation:isolate;overflow:hidden;
  display:grid;grid-template-columns:minmax(0,1.2fr) minmax(0,.8fr);
  align-items:center;gap:1.5rem;min-height:320px;padding:2rem;
  border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow);
  background:radial-gradient(circle at 86% 24%,rgba(220,20,60,.10),transparent 38%),linear-gradient(140deg,#e8f2ff,#fff 62%);
  margin-bottom:1.25rem;
}
.r-hero::before{content:"";position:absolute;z-index:-1;inset:0;opacity:.65;pointer-events:none;
  background-image:linear-gradient(rgba(26,115,232,.055) 1px,transparent 1px),linear-gradient(90deg,rgba(26,115,232,.055) 1px,transparent 1px);background-size:32px 32px}
.r-kicker{display:inline-flex;align-items:center;gap:.45rem;margin:0 0 .9rem;font-size:.73rem;font-weight:850;color:var(--isu);letter-spacing:.045em;text-transform:uppercase}
.r-kicker::before{content:"";height:8px;width:8px;border-radius:50%;background:var(--isu);box-shadow:0 0 0 4px rgba(220,20,60,.09)}
.r-hero h1{margin:0 0 .85rem;font-size:clamp(1.8rem,4.4vw,2.85rem);line-height:1.08;letter-spacing:-.045em;font-weight:850}
.r-hero h1 strong{color:var(--blue2);font-weight:850}
.r-hero p{font-size:.94rem;line-height:1.68;color:#334962;margin:0 0 1rem}
.r-actions{display:flex;flex-wrap:wrap;gap:.55rem}
.research-wrap .r-btn{display:inline-flex;align-items:center;justify-content:center;padding:.61rem .86rem;line-height:1.35;font-size:.86rem;font-weight:780;color:#fff;background:var(--blue2);border:1px solid var(--blue2);border-radius:10px;box-shadow:0 3px 10px rgba(11,91,211,.16);transition:transform .2s,background .2s;text-decoration:none}
.research-wrap .r-btn:hover{transform:translateY(-2px);background:#084bb0}
.research-wrap .r-btn.secondary{background:white;color:var(--blue2);border-color:var(--border);box-shadow:none}
.research-wrap .r-btn.secondary:hover{background:#eff6ff}
.r-mosaic{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:6px;padding:7px;background:#fff;border:1px solid var(--border);border-radius:16px;box-shadow:var(--shadow);transform:rotate(-2deg);min-width:0}
.r-mosaic>div{position:relative;overflow:hidden;min-width:0;border-radius:10px;background:#e8f1fb;aspect-ratio:1.17}
.r-mosaic img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .4s}
.r-mosaic>div:hover img{transform:scale(1.06)}
.r-mosaic-caption{text-align:center;margin-top:.7rem;font-size:.67rem;color:var(--muted);line-height:1.4}
.r-spotlight{display:flex;align-items:center;gap:.9rem;margin:0 0 1.4rem;padding:.85rem 1rem;background:#fff;border:1px solid var(--border);border-left:4px solid var(--isu);border-radius:12px;box-shadow:0 2px 10px rgba(0,0,0,.035)}
.r-spotlight .r-award-icon{flex-shrink:0;display:grid;place-items:center;height:38px;width:38px;background:#fff1f4;border-radius:10px;font-size:1.15rem}
.r-spotlight>div:nth-child(2){flex:1;min-width:0}
.r-spotlight-label{color:var(--isu);font-size:.75rem;font-weight:850;line-height:1.2}
.r-spotlight-title{font-size:.88rem;color:var(--navy);font-weight:800;line-height:1.45;margin-top:.2rem}
.r-spotlight a{font-weight:800;font-size:.78rem;white-space:nowrap}
.r-index{margin:0 0 1.5rem}
.r-index h2{margin:0 0 .65rem;font-size:1.2rem;letter-spacing:-.02em}
.r-navigation{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,160px),1fr));gap:.65rem}
.research-wrap .r-navcard{display:flex;flex-direction:column;justify-content:space-between;gap:.35rem;padding:1rem .85rem;border:1px solid var(--border);border-radius:13px;color:var(--navy);min-height:100px;background:linear-gradient(145deg,#fff,#f3f8ff);box-shadow:0 2px 9px rgba(11,31,68,.035);text-decoration:none;transition:transform .2s,border .2s,box-shadow .2s}
.research-wrap .r-navcard:hover{transform:translateY(-3px);box-shadow:var(--shadow);border-color:rgba(26,115,232,.4)}
.r-nav-top{display:flex;align-items:center;justify-content:space-between;gap:.5rem}
.r-nav-icon{display:grid;place-items:center;width:34px;height:34px;background:#e6f0ff;border-radius:9px;font-size:1.15rem}
.r-nav-arrow{font-size:1.1rem;color:var(--blue2)}
.r-nav-label{font-size:.85rem;font-weight:820;line-height:1.3}
.r-area{
  scroll-margin-top:2rem;margin-bottom:1.5rem;background:#fff;border:1px solid var(--border);
  border-radius:var(--radius);overflow:hidden;box-shadow:0 4px 18px rgba(11,31,68,.055);
}
.r-area-header{padding:1.3rem 1.4rem 1.05rem;border-bottom:1px solid var(--border);background:linear-gradient(110deg,#f4f8ff,#fff 75%)}
.r-area-eyebrow{display:flex;align-items:center;gap:.55rem;color:var(--blue2);font-size:.72rem;letter-spacing:.045em;text-transform:uppercase;font-weight:850;margin-bottom:.35rem}
.r-area-eyebrow::before{content:"";width:18px;height:3px;background:var(--isu);border-radius:5px}
.r-area h2{font-size:clamp(1.15rem,2.4vw,1.6rem);font-weight:850;line-height:1.22;letter-spacing:-.026em;margin:0 0 .52rem}
.r-question{color:var(--blue2);font-weight:720;font-size:.91rem;line-height:1.45;margin:0}
.r-area-body{padding:1.25rem 1.4rem 1.4rem}
.r-overview{color:#263851;font-size:.92rem;line-height:1.7;margin:0 0 1rem}
.r-tags{display:flex;flex-wrap:wrap;gap:.36rem;margin:0 0 1.15rem}
.r-tag{display:inline-flex;padding:.22rem .56rem;border:1px solid var(--border);border-radius:7px;background:var(--soft);font-size:.72rem;font-weight:740;line-height:1.45;color:#253f63}
.r-detail{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,295px),1fr));gap:1.15rem;align-items:start}
.r-media-column,.r-papers{min-width:0}
.r-figure{margin:0 0 .95rem}
.r-photo {
  position: relative;
  width: 100%;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  border-radius: 13px;
  background: #e7f0fc;
}

.r-photo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  transition: transform 0.4s ease-out;
}

.r-photo:hover img {
  transform: scale(1.035);
}
.r-figure figcaption{margin-top:.42rem;color:var(--muted);font-size:.68rem;line-height:1.45}
.r-subheading{font-size:.94rem!important;font-weight:830;line-height:1.35;margin:0 0 .5rem!important;letter-spacing:-.01em}
.r-directions{list-style:none!important;padding:0!important;margin:0 0 .8rem!important}
.r-directions li{position:relative;padding:.35rem .15rem .35rem 1rem;line-height:1.45;font-size:.83rem;color:#334962;margin:0}
.r-directions li::before{content:"";position:absolute;left:0;top:.8rem;width:6px;height:6px;border-radius:2px;background:var(--isu)}
.r-workflow{border:1px solid var(--border);border-radius:10px;background:var(--soft);overflow:hidden}
.r-workflow summary{cursor:pointer;padding:.65rem .7rem;font-weight:790;font-size:.78rem;line-height:1.45;color:var(--blue2);list-style-position:inside}
.r-workflow[open] summary{border-bottom:1px solid var(--border)}
.r-flow{display:grid;gap:5px;padding:.65rem}
.r-node{position:relative;display:grid;grid-template-columns:24px 1fr;align-items:center;gap:.55rem;padding:.55rem;background:#fff;border:1px solid var(--border);border-radius:8px}
.r-node>span{background:#e9f2ff;border-radius:50%;display:grid;place-items:center;width:24px;height:24px;font-size:.75rem;font-weight:850;color:var(--blue2)}
.r-node strong{display:block;color:var(--navy);font-size:.77rem;line-height:1.3}
.r-node small{display:block;color:var(--muted);font-size:.68rem;line-height:1.4;margin-top:.1rem}
.r-paper-heading{display:flex;align-items:start;gap:.5rem;justify-content:space-between;padding-bottom:.5rem;border-bottom:1px solid var(--border);margin-bottom:.2rem}
.r-paper-heading h3{margin:0!important}
.r-paper-heading a{font-size:.73rem;white-space:nowrap;font-weight:760}
.r-paper{padding:.82rem .12rem .82rem .65rem;border-bottom:1px solid #e6edf6;position:relative;min-width:0}
.r-paper:last-child{border-bottom:0}
.r-paper::before{content:"";position:absolute;left:0;top:.95rem;height:13px;width:3px;background:var(--blue);border-radius:9px}
.r-paper.award::before{background:var(--isu)}
.r-paper-title{display:block;color:var(--navy);font-size:.87rem;font-weight:800;line-height:1.37;overflow-wrap:anywhere;margin-bottom:.28rem}
.r-paper-meta{font-size:.74rem;color:var(--muted);line-height:1.45}
.r-paper-bottom{display:flex;align-items:center;gap:.5rem;flex-wrap:wrap;margin-top:.42rem}
.r-status{font-weight:800;border-radius:5px;padding:.15rem .37rem;font-size:.66rem;line-height:1.35;background:#edf5ff;border:1px solid var(--border);color:#1755a0}
.r-status.award,.r-status.accepted{background:#fff0f3;border-color:rgba(220,20,60,.2);color:#b61839}
.r-status.planned{background:#fff6e8;border-color:#edd8a5;color:#735000}
.research-wrap .r-paper-link{font-size:.73rem;font-weight:800;white-space:nowrap;color:var(--blue2)}
.r-broader{margin-bottom:1.5rem;padding:1.35rem;border:1px solid var(--border);border-radius:var(--radius);background:#fff;box-shadow:0 3px 14px rgba(11,31,68,.045)}
.r-broader h2{font-size:1.25rem;font-weight:850;line-height:1.35;margin:0 0 1rem;letter-spacing:-.02em}
.r-subgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr));gap:.75rem}
.r-subcard{padding:.9rem .9rem .55rem;min-width:0;border:1px solid var(--border);border-radius:12px;background:linear-gradient(145deg,#fff,#f7fbff)}
.r-subcard h3{font-size:.92rem;font-weight:800;line-height:1.35;margin:0 0 .45rem}
.r-subcard p{font-size:.8rem;line-height:1.55;color:#3a4c63;margin:0 0 .3rem}
.r-subcard .r-paper{padding-bottom:.2rem}
.r-footer{position:relative;overflow:hidden;padding:1.5rem;background:linear-gradient(135deg,#0b1f44,#173f78);border:1px solid #153961;border-radius:var(--radius);color:#e5efff;box-shadow:var(--shadow)}
.r-footer::after{content:"";position:absolute;pointer-events:none;right:-55px;bottom:-115px;width:245px;height:245px;border:1px solid rgba(255,255,255,.16);border-radius:50%;box-shadow:0 0 0 32px rgba(255,255,255,.035),0 0 0 64px rgba(255,255,255,.025)}
.r-footer h2{font-size:1.3rem;line-height:1.35;font-weight:850;color:#fff;margin:0 0 .55rem!important}
.r-footer p{position:relative;z-index:1;font-size:.93rem;color:#e4eeff;margin:0 0 1rem;line-height:1.65;max-width:70ch}
.r-footer .r-actions{position:relative;z-index:1}
.r-footer .r-btn{background:#fff;color:#0b387c;border-color:#fff}
.r-footer .r-btn:hover{background:#e5f0ff}
.r-footer .r-btn.secondary{background:transparent;color:#fff;border-color:#c3d8f7}
.r-footer .r-btn.secondary:hover{background:rgba(255,255,255,.14)}
@media(max-width:820px){
  .research-wrap .r-hero{grid-template-columns:1fr 0.75fr;gap:1rem;padding:1.5rem}
  .r-hero h1{font-size:2rem}
}
@media(max-width:620px){
  .research-wrap .r-hero{grid-template-columns:1fr;padding:1.2rem;gap:1rem}
  .r-hero h1{font-size:1.92rem}
  .r-mosaic{max-width:420px;transform:none}
  .r-mosaic>div{aspect-ratio:1.55}
  .r-spotlight{align-items:flex-start;flex-wrap:wrap;gap:.55rem;padding:.8rem}
  .r-spotlight .r-award-icon{height:30px;width:30px}
  .r-spotlight>a{margin-left:2.2rem}
  .r-navigation{grid-template-columns:repeat(2,minmax(0,1fr))}
  .r-area-header,.r-area-body,.r-broader,.r-footer{padding:1rem}
  .r-area-header h2{font-size:1.22rem}
  .r-paper-heading{flex-wrap:wrap}
}
@media(max-width:340px){.r-navigation{grid-template-columns:1fr}}
@media(prefers-reduced-motion:reduce){.research-wrap,.research-wrap *{animation:none!important;transition:none!important}}

/* Animated research keyword strip */
.r-tags {
  width: 100%;
  overflow: hidden;
  display: block;
  padding: 12px 0;
  border-radius: 12px;
  background: linear-gradient(
    90deg, #f0f6ff, #ffffff, #fff1f4
  );
}

.r-tag-track {
  display: flex;
  width: max-content;
  min-width: 200%;
  animation: researchScroll 24s linear infinite;
}

.r-tag-group {
  display: flex;
  flex: 1 0 auto;
  justify-content: space-around;
  gap: 12px;
  padding-right: 12px;
}

.r-tag {
  white-space: nowrap;
  padding: 8px 16px;
  border-radius: 30px;
  font-size: 0.85rem;
  font-weight: 750;
  border: none;
  box-shadow: 0 3px 8px rgba(0,0,0,0.08);
}

.r-tag:nth-child(4n+1) {
  background: #dbeafe;
  color: #1d4ed8;
}

.r-tag:nth-child(4n+2) {
  background: #ffe4e6;
  color: #be123c;
}

.r-tag:nth-child(4n+3) {
  background: #ede9fe;
  color: #6d28d9;
}

.r-tag:nth-child(4n+4) {
  background: #ccfbf1;
  color: #0f766e;
}

@keyframes researchScroll {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

.r-tags:hover .r-tag-track {
  animation-play-state: paused;
}

@media (prefers-reduced-motion: reduce) {
  .r-tag-track {
    animation: none;
    width: 100%;
    min-width: 0;
  }

  .r-tag-group {
    flex-wrap: wrap;
  }

  .r-tag-group[aria-hidden="true"] {
    display: none;
  }
}

.research-wrap .r-footer {
  background: linear-gradient(135deg, #CE1126, #850C20);
  border: none;
  border-radius: 16px;
  padding: 1.5rem;
  box-shadow: 0 6px 20px rgba(206,17,38,0.18);
}

.research-wrap .r-footer h2 {
  color: #ffffff;
  font-size: 1.3rem;
}

.research-wrap .r-footer p {
  color: #fff5f5;
}

.research-wrap .r-footer .r-btn {
  background: #ffffff;
  color: #CE1126;
  border: 1px solid #ffffff;
}

.research-wrap .r-footer .r-btn.secondary {
  background: transparent;
  color: #ffffff;
  border: 1px solid #ffffff;
}

/* Scrolling research navigation */
.r-nav-viewport {
  width: 100%;
  overflow: hidden;
  padding: 10px 0;
}

.research-wrap .r-navigation {
  display: flex;
  width: max-content;
  min-width: 200%;
  gap: 0;
  animation: navScroll 28s linear infinite;
}

.r-nav-group {
  display: flex;
  flex: 1 0 auto;
  gap: 14px;
  padding-right: 14px;
  justify-content: space-around;
}

.research-wrap .r-navcard {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: flex-start;
  gap: 12px;
  width: 220px;
  min-height: 85px;
  padding: 14px;
  border-radius: 12px;
  border: 1px solid rgba(206,17,38,0.2);
  border-bottom: 3px solid #CE1126;
  background: linear-gradient(135deg, #ffffff, #fff3f5);
  box-shadow: 0 4px 10px rgba(0,0,0,0.06);
}

.research-wrap .r-nav-icon {
  flex-shrink: 0;
  width: 42px;
  height: 42px;
  background: #fbe4e8;
  border-radius: 10px;
}

.research-wrap .r-nav-arrow {
  display: none;
}

@keyframes navScroll {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

.r-nav-viewport:hover .r-navigation,
.r-nav-viewport:focus-within .r-navigation {
  animation-play-state: paused;
}

@media (prefers-reduced-motion: reduce) {
  .research-wrap .r-navigation {
    animation: none;
    min-width: 0;
    width: 100%;
  }

  .r-nav-group {
    flex-wrap: wrap;
  }

  .r-nav-group[aria-hidden="true"] {
    display: none;
  }
}
  
</style>

<div class="research-wrap" id="research-top">
  <header class="r-hero">
    <div>
      <div class="r-kicker">Research · Electrical and Computer Engineering</div>
      <h1>Intelligent systems.<br><strong>From signals to hardware.</strong></h1>
      <p>My research bridges radio-frequency signal processing, machine learning, VLSI and circuit design, and secure intelligent systems. I investigate efficient, interpretable, and reliable methods that account for real-world computing and communication constraints.</p>
      <div class="r-actions">
        <a class="r-btn" href="/publications/">View publications ↗</a>
        <a class="r-btn secondary" href="https://scholar.google.com/citations?user=08fgpdIAAAAJ" target="_blank" rel="noopener noreferrer">Google Scholar</a>
        <a class="r-btn secondary" href="https://orcid.org/0000-0002-9898-6810" target="_blank" rel="noopener noreferrer">ORCID</a>
      </div>
    </div>
    <div>
      <div class="r-mosaic" aria-label="Illustrative imagery of four research themes"><div><img src="/images/rf-signal-intelligence.png" alt="Software-defined radio instrumentation and spectrum analysis on an electronics bench" loading="eager" decoding="async"></div><div><img src="/images/hardware-aware-ai.png" alt="Close-up of a processor and embedded AI circuit board" loading="eager" decoding="async"></div><div><img src="/images/circuits-wireless-hardware.png" alt="Precision RF cables and circuit hardware on a laboratory test bench" loading="eager" decoding="async"></div><div><img src="/images/secure-intelligent-systems.png" alt="Networked IoT hardware and an illustrative analysis display" loading="eager" decoding="async"></div></div>
      <div class="r-mosaic-caption">Illustrative imagery of the research themes</div>
    </div>
  </header>

  <aside class="r-spotlight" aria-label="Research recognition">
    <div class="r-award-icon" aria-hidden="true">🏆</div>
    <div><div class="r-spotlight-label">Best Paper Award · IEEE RFCoN 2025</div><div class="r-spotlight-title">Revisiting R: Statistical Envelope Analysis for Lightweight RF Modulation Classification</div></div>
    <a href="https://doi.org/10.1109/RFCoN62306.2025.11085271" target="_blank" rel="noopener noreferrer">Read paper ↗</a>
  </aside>

<nav class="r-index" aria-label="Explore research areas">
  <h2>Research Areas</h2>

  <div class="r-nav-viewport">
    <div class="r-navigation">

      <div class="r-nav-group">

        <a class="r-navcard" href="#rf-intelligence">
          <span class="r-nav-icon">📡</span>
          <span class="r-nav-label">RF Signal Intelligence</span>
        </a>

        <a class="r-navcard" href="#hardware-ai">
          <span class="r-nav-icon">🧠</span>
          <span class="r-nav-label">Hardware-Aware AI</span>
        </a>

        <a class="r-navcard" href="#circuits-hardware">
          <span class="r-nav-icon">⚙️</span>
          <span class="r-nav-label">Circuits &amp; Wireless Hardware</span>
        </a>

        <a class="r-navcard" href="#secure-systems">
          <span class="r-nav-icon">🛡️</span>
          <span class="r-nav-label">Secure Intelligent Systems</span>
        </a>

      </div>

      <div class="r-nav-group" aria-hidden="true">

        <a class="r-navcard" href="#rf-intelligence" tabindex="-1">
          <span class="r-nav-icon">📡</span>
          <span class="r-nav-label">RF Signal Intelligence</span>
        </a>

        <a class="r-navcard" href="#hardware-ai" tabindex="-1">
          <span class="r-nav-icon">🧠</span>
          <span class="r-nav-label">Hardware-Aware AI</span>
        </a>

        <a class="r-navcard" href="#circuits-hardware" tabindex="-1">
          <span class="r-nav-icon">⚙️</span>
          <span class="r-nav-label">Circuits &amp; Wireless Hardware</span>
        </a>

        <a class="r-navcard" href="#secure-systems" tabindex="-1">
          <span class="r-nav-icon">🛡️</span>
          <span class="r-nav-label">Secure Intelligent Systems</span>
        </a>

      </div>

    </div>
  </div>
</nav>


  <section class="r-area" id="rf-intelligence" aria-labelledby="rf-intelligence-title">
    <header class="r-area-header">
      <div class="r-area-eyebrow">RF Signal Intelligence</div>
      <h2 id="rf-intelligence-title">RF Signal Intelligence &amp; Modulation Classification</h2>
      <p class="r-question">How can wireless signals be recognized reliably with minimal computational overhead?</p>
    </header>
    <div class="r-area-body">
      <p class="r-overview">My research investigates lightweight, interpretable methods for identifying radio-frequency signals under practical wireless conditions. Rather than relying exclusively on large neural networks, this work explores statistical properties of signal envelopes and resource-efficient feature representations, including R-value and bin-based approaches. The goal is to understand the relationship between observation duration, classification robustness, interference, and computational cost, and to translate signal-processing methods into practical low-power classifiers.</p>
      <div class="r-tags">
  <div class="r-tag-track">

    <div class="r-tag-group">
      <span class="r-tag">Envelope Statistics</span>
      <span class="r-tag">R-Value Features</span>
      <span class="r-tag">Lightweight Classification</span>
      <span class="r-tag">Signal Robustness</span>
    </div>

    <div class="r-tag-group" aria-hidden="true">
      <span class="r-tag">Envelope Statistics</span>
      <span class="r-tag">R-Value Features</span>
      <span class="r-tag">Lightweight Classification</span>
      <span class="r-tag">Signal Robustness</span>
    </div>

  </div>
</div>
      <div class="r-detail">
        <div class="r-media-column">
          <figure class="r-figure">
            <div class="r-photo"><img src="/images/rf-signal-intelligence.png" alt="Software-defined radio instrumentation and spectrum analysis on an electronics bench" loading="lazy" decoding="async"></div>
          </figure>
          <h3 class="r-subheading">Research directions</h3>
          <ul class="r-directions"><li>Resource-efficient feature extraction and classification</li><li>Observation-duration and interference-aware evaluation</li><li>Hardware-aware benchmarking of RF classifiers</li></ul>
          <details class="r-workflow">
            <summary>Explore the conceptual research workflow</summary>
            <div class="r-flow"><div class="r-node"><span>1</span><div><strong>RF signal</strong><small>Sampled wireless waveform</small></div></div><div class="r-node"><span>2</span><div><strong>Feature extraction</strong><small>Envelope statistics · R-value · binning</small></div></div><div class="r-node"><span>3</span><div><strong>Lightweight decision</strong><small>Statistical or learned classifier</small></div></div><div class="r-node"><span>4</span><div><strong>Evaluation</strong><small>Accuracy · observation length · efficiency</small></div></div></div>
          </details>
        </div>
        <div class="r-papers">
          <div class="r-paper-heading"><h3 class="r-subheading">Relevant publications</h3><a href="/publications/">Full list ↗</a></div>
          <div class="r-paper accepted">
      <span class="r-paper-title">Rethinking R: Observation Duration and Robustness in Lightweight RF Modulation Classification</span>
      <div class="r-paper-meta">IEEE CCWC · 2027</div>
      <div class="r-paper-bottom"><span class="r-status accepted">Accepted</span><a class="r-paper-link" href="/publications/">Details ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">Bin-Based R: Resource-Efficient RF Modulation Classification Using Envelope Statistics</span>
      <div class="r-paper-meta">IEEE SoutheastCon · 2026</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.1109/SoutheastCon63549.2026.11476603" target="_blank" rel="noopener noreferrer" aria-label="DOI: Bin-Based R: Resource-Efficient RF Modulation Classification Using Envelope Statistics">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/C3.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: Bin-Based R: Resource-Efficient RF Modulation Classification Using Envelope Statistics">PDF ↗</a></div>
    </div>
<div class="r-paper award">
      <span class="r-paper-title">Revisiting R: Statistical Envelope Analysis for Lightweight RF Modulation Classification</span>
      <div class="r-paper-meta">IEEE RFCoN · 2025</div>
      <div class="r-paper-bottom"><span class="r-status award">Published · Best Paper Award</span><a class="r-paper-link" href="https://doi.org/10.1109/RFCoN62306.2025.11085271" target="_blank" rel="noopener noreferrer" aria-label="DOI: Revisiting R: Statistical Envelope Analysis for Lightweight RF Modulation Classification">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/C1.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: Revisiting R: Statistical Envelope Analysis for Lightweight RF Modulation Classification">PDF ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">Hardware-Aware Deep Learning and Signal Processing for Low-Power RF Modulation Classification</span>
      <div class="r-paper-meta">Ph.D. dissertation · UMKC · 2025</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="/publications/">Details ↗</a></div>
    </div>
<div class="r-paper planned">
      <span class="r-paper-title">Signal Detection and Classification in the Presence of Interference</span>
      <div class="r-paper-meta">Research manuscript · 2026</div>
      <div class="r-paper-bottom"><span class="r-status planned">Planned submission</span><a class="r-paper-link" href="/publications/">Details ↗</a></div>
    </div>
        </div>
      </div>
    </div>
  </section>
  <section class="r-area" id="hardware-ai" aria-labelledby="hardware-ai-title">
    <header class="r-area-header">
      <div class="r-area-eyebrow">Hardware-Aware AI</div>
      <h2 id="hardware-ai-title">Hardware-Aware AI &amp; Efficient Intelligent Computing</h2>
      <p class="r-question">How can learning algorithms be designed with hardware and deployment constraints in mind?</p>
    </header>
    <div class="r-area-body">
      <p class="r-overview">This research explores the co-design of machine-learning algorithms and computing systems to reduce computational complexity while maintaining useful predictive performance. My work investigates piecewise and linear activation approximations, their effectiveness in recurrent neural networks, and messaging-based approaches to intelligent computing. These directions connect numerical approximation and model behavior with implementation cost, motivating efficient inference on resource-constrained platforms.</p>
      <div class="r-tags">
  <div class="r-tag-track">

    <div class="r-tag-group">
      <span class="r-tag">Activation Approximation</span>
      <span class="r-tag">LSTM Networks</span>
      <span class="r-tag">Efficient Inference</span>
      <span class="r-tag">Algorithm–Hardware Co-Design</span>
    </div>

    <div class="r-tag-group" aria-hidden="true">
      <span class="r-tag">Activation Approximation</span>
      <span class="r-tag">LSTM Networks</span>
      <span class="r-tag">Efficient Inference</span>
      <span class="r-tag">Algorithm–Hardware Co-Design</span>
    </div>

  </div>
</div>
      <div class="r-detail">
        <div class="r-media-column">
          <figure class="r-figure">
            <div class="r-photo"><img src="/images/hardware-aware-ai.png" alt="Close-up of a processor and embedded AI circuit board" loading="lazy" decoding="async"></div>
          </figure>
          <h3 class="r-subheading">Research directions</h3>
          <ul class="r-directions"><li>Hardware-friendly activation approximations</li><li>Model efficiency under resource and deployment constraints</li><li>Intelligent computing and architecture-level co-design</li></ul>
          <details class="r-workflow">
            <summary>Explore the conceptual research workflow</summary>
            <div class="r-flow"><div class="r-node"><span>1</span><div><strong>Learning model</strong><small>Neural network and activation functions</small></div></div><div class="r-node"><span>2</span><div><strong>Approximation</strong><small>Piecewise / linear activation models</small></div></div><div class="r-node"><span>3</span><div><strong>Implementation</strong><small>Compute- and hardware-aware design</small></div></div><div class="r-node"><span>4</span><div><strong>Evaluation</strong><small>Model quality · complexity · efficiency</small></div></div></div>
          </details>
        </div>
        <div class="r-papers">
          <div class="r-paper-heading"><h3 class="r-subheading">Relevant publications</h3><a href="/publications/">Full list ↗</a></div>
          <div class="r-paper ">
      <span class="r-paper-title">Simplifying Activations with Linear Approximations in Neural Networks</span>
      <div class="r-paper-meta">Memories – Materials, Devices, Circuits and Systems · 2025</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.1016/j.memori.2025.100134" target="_blank" rel="noopener noreferrer" aria-label="DOI: Simplifying Activations with Linear Approximations in Neural Networks">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/J1.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: Simplifying Activations with Linear Approximations in Neural Networks">PDF ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">On the Effectiveness of Piecewise Activation Approximations for Long-Term Short-Memory Networks</span>
      <div class="r-paper-meta">ACM GLSVLSI · 2025</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.1145/3716368.3735217" target="_blank" rel="noopener noreferrer" aria-label="DOI: On the Effectiveness of Piecewise Activation Approximations for Long-Term Short-Memory Networks">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/C2.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: On the Effectiveness of Piecewise Activation Approximations for Long-Term Short-Memory Networks">PDF ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">A Messaging-Based Intelligent Computing Approach for Machine Learning Applications</span>
      <div class="r-paper-meta">2024 · Research article</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://srsapireddy.github.io/publications/J4.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: A Messaging-Based Intelligent Computing Approach for Machine Learning Applications">PDF ↗</a></div>
    </div>
        </div>
      </div>
    </div>
  </section>
  <section class="r-area" id="circuits-hardware" aria-labelledby="circuits-hardware-title">
    <header class="r-area-header">
      <div class="r-area-eyebrow">Circuits &amp; Wireless Hardware</div>
      <h2 id="circuits-hardware-title">Circuits, VLSI &amp; Wireless Hardware Characterization</h2>
      <p class="r-question">How do circuit-level and physical-system choices shape the behavior of intelligent wireless systems?</p>
    </header>
    <div class="r-area-body">
      <p class="r-overview">My work in electrical and computer engineering spans circuit architectures, memory organization, and the characterization of wireless testbeds. This research connects circuit-level functionality and scalability with practical measurement of physical communication links. Related contributions include crosstalk polymorphic circuits, content-addressable memory architecture, analog amplifier design, and broadband characterization of coaxial links for sub-6 GHz wireless experiments. The broader objective is to develop a stronger bridge between physical hardware, measurement, and system-level performance.</p>
      <div class="r-tags">
  <div class="r-tag-track">

    <div class="r-tag-group">
      <span class="r-tag">Circuit Design</span>
      <span class="r-tag">VLSI Systems</span>
      <span class="r-tag">Memory Architecture</span>
      <span class="r-tag">RF Characterization</span>
    </div>

    <div class="r-tag-group" aria-hidden="true">
      <span class="r-tag">Circuit Design</span>
      <span class="r-tag">VLSI Systems</span>
      <span class="r-tag">Memory Architecture</span>
      <span class="r-tag">RF Characterization</span>
    </div>

  </div>
</div>
      <div class="r-detail">
        <div class="r-media-column">
          <figure class="r-figure">
            <div class="r-photo"><img src="/images/circuits-wireless-hardware.png" alt="Precision RF cables and circuit hardware on a laboratory test bench" loading="lazy" decoding="async"></div>
          </figure>
          <h3 class="r-subheading">Research directions</h3>
          <ul class="r-directions"><li>Broadband characterization of RF components and testbeds</li><li>Resource-efficient circuit and memory architectures</li><li>Connecting physical measurements with system design</li></ul>
          <details class="r-workflow">
            <summary>Explore the conceptual research workflow</summary>
            <div class="r-flow"><div class="r-node"><span>1</span><div><strong>Hardware under study</strong><small>Circuit · memory · transmission link</small></div></div><div class="r-node"><span>2</span><div><strong>Test conditions</strong><small>Frequency · operating conditions</small></div></div><div class="r-node"><span>3</span><div><strong>Characterization</strong><small>Electrical behavior and measured response</small></div></div><div class="r-node"><span>4</span><div><strong>System insight</strong><small>Performance · scalability · design trade-offs</small></div></div></div>
          </details>
        </div>
        <div class="r-papers">
          <div class="r-paper-heading"><h3 class="r-subheading">Relevant publications</h3><a href="/publications/">Full list ↗</a></div>
          <div class="r-paper accepted">
      <span class="r-paper-title">From Waves to Parameters: Broadband Characterization of a Coaxial Link for Sub-6 GHz Wireless Testbeds</span>
      <div class="r-paper-meta">IEEE CCWC · 2027</div>
      <div class="r-paper-bottom"><span class="r-status accepted">Accepted</span><a class="r-paper-link" href="/publications/">Details ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">A Review of Crosstalk Polymorphic Circuits and Their Scalability</span>
      <div class="r-paper-meta">Memories – Materials, Devices, Circuits and Systems · 2024</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.1016/j.memori.2023.100094" target="_blank" rel="noopener noreferrer" aria-label="DOI: A Review of Crosstalk Polymorphic Circuits and Their Scalability">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/J3.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: A Review of Crosstalk Polymorphic Circuits and Their Scalability">PDF ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">CAM Cell Based Memory Architecture for Extreme Searching Operations</span>
      <div class="r-paper-meta">International Journal of Advances in Electronics and Computer Science · 2016</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://srsapireddy.github.io/publications/J6.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: CAM Cell Based Memory Architecture for Extreme Searching Operations">PDF ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">Two Stage Operational Amplifier with a Gain Boosted, Source Follower Buffer</span>
      <div class="r-paper-meta">International Journal of Engineering Trends and Technology · 2016</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.14445/22315381/IJETT-V34P252" target="_blank" rel="noopener noreferrer" aria-label="DOI: Two Stage Operational Amplifier with a Gain Boosted, Source Follower Buffer">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/J7.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: Two Stage Operational Amplifier with a Gain Boosted, Source Follower Buffer">PDF ↗</a></div>
    </div>
        </div>
      </div>
    </div>
  </section>
  <section class="r-area" id="secure-systems" aria-labelledby="secure-systems-title">
    <header class="r-area-header">
      <div class="r-area-eyebrow">Secure Intelligent Systems</div>
      <h2 id="secure-systems-title">Cross-Domain Signal Intelligence &amp; Secure Systems</h2>
      <p class="r-question">Can signal-processing and machine-learning principles improve awareness of anomalous or deceptive behavior?</p>
    </header>
    <div class="r-area-body">
      <p class="r-overview">This research examines how methods from signal intelligence can be applied to information-rich systems beyond conventional RF classification. Work addresses cross-domain cyber awareness and the analysis and detection of adversarial examples in IoT networks using autoencoders. The broader research direction is to use meaningful representations, robust detection, and interpretable analysis to support reliable intelligent systems in networked environments.</p>
      <div class="r-tags">
  <div class="r-tag-track">

    <div class="r-tag-group">
      <span class="r-tag">Cyber Awareness</span>
      <span class="r-tag">IoT Security</span>
      <span class="r-tag">Adversarial Analysis</span>
      <span class="r-tag">Anomaly Detection</span>
    </div>

    <div class="r-tag-group" aria-hidden="true">
      <span class="r-tag">Cyber Awareness</span>
      <span class="r-tag">IoT Security</span>
      <span class="r-tag">Adversarial Analysis</span>
      <span class="r-tag">Anomaly Detection</span>
    </div>

  </div>
</div>
      <div class="r-detail">
        <div class="r-media-column">
          <figure class="r-figure">
            <div class="r-photo"><img src="/images/secure-intelligent-systems.png" alt="Networked IoT hardware and an illustrative analysis display" loading="lazy" decoding="async"></div>
          </figure>
          <h3 class="r-subheading">Research directions</h3>
          <ul class="r-directions"><li>Signal-inspired methods for cyber awareness</li><li>Robustness of learning-based detectors</li><li>Transfer of signal-processing insights across domains</li></ul>
          <details class="r-workflow">
            <summary>Explore the conceptual research workflow</summary>
            <div class="r-flow"><div class="r-node"><span>1</span><div><strong>Domain data</strong><small>Network observations or signal features</small></div></div><div class="r-node"><span>2</span><div><strong>Representation</strong><small>Feature analysis and learned representations</small></div></div><div class="r-node"><span>3</span><div><strong>Detection</strong><small>Anomaly or adversarial-example analysis</small></div></div><div class="r-node"><span>4</span><div><strong>Assessment</strong><small>Robustness · reliability · false alarms</small></div></div></div>
          </details>
        </div>
        <div class="r-papers">
          <div class="r-paper-heading"><h3 class="r-subheading">Relevant publications</h3><a href="/publications/">Full list ↗</a></div>
          <div class="r-paper ">
      <span class="r-paper-title">Cross-Domain Cyber Awareness Using Signal Intelligence Techniques</span>
      <div class="r-paper-meta">IEEE UEMCON · 2026</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.1109/UEMCON70256.2026.11775586" target="_blank" rel="noopener noreferrer" aria-label="DOI: Cross-Domain Cyber Awareness Using Signal Intelligence Techniques">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/C4.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: Cross-Domain Cyber Awareness Using Signal Intelligence Techniques">PDF ↗</a></div>
    </div>
<div class="r-paper ">
      <span class="r-paper-title">Understanding and Detecting Adversarial Examples in IoT Networks: A White-Box Analysis with Autoencoders</span>
      <div class="r-paper-meta">Electronics · 2025</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.3390/electronics14153015" target="_blank" rel="noopener noreferrer" aria-label="DOI: Understanding and Detecting Adversarial Examples in IoT Networks: A White-Box Analysis with Autoencoders">DOI ↗</a><a class="r-paper-link" href="https://srsapireddy.github.io/publications/J2.pdf" target="_blank" rel="noopener noreferrer" aria-label="PDF: Understanding and Detecting Adversarial Examples in IoT Networks: A White-Box Analysis with Autoencoders">PDF ↗</a></div>
    </div>
        </div>
      </div>
    </div>
  </section>
  <section class="r-broader" id="interdisciplinary" aria-labelledby="interdisciplinary-title">
    <h2 id="interdisciplinary-title">Interdisciplinary research &amp; collaborations</h2>
    <div class="r-subgrid"><div class="r-subcard"><h3>Computational signal processing</h3><p>Extending transform-domain methods to visual and multidimensional signals.</p><div class="r-paper accepted">
      <span class="r-paper-title">Design and Analysis of a Hybrid Optical Illusion Using the Two-Dimensional Fourier Transform</span>
      <div class="r-paper-meta">IEEE SILCON · 2026</div>
      <div class="r-paper-bottom"><span class="r-status accepted">Accepted</span><a class="r-paper-link" href="/publications/">Details ↗</a></div>
    </div></div>
<div class="r-subcard"><h3>Engineering education</h3><p>Exploring how generative AI can support engineering learning in K–12 settings.</p><div class="r-paper planned">
      <span class="r-paper-title">Evaluating Prompting Strategies for Generative AI in K–12 Engineering Education: Accuracy, Readability, and Conceptual Quality</span>
      <div class="r-paper-meta">Research manuscript · 2027</div>
      <div class="r-paper-bottom"><span class="r-status planned">Planned submission</span><a class="r-paper-link" href="/publications/">Details ↗</a></div>
    </div></div>
<div class="r-subcard"><h3>Interdisciplinary energy systems</h3><p>Techno-economic modeling and comparative assessment of renewable-energy configurations.</p><div class="r-paper ">
      <span class="r-paper-title">Comparative Techno-Economic Assessment of Solar-Wind Hybrid Energy Systems Using HOMER</span>
      <div class="r-paper-meta">International Journal of Electrical Engineering and Technology · 2026</div>
      <div class="r-paper-bottom"><span class="r-status ">Published</span><a class="r-paper-link" href="https://doi.org/10.34218/IJEET_17_04_001" target="_blank" rel="noopener noreferrer" aria-label="DOI: Comparative Techno-Economic Assessment of Solar-Wind Hybrid Energy Systems Using HOMER">DOI ↗</a></div>
    </div></div></div>
  </section>

  <section class="r-footer" aria-labelledby="collaboration-title">
    <h2 id="collaboration-title">Research collaboration &amp; student opportunities</h2>
    <p>I welcome research discussions with students, faculty, and industry collaborators interested in RF signal intelligence, hardware-aware machine learning, circuits, and secure intelligent systems. Projects can span analytical modeling, simulation, experimental prototyping, and performance evaluation.</p>
    <div class="r-actions">
      <a class="r-btn" href="/publications/">Explore publications</a>
      <a class="r-btn secondary" href="/resume/">View CV / Resume</a>
    </div>
  </section>
</div>
