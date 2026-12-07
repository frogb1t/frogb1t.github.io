---
layout: default
title: about
permalink: /about/
certifications: []
#certifications:
#  - name: "Certification name"
#    image: "/assets/images/certifications/certificate.png"
#    description: "Certification description"
---

<div class="prose about-page">
  <section class="about-intro" aria-label="About me">
    <div class="about-photo">
      <img src="{{ site.author.avatar | relative_url }}" alt="{{ site.author.name }}">
    </div>
    <div class="about-copy">
      <span class="about-eyebrow">01 / about</span>
      <h2>about me</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc vitae justo sed
        sapien consequat tincidunt. Integer euismod, erat vel posuere blandit, neque
        lorem tincidunt mauris, vitae interdum enim justo non erat.</p>
      <p>Curabitur at lacus ac velit ornare lobortis. Donec pede justo, fringilla vel,
        aliquet nec, vulputate eget, arcu. In enim justo, rhoncus ut, imperdiet a,
        venenatis vitae, justo.</p>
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

    <div class="about-social-links">
      {% if site.author.github %}
      <a class="about-social-link" href="{{ site.author.github }}" target="_blank" rel="noopener noreferrer">
        <span class="about-social-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M9 19c-4.3 1.4-4.3-2.5-6-3m12 6v-3.9a3.4 3.4 0 0 0-.9-2.6c3-.3 6.1-1.5 6.1-6.7a5.2 5.2 0 0 0-1.4-3.6 4.8 4.8 0 0 0-.1-3.6S17.5 1.3 14 3.7a13.3 13.3 0 0 0-7 0C3.5 1.3 2.3 1.6 2.3 1.6a4.8 4.8 0 0 0-.1 3.6A5.2 5.2 0 0 0 .8 8.8c0 5.2 3.1 6.4 6.1 6.7a3.4 3.4 0 0 0-.9 2.6V22" transform="translate(2 0)" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </span>
        <span class="about-social-text"><strong>github</strong><small>code &amp; projects</small></span>
        <span class="about-social-arrow" aria-hidden="true">↗</span>
      </a>
      {% endif %}
      <a class="about-social-link" href="{% if site.author.linkedin %}{{ site.author.linkedin }}{% else %}https://www.linkedin.com/{% endif %}" target="_blank" rel="noopener noreferrer">
        <span class="about-social-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M5 8.5V19M5 5.5v.1M10 19v-6a3 3 0 0 1 6 0v6m-6-6v-3m0 3v6M3 3h18v18H3z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </span>
        <span class="about-social-text"><strong>linkedin</strong><small>professional network</small></span>
        <span class="about-social-arrow" aria-hidden="true">↗</span>
      </a>
    </div>
  </section>
</div>

<style>
  .about-page { max-width: 860px; }
  .about-intro {
    display: grid;
    grid-template-columns: minmax(220px, .8fr) minmax(0, 1.2fr);
    align-items: center;
    gap: clamp(2rem, 6vw, 5rem);
    padding: .5rem 0 3rem;
  }
  .about-photo {
    min-height: 300px;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    overflow: hidden;
    background: radial-gradient(ellipse at 50% 70%, #1a1a1a 0, #101010 58%, #0c0c0c 100%);
    border: 1px solid #222;
    border-radius: 4px;
  }
  .about-photo img {
    display: block;
    width: 100%;
    max-height: 360px;
    object-fit: contain;
    object-position: center bottom;
    margin: 0;
  }
  .about-eyebrow {
    display: block;
    margin-bottom: .65rem;
    color: #555;
    font-family: var(--mono);
    font-size: .68rem;
    letter-spacing: .08em;
  }
  .about-copy h2,
  .about-social-heading h2 {
    margin: 0 0 .8rem;
    color: #eee;
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: -.02em;
  }
  .about-copy p {
    color: #888;
    font-size: .9rem;
    line-height: 1.8;
  }
  .about-certifications { padding: 0 0 2.5rem; }
  .about-certifications-heading { margin-bottom: 1rem; }
  .about-certifications-heading h2 {
    margin: 0;
    color: #eee;
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: -.02em;
  }
  .about-certification-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: .75rem;
  }
  .about-certification-card {
    display: flex;
    align-items: center;
    gap: 1rem;
    min-width: 0;
    padding: 1rem;
    background: #0c0c0c;
    border: 1px solid #1e1e1e;
    border-radius: 3px;
    transition: transform .2s ease, border-color .2s ease, background .2s ease;
  }
  .about-certification-card:hover {
    transform: translateY(-2px);
    background: #111;
    border-color: #333;
  }
  .about-certification-image {
    display: flex;
    flex: 0 0 64px;
    align-items: center;
    justify-content: center;
    width: 64px;
    height: 64px;
    overflow: hidden;
    background: #111;
    border: 1px solid #222;
    border-radius: 3px;
  }
  .about-certification-image img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: contain;
    margin: 0;
  }
  .about-certification-copy { min-width: 0; }
  .about-certification-copy h3 {
    margin: 0 0 .25rem;
    color: #ccc;
    font-family: var(--mono);
    font-size: .78rem;
    font-weight: 500;
    line-height: 1.5;
  }
  .about-certification-copy p {
    margin: 0;
    color: #666;
    font-size: .78rem;
    line-height: 1.6;
  }
  .about-social {
    padding: 1.4rem;
    background: linear-gradient(135deg, #111 0%, #0d0d0d 100%);
    border: 1px solid #222;
    border-radius: 4px;
  }
  .about-social-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 1.2rem;
  }
  .about-social-heading h2 { margin-bottom: 0; }
  .about-status {
    display: inline-flex;
    align-items: center;
    gap: .45rem;
    color: #555;
    font-family: var(--mono);
    font-size: .68rem;
  }
  .about-status span {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #75a879;
    box-shadow: 0 0 8px #75a87966;
    animation: about-pulse 2s ease-in-out infinite;
  }
  .about-social-links {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: .75rem;
  }
  .about-social-link {
    display: flex;
    align-items: center;
    gap: .8rem;
    min-width: 0;
    padding: .9rem 1rem;
    color: #aaa;
    text-decoration: none;
    background: #0c0c0c;
    border: 1px solid #1e1e1e;
    border-radius: 3px;
    transition: transform .2s ease, border-color .2s ease, background .2s ease;
  }
  .about-social-link:hover,
  .about-social-link:focus-visible {
    transform: translateY(-3px);
    color: #eee;
    background: #141414;
    border-color: #444;
    outline: none;
  }
  .about-social-icon { width: 22px; height: 22px; flex: 0 0 22px; color: #777; }
  .about-social-icon svg { display: block; width: 100%; height: 100%; }
  .about-social-text { display: flex; flex: 1; min-width: 0; flex-direction: column; }
  .about-social-text strong { color: #ccc; font-family: var(--mono); font-size: .78rem; font-weight: 500; }
  .about-social-text small { overflow: hidden; color: #555; font-size: .7rem; text-overflow: ellipsis; white-space: nowrap; }
  .about-social-arrow { color: #444; font-family: var(--mono); transition: color .2s, transform .2s; }
  .about-social-link:hover .about-social-arrow,
  .about-social-link:focus-visible .about-social-arrow { color: #ddd; transform: translate(2px, -2px); }
  @keyframes about-pulse {
    50% { opacity: .4; box-shadow: 0 0 2px #75a87933; }
  }
  @media (max-width: 640px) {
    .about-intro { grid-template-columns: 1fr; gap: 1.5rem; padding-bottom: 2rem; }
    .about-photo { min-height: 250px; max-height: 320px; }
    .about-photo img { max-height: 320px; }
    .about-social { padding: 1rem; }
    .about-social-links { grid-template-columns: 1fr; }
    .about-certification-grid { grid-template-columns: 1fr; }
  }
  @media (prefers-reduced-motion: reduce) {
    .about-status span { animation: none; }
    .about-social-link,
    .about-social-arrow,
    .about-certification-card { transition: none; }
  }
</style>---
layout: default
title: about
permalink: /about/
certifications: []
#certifications:
#  - name: "Certification name"
#    image: "/assets/images/certifications/certificate.png"
#    description: "Certification description"
---

<div class="prose about-page">
  <section class="about-intro" aria-label="About me">
    <div class="about-photo">
      <img src="{{ site.author.avatar | relative_url }}" alt="{{ site.author.name }}">
    </div>
    <div class="about-copy">
      <span class="about-eyebrow">01 / about</span>
      <h2>about me</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nunc vitae justo sed
        sapien consequat tincidunt. Integer euismod, erat vel posuere blandit, neque
        lorem tincidunt mauris, vitae interdum enim justo non erat.</p>
      <p>Curabitur at lacus ac velit ornare lobortis. Donec pede justo, fringilla vel,
        aliquet nec, vulputate eget, arcu. In enim justo, rhoncus ut, imperdiet a,
        venenatis vitae, justo.</p>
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

    <div class="about-social-links">
      {% if site.author.github %}
      <a class="about-social-link" href="{{ site.author.github }}" target="_blank" rel="noopener noreferrer">
        <span class="about-social-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M9 19c-4.3 1.4-4.3-2.5-6-3m12 6v-3.9a3.4 3.4 0 0 0-.9-2.6c3-.3 6.1-1.5 6.1-6.7a5.2 5.2 0 0 0-1.4-3.6 4.8 4.8 0 0 0-.1-3.6S17.5 1.3 14 3.7a13.3 13.3 0 0 0-7 0C3.5 1.3 2.3 1.6 2.3 1.6a4.8 4.8 0 0 0-.1 3.6A5.2 5.2 0 0 0 .8 8.8c0 5.2 3.1 6.4 6.1 6.7a3.4 3.4 0 0 0-.9 2.6V22" transform="translate(2 0)" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </span>
        <span class="about-social-text"><strong>github</strong><small>code &amp; projects</small></span>
        <span class="about-social-arrow" aria-hidden="true">↗</span>
      </a>
      {% endif %}
      <a class="about-social-link" href="{% if site.author.linkedin %}{{ site.author.linkedin }}{% else %}https://www.linkedin.com/{% endif %}" target="_blank" rel="noopener noreferrer">
        <span class="about-social-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M5 8.5V19M5 5.5v.1M10 19v-6a3 3 0 0 1 6 0v6m-6-6v-3m0 3v6M3 3h18v18H3z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </span>
        <span class="about-social-text"><strong>linkedin</strong><small>professional network</small></span>
        <span class="about-social-arrow" aria-hidden="true">↗</span>
      </a>
    </div>
  </section>
</div>

<style>
  .about-page { max-width: 860px; }
  .about-intro {
    display: grid;
    grid-template-columns: minmax(220px, .8fr) minmax(0, 1.2fr);
    align-items: center;
    gap: clamp(2rem, 6vw, 5rem);
    padding: .5rem 0 3rem;
  }
  .about-photo {
    min-height: 300px;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    overflow: hidden;
    background: radial-gradient(ellipse at 50% 70%, #1a1a1a 0, #101010 58%, #0c0c0c 100%);
    border: 1px solid #222;
    border-radius: 4px;
  }
  .about-photo img {
    display: block;
    width: 100%;
    max-height: 360px;
    object-fit: contain;
    object-position: center bottom;
    margin: 0;
  }
  .about-eyebrow {
    display: block;
    margin-bottom: .65rem;
    color: #555;
    font-family: var(--mono);
    font-size: .68rem;
    letter-spacing: .08em;
  }
  .about-copy h2,
  .about-social-heading h2 {
    margin: 0 0 .8rem;
    color: #eee;
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: -.02em;
  }
  .about-copy p {
    color: #888;
    font-size: .9rem;
    line-height: 1.8;
  }
  .about-certifications { padding: 0 0 2.5rem; }
  .about-certifications-heading { margin-bottom: 1rem; }
  .about-certifications-heading h2 {
    margin: 0;
    color: #eee;
    font-size: 1.2rem;
    font-weight: 600;
    letter-spacing: -.02em;
  }
  .about-certification-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: .75rem;
  }
  .about-certification-card {
    display: flex;
    align-items: center;
    gap: 1rem;
    min-width: 0;
    padding: 1rem;
    background: #0c0c0c;
    border: 1px solid #1e1e1e;
    border-radius: 3px;
    transition: transform .2s ease, border-color .2s ease, background .2s ease;
  }
  .about-certification-card:hover {
    transform: translateY(-2px);
    background: #111;
    border-color: #333;
  }
  .about-certification-image {
    display: flex;
    flex: 0 0 64px;
    align-items: center;
    justify-content: center;
    width: 64px;
    height: 64px;
    overflow: hidden;
    background: #111;
    border: 1px solid #222;
    border-radius: 3px;
  }
  .about-certification-image img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: contain;
    margin: 0;
  }
  .about-certification-copy { min-width: 0; }
  .about-certification-copy h3 {
    margin: 0 0 .25rem;
    color: #ccc;
    font-family: var(--mono);
    font-size: .78rem;
    font-weight: 500;
    line-height: 1.5;
  }
  .about-certification-copy p {
    margin: 0;
    color: #666;
    font-size: .78rem;
    line-height: 1.6;
  }
  .about-social {
    padding: 1.4rem;
    background: linear-gradient(135deg, #111 0%, #0d0d0d 100%);
    border: 1px solid #222;
    border-radius: 4px;
  }
  .about-social-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-bottom: 1.2rem;
  }
  .about-social-heading h2 { margin-bottom: 0; }
  .about-status {
    display: inline-flex;
    align-items: center;
    gap: .45rem;
    color: #555;
    font-family: var(--mono);
    font-size: .68rem;
  }
  .about-status span {
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: #75a879;
    box-shadow: 0 0 8px #75a87966;
    animation: about-pulse 2s ease-in-out infinite;
  }
  .about-social-links {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: .75rem;
  }
  .about-social-link {
    display: flex;
    align-items: center;
    gap: .8rem;
    min-width: 0;
    padding: .9rem 1rem;
    color: #aaa;
    text-decoration: none;
    background: #0c0c0c;
    border: 1px solid #1e1e1e;
    border-radius: 3px;
    transition: transform .2s ease, border-color .2s ease, background .2s ease;
  }
  .about-social-link:hover,
  .about-social-link:focus-visible {
    transform: translateY(-3px);
    color: #eee;
    background: #141414;
    border-color: #444;
    outline: none;
  }
  .about-social-icon { width: 22px; height: 22px; flex: 0 0 22px; color: #777; }
  .about-social-icon svg { display: block; width: 100%; height: 100%; }
  .about-social-text { display: flex; flex: 1; min-width: 0; flex-direction: column; }
  .about-social-text strong { color: #ccc; font-family: var(--mono); font-size: .78rem; font-weight: 500; }
  .about-social-text small { overflow: hidden; color: #555; font-size: .7rem; text-overflow: ellipsis; white-space: nowrap; }
  .about-social-arrow { color: #444; font-family: var(--mono); transition: color .2s, transform .2s; }
  .about-social-link:hover .about-social-arrow,
  .about-social-link:focus-visible .about-social-arrow { color: #ddd; transform: translate(2px, -2px); }
  @keyframes about-pulse {
    50% { opacity: .4; box-shadow: 0 0 2px #75a87933; }
  }
  @media (max-width: 640px) {
    .about-intro { grid-template-columns: 1fr; gap: 1.5rem; padding-bottom: 2rem; }
    .about-photo { min-height: 250px; max-height: 320px; }
    .about-photo img { max-height: 320px; }
    .about-social { padding: 1rem; }
    .about-social-links { grid-template-columns: 1fr; }
    .about-certification-grid { grid-template-columns: 1fr; }
  }
  @media (prefers-reduced-motion: reduce) {
    .about-status span { animation: none; }
    .about-social-link,
    .about-social-arrow,
    .about-certification-card { transition: none; }
  }
</style>