---
layout: default
title: about
permalink: /about/
certifications: []
---

<div class="prose about-page">
  <section class="about-intro" aria-label="About me">
    <div class="about-photo">
      <img src="{{ site.author.avatar | relative_url }}" alt="{{ site.author.name }}">
    </div>
    <div class="about-copy">
      <span class="about-eyebrow">01 / about</span>
      <h2>about me</h2>
      <p>Lorem ipsum dolor sit amet...</p>
      <p>Curabitur at lacus ac velit...</p>
    </div>
  </section>

  {% assign section_offset = 0 %}
  {% if page.certifications and page.certifications.size > 0 %}
    {% assign section_offset = 1 %}
  {% endif %}

  {% if page.certifications and page.certifications.size > 0 %}
  <section class="about-certifications" aria-label="Certifications">
    <div class="about-certifications-heading">
      <span class="about-eyebrow">02 / credentials</span>
      <h2>certifications</h2>
    </div>
    <div class="about-certification-grid">
      {% for certification in page.certifications %}
      <article class="about-certification-card">
        {% if certification.image %}
        <div class="about-certification-image">
          <img src="{{ certification.image | relative_url }}" alt="{{ certification.name }}">
        </div>
        {% endif %}
        <div class="about-certification-copy">
          {% if certification.name %}<h3>{{ certification.name }}</h3>{% endif %}
          {% if certification.description %}<p>{{ certification.description }}</p>{% endif %}
        </div>
      </article>
      {% endfor %}
    </div>
  </section>
  {% endif %}

  {% assign connect_num = 2 | plus: section_offset %}
  <section class="about-social" aria-label="Social networks">
    <div class="about-social-heading">
      <div>
        <span class="about-eyebrow">0{{ connect_num }} / connect</span>
        <h2>find me online</h2>
      </div>
      <span class="about-status"><span></span> online</span>
    </div>
  </section>
</div>