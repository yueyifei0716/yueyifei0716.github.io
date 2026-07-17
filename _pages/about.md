---
layout: portfolio
permalink: /
title: "Yifei Yue — AI systems and quantitative research"
description: "Full-stack AI engineer and investment researcher building agentic products, research infrastructure, and evidence-first decision systems."
---

<main id="main-content">
  <header class="hero section-shell">
    <div class="hero-grid">
      <div class="hero-copy" data-reveal>
        <p class="eyebrow">岳逸飞 · Full-stack AI engineer · Investment researcher</p>
        <h1>I build AI systems that make research <span>executable.</span></h1>
        <p class="hero-lede">
          I turn ambiguous research workflows into products people can inspect, trust, and use—from agentic investment research to personal knowledge and training systems.
        </p>
        <div class="hero-actions" aria-label="Primary actions">
          <a class="button button--primary" href="#work">View selected work</a>
          <a class="button button--secondary" href="{{ '/cv/' | relative_url }}">Choose a résumé</a>
        </div>
        <div class="focus-line">
          <span class="focus-dot" aria-hidden="true"></span>
          <span>Currently building at the intersection of agentic AI, quantitative research, and full-stack products.</span>
        </div>
      </div>

      <figure class="hero-portrait" data-reveal>
        <img src="{{ '/images/profile.png' | relative_url }}" alt="Yifei Yue in a contemporary art gallery" width="1283" height="1711">
        <figcaption>
          <span>Yifei (Vincent) Yue</span>
          <span>Shanghai · Building globally</span>
        </figcaption>
      </figure>
    </div>
  </header>

  <section class="work section-shell" id="work" aria-labelledby="work-title">
    <div class="section-heading" data-reveal>
      <p class="eyebrow">Selected work</p>
      <h2 id="work-title">Products built around real decisions.</h2>
      <p>Each project starts with a messy input, makes the reasoning visible, and ends in something a person can act on.</p>
    </div>

    <article class="project-card project-card--dark project-card--n0s" data-reveal>
      <div class="project-copy">
        <div class="project-meta">
          <span>Founding platform</span>
          <span>2025–2026</span>
        </div>
        <h3>N0S</h3>
        <p class="project-summary">An AI-native public-equity research platform designed from the analyst workflow outward.</p>
        <p>
          I conceived the product architecture and owned full-stack delivery, turning filings, financials, news, market events, and expert commentary into source-backed research agents, valuation and risk workflows, and a shared review environment.
        </p>
        <ul class="tag-list" aria-label="N0S focus areas">
          <li>Product architecture</li>
          <li>Research agents</li>
          <li>Evidence provenance</li>
          <li>Investment workflows</li>
        </ul>
        <a class="text-link text-link--light" href="https://n0s.ai/">Visit N0S</a>
      </div>

      <div class="n0s-evidence" aria-label="N0S platform identity">
        <div class="n0s-mark">
          <img src="{{ '/images/projects/n0s-mark.png' | relative_url }}" alt="N0S logo" width="1232" height="1173">
        </div>
        <p>N0S.AI</p>
        <span>Intelligence Suite</span>
        <div class="n0s-proof">
          <span>Built from zero</span>
          <span>Shipped to production</span>
          <span>Designed for auditable research</span>
        </div>
      </div>

      <div class="system-strip system-strip--dark" aria-label="N0S system model">
        <div><span>Input</span><strong>Filings, financials, news, events</strong></div>
        <div><span>Reasoning system</span><strong>Agents, valuation, risk, review</strong></div>
        <div><span>Outcome</span><strong>Traceable investment decisions</strong></div>
      </div>
    </article>

    <article class="project-card project-card--split" data-reveal>
      <div class="project-visual project-visual--manual">
        <img src="{{ '/images/projects/manual-vault.jpg' | relative_url }}" alt="说明书库 mobile interface showing searchable product manuals" width="1800" height="1250" loading="lazy">
      </div>
      <div class="project-copy">
        <div class="project-meta">
          <span>Personal product</span>
          <span>iOS · Android · Web</span>
        </div>
        <h3>说明书库</h3>
        <p class="project-summary">Turn photographed manuals into a private, searchable library that answers practical questions.</p>
        <p>
          The app combines on-device OCR, AI structuring, multi-page capture, account-separated local storage, backup, and native mobile delivery. It preserves the original pages so important instructions can always be checked against their source.
        </p>
        <div class="system-strip" aria-label="Manual Vault system model">
          <div><span>Input</span><strong>Manual photos</strong></div>
          <div><span>Reasoning system</span><strong>OCR and AI organization</strong></div>
          <div><span>Outcome</span><strong>Steps, safety, maintenance, answers</strong></div>
        </div>
        <a class="text-link" href="https://manual-vault.vercel.app/">Open the product</a>
      </div>
    </article>

    <article class="project-card project-card--split project-card--reverse" data-reveal>
      <div class="project-visual project-visual--dota">
        <img src="{{ '/images/projects/dotasense.jpg' | relative_url }}" alt="DotaSense evidence-first Dota 2 training dashboard" width="1800" height="1250" loading="lazy">
      </div>
      <div class="project-copy">
        <div class="project-meta">
          <span>Player intelligence</span>
          <span>Live product</span>
        </div>
        <h3>DotaSense</h3>
        <p class="project-summary">An evidence-first training cockpit for ordinary ranked Dota 2 players.</p>
        <p>
          DotaSense converts verified match, hero, role, item, and replay data into a focused practice loop. The interface makes evidence coverage explicit, so missing replay detail never becomes a confident but invented coaching claim.
        </p>
        <div class="system-strip" aria-label="DotaSense system model">
          <div><span>Input</span><strong>Verified match and replay data</strong></div>
          <div><span>Reasoning system</span><strong>Performance and evidence analysis</strong></div>
          <div><span>Outcome</span><strong>Specific training priorities</strong></div>
        </div>
        <a class="text-link" href="https://dota2stats-mu.vercel.app/">Open DotaSense</a>
      </div>
    </article>

    <div class="system-grid" aria-label="Research systems">
      <article class="system-card" data-reveal>
        <div class="project-meta"><span>Local-first knowledge</span><span>2026</span></div>
        <h3>Knowledge Vault</h3>
        <p>Transforms video links and transcripts into structured analysis, then routes durable notes into a topic-aware Obsidian knowledge base.</p>
        <dl class="evidence-list">
          <div><dt>Input</dt><dd>Video, captions, transcripts</dd></div>
          <div><dt>System</dt><dd>Extraction, AI analysis, topic routing</dd></div>
          <div><dt>Value</dt><dd>Knowledge that survives the feed</dd></div>
        </dl>
      </article>

      <article class="system-card" data-reveal>
        <div class="project-meta"><span>Independent research</span><span>A shares</span></div>
        <h3>Market Research System</h3>
        <p>A point-in-time research stack for data governance, leakage-safe factor discovery, robustness testing, and order-level execution simulation.</p>
        <dl class="evidence-list">
          <div><dt>Input</dt><dd>Versioned market and company data</dd></div>
          <div><dt>System</dt><dd>Research gates and execution modeling</dd></div>
          <div><dt>Value</dt><dd>Results separated from hindsight</dd></div>
        </dl>
      </article>
    </div>
  </section>

  <section class="experience section-shell" id="experience" aria-labelledby="experience-title">
    <div class="section-heading" data-reveal>
      <p class="eyebrow">Experience</p>
      <h2 id="experience-title">I work across product, engineering, and research.</h2>
    </div>

    <div class="timeline">
      <article class="timeline-item" data-reveal>
        <p class="timeline-date">2025–2026</p>
        <div>
          <h3>Founding Full-Stack Engineer &amp; Investment Researcher</h3>
          <p class="timeline-company">N0S</p>
          <p>Defined the platform from the investment workflow, designed its architecture, built the product end to end, and used it as an analyst to keep the system grounded in real research decisions.</p>
        </div>
      </article>

      <article class="timeline-item" data-reveal>
        <p class="timeline-date">2024–2025</p>
        <div>
          <h3>Founding Engineer</h3>
          <p class="timeline-company">Cyber Partner AI · 上海魂伴科技有限责任公司</p>
          <p>Built the software stack behind embodied AI products—from character-consistent dialogue, retrieval, and long-term memory to real-time audio, safety moderation, and microcontroller motion control.</p>
        </div>
      </article>

      <article class="timeline-item timeline-item--compact" data-reveal>
        <p class="timeline-date">Earlier</p>
        <div>
          <h3>Applied AI and research</h3>
          <p>AI Algorithm Intern at Hikvision · Research Intern at the NVIDIA Joint-Lab on Mixed Reality · Data Mining Intern at the UNNC-NFTZ Blockchain Laboratory</p>
        </div>
      </article>
    </div>
  </section>

  <section class="research section-shell" id="research" aria-labelledby="research-title">
    <div class="section-heading" data-reveal>
      <p class="eyebrow">Research</p>
      <h2 id="research-title">Evidence is part of the interface.</h2>
      <p>My academic work and product work share the same concern: systems should remain useful when the data, domain, or evidence is imperfect.</p>
    </div>

    <div class="research-list">
      <a class="research-item" href="https://link.springer.com/chapter/10.1007/978-981-95-4100-3_25" data-reveal>
        <span class="research-year">2025 · First author · ICONIP</span>
        <strong>Content-Aware Residual Asymmetric Convolution Network for Adaptive Mitochondria Segmentation</strong>
        <span>Robust segmentation across electron-microscopy domains with different image statistics.</span>
      </a>
      <a class="research-item" href="https://arxiv.org/abs/2306.07978" data-reveal>
        <span class="research-year">2021 · Sigma Xi Showcase</span>
        <strong>Utilizing Social Media Attributes for Enhanced Keyword Detection</strong>
        <span>An engagement-aware method for topic discovery on Sina Weibo.</span>
      </a>
    </div>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">View publication details</a>
  </section>

  <section class="resume-panel section-shell" id="resume" aria-labelledby="resume-title" data-reveal>
    <div>
      <p class="eyebrow">Résumé</p>
      <h2 id="resume-title">Two directions, in English and Chinese.</h2>
      <p>Choose the version that best matches the role or conversation.</p>
    </div>
    <div class="resume-choices">
      <div>
        <strong>Agentic AI &amp; Product</strong>
        <a href="{{ '/files/yifei-yue-agent-resume-en.pdf' | relative_url }}">English</a>
        <a href="{{ '/files/yifei-yue-agent-resume-zh.pdf' | relative_url }}">中文</a>
      </div>
      <div>
        <strong>Quantitative Research</strong>
        <a href="{{ '/files/yifei-yue-quant-resume-en.pdf' | relative_url }}">English</a>
        <a href="{{ '/files/yifei-yue-quant-resume-zh.pdf' | relative_url }}">中文</a>
      </div>
    </div>
  </section>

  <section class="contact section-shell" id="contact" aria-labelledby="contact-title" data-reveal>
    <p class="eyebrow">Let’s build something useful</p>
    <h2 id="contact-title">Working on an ambitious AI or research product?</h2>
    <p>I am interested in roles and collaborations where product judgment, engineering depth, and research discipline belong in the same room.</p>
    <div class="hero-actions">
      <a class="button button--primary" href="mailto:vincentyueyifei@gmail.com">Start a conversation</a>
      <a class="button button--secondary" href="https://github.com/yueyifei0716">View GitHub</a>
    </div>
  </section>
</main>
