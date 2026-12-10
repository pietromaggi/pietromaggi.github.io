---
ref: experience
layout: default
title: Experience
description: Professional experience in software design, development, evolutionary maintenance and technical training.
---

<p class="eyebrow">Experience</p>

# Method, in practice.

<div class="accent-line" aria-hidden="true"></div>

Problems tackled, decisions, results and lessons
learned. Experiences through which I describe
the way I work.

Not a collection of technologies, but of professional
situations in which understanding the problem
was a fundamental part of the solution.

<div class="experience-catalog">
  {% assign experiences = site.esperienze | where: "lang", page.lang | sort: "order" %}
  {% for experience in experiences %}
  <article class="experience-entry">
    <p class="eyebrow">
      {{ experience.category | escape }}
    </p>
    <h2>
      <a href="{{ experience.url | relative_url }}">
        {{ experience.title | escape }}
      </a>
    </h2>
    {% if experience.before and experience.after %}
    <div class="experience-result">
      <div>
        <span class="result-label">Before</span>
        <span class="result-value">{{ experience.before }}</span>
      </div>
      <span class="result-arrow" aria-hidden="true">→</span>
      <div>
        <span class="result-label">After</span>
        <span class="result-value">{{ experience.after }}</span>
      </div>
    </div>
    {% endif %}
    <p>{{ experience.summary | escape }}</p>
    <a class="experience-link"
       href="{{ experience.url | relative_url }}">
      Read the story →
    </a>
  </article>
  {% endfor %}
</div>

> Simplicity is not the starting point.
> It is often the result of understanding.
