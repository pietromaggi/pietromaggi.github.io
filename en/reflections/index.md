---
ref: reflections
layout: default
title: Reflections
description: Reflections on software engineering, technical deep dives, experiments and development diaries.
---

<p class="eyebrow">Reflections</p>

# Keep understanding.

<div class="accent-line" aria-hidden="true"></div>

A space to stop and think, dig deeper,
experiment and share what I learn.

I write about software engineering, design,
training and the questions that come up
during work.

Not necessarily to find definitive answers,
but to better understand problems
and look at things from different perspectives.

---

## Reflections and deep dives

<div class="reflection-catalog">
  {% assign articles = site.riflessioni | where: "lang", page.lang | sort: "date" | reverse %}
  {% for article in articles %}
  <article class="reflection-entry">

    <p class="eyebrow">
      {{ article.category | escape }}
    </p>

    <h3>
      <a href="{{ article.url | relative_url }}">
        {{ article.title | escape }}
      </a>
    </h3>

    <p>{{ article.summary | escape }}</p>

    <p class="reflection-meta">
      {% if article.date %}
      <time datetime="{{ article.date | date_to_xmlschema }}">
        {{ article.date | date: "%b %-d, %Y" }}
      </time>
      {% endif %}
    </p>

    <a href="{{ article.url | relative_url }}">
      Read the article →
    </a>

  </article>
  {% else %}
  <p>
    The first reflections are on their way.
  </p>
  {% endfor %}
</div>

---

## Development diaries

Telling the story of a project while it takes shape
means sharing not only the results,
but also the questions, the decisions,
the experiments and the second thoughts.

<div class="devlog-project">

  <p class="eyebrow">
    Personal project
  </p>

  <h3>BookTrail</h3>

  <p>
    A project born to learn Spring Boot in depth
    that became an opportunity to explore
    the design, development and deployment
    of a real service.
  </p>

  <p>
    A development diary in which I tell
    the journey, not just the destination.
  </p>

  <a href="{{ '/en/devlog/' | relative_url }}">
    Explore the dev log →
  </a>

</div>

---

> Understanding something also means
> learning to look at it from another point of view.
