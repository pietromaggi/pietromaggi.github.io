---
ref: home
layout: default
title: Freelance software engineer
description: Software design, development and evolution. Technical training and mentoring for developers.
wide: true
---

<section class="home-hero">
  <p class="eyebrow">
    Freelance software engineer
  </p>

  <h1>
    Making software understandable
    and people autonomous.
  </h1>

  <div class="accent-line" aria-hidden="true"></div>

  <p class="hero-description">
    I help companies evolve their software
    and grow the people who build it.
  </p>

  <div class="home-actions">
    <a class="action-primary"
       href="{{ '/en/services/' | relative_url }}">
      My approach
    </a>

    <a class="action-secondary"
       href="{{ '/en/contact/' | relative_url }}">
      Let's talk
    </a>
  </div>
</section>

<section class="home-section">
  <h2>Two activities, one method.</h2>

  <div class="home-grid">
    <div>
      <h3>Software engineering</h3>

      <p>
        Designing, building and evolving
        applications that are understandable,
        useful and sustainable.
      </p>
    </div>

    <div>
      <h3>Training and mentoring</h3>

      <p>
        Helping developers acquire method,
        autonomy and the ability to make
        critical choices.
      </p>
    </div>
  </div>

  <blockquote class="home-principle">
    Every intervention should leave
    the software more understandable
    and the people working on it more autonomous.
  </blockquote>
</section>

<section class="home-section">
  <h2>Experience in the field</h2>

<div class="experience-list">
  {% assign featured = site.esperienze
     | where: "lang", page.lang
     | where: "featured", true
     | sort: "order" %}

  {% for experience in featured limit:3 %}
  <article class="experience-preview">
    <p class="eyebrow">
      {{ experience.category | escape }}
    </p>
    <h3>
      <a href="{{ experience.url | relative_url }}">
        {{ experience.title | escape }}
      </a>
    </h3>
    <p>{{ experience.summary | escape }}</p>
  </article>
  {% endfor %}
</div>

  <a href="{{ '/en/experience/' | relative_url }}">
    All experience
  </a>
</section>

<section class="home-section">
  <h2>Keep understanding.</h2>

  <p>
    Reflections, technical deep dives,
    experiments and development diaries.
  </p>

  <p>
    <a href="{{ '/en/reflections/' | relative_url }}">
      Explore the reflections
    </a>
  </p>

  <p>
    <a href="{{ '/en/devlog/' | relative_url }}">
      BookTrail dev log
    </a>
    — the development diary of a real service.
  </p>
</section>

<section class="home-section home-contact">
  <h2>Let's talk.</h2>

  <p>
    A project to build, a problem
    to understand, an idea to
    discuss together.
  </p>

  <p>
    Available for new freelance
    engagements from April 2027.
  </p>

  <div class="home-actions">
    <a class="action-primary"
       href="{{ '/en/contact/' | relative_url }}">
      Get in touch
    </a>
  </div>
</section>
