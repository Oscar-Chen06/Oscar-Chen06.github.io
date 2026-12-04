---
permalink: /
title: "About"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% include base_path %}

<section class="hero-intro">
  <p class="hero-eyebrow">Computer Science · HIT Shenzhen</p>
  <h1 class="hero-headline">Hi, I’m Chen Sirui — <em>Oscar</em>.</h1>
  <p class="hero-lead">
    I am a second-year undergraduate student majoring in <strong>Computer Science</strong> at
    <strong>Harbin Institute of Technology (Shenzhen)</strong>. Always looking for something
    interesting to build, explore, and perform.
  </p>
  <div class="hero-actions">
    <a class="editorial-btn editorial-btn--primary" href="{{ base_path }}/portfolio/">
      Explore Portfolio <i class="fas fa-arrow-right" aria-hidden="true"></i>
    </a>
    <a class="editorial-btn editorial-btn--secondary" href="{{ base_path }}/cv/">
      Curriculum Vitae
    </a>
  </div>
</section>

<section class="editorial-section">
  <div class="section-header">
    <h2>Beyond the Classroom</h2>
  </div>
  <div class="focus-grid">
    <div class="focus-item">
      <span class="focus-item__index">01</span>
      <h3>Computer Science</h3>
      <p>Undergraduate studies at HIT (Shenzhen), building strong foundations in software and systems.</p>
    </div>
    <div class="focus-item">
      <span class="focus-item__index">02</span>
      <h3>Music &amp; Violin</h3>
      <p>Violinist performing orchestral game music and live stage ensembles for campus audiences.</p>
    </div>
    <div class="focus-item">
      <span class="focus-item__index">03</span>
      <h3>Sailing &amp; Outdoors</h3>
      <p>Out on the water whenever there is wind — staying sharp, curious, and ready for the next challenge.</p>
    </div>
  </div>
</section>

{% if site.portfolio.size > 0 %}
<section class="editorial-section">
  <div class="section-header">
    <h2>Selected Portfolio</h2>
    <a class="section-header__link" href="{{ base_path }}/portfolio/">All items <i class="fas fa-arrow-right" aria-hidden="true"></i></a>
  </div>
  <div class="portfolio-grid">
    {% for post in site.portfolio limit:2 %}
      {% include portfolio-card.html %}
    {% endfor %}
  </div>
</section>
{% endif %}

<section class="editorial-section">
  <div class="section-header">
    <h2>Education</h2>
    <a class="section-header__link" href="{{ base_path }}/cv/">Full CV <i class="fas fa-arrow-right" aria-hidden="true"></i></a>
  </div>
  <div class="cv-timeline">
    <div class="cv-entry">
      <div class="cv-entry__period">2025 – Present</div>
      <div class="cv-entry__body">
        <p class="cv-entry__title">B.S. in Computer Science</p>
        <p class="cv-entry__org">Harbin Institute of Technology, Shenzhen</p>
      </div>
    </div>
    <div class="cv-entry">
      <div class="cv-entry__period">2022 – 2025</div>
      <div class="cv-entry__body">
        <p class="cv-entry__title">High School Diploma</p>
        <p class="cv-entry__org">Shenzhen Middle School</p>
      </div>
    </div>
  </div>
</section>
