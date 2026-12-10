---
ref: experience
layout: default
title: Esperienze
description: Esperienze professionali di progettazione, sviluppo, manutenzione evolutiva e formazione tecnica.
---

<p class="eyebrow">Esperienze</p>

# Il metodo, nella pratica.

<div class="accent-line" aria-hidden="true"></div>

Problemi affrontati, decisioni, risultati e conoscenze
maturate. Esperienze attraverso le quali racconto
il mio modo di lavorare.

Non una raccolta di tecnologie, ma di situazioni
professionali nelle quali comprendere il problema
ha rappresentato una parte fondamentale della soluzione.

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
        <span class="result-label">Prima</span>
        <span class="result-value">{{ experience.before }}</span>
      </div>
      <span class="result-arrow" aria-hidden="true">→</span>
      <div>
        <span class="result-label">Dopo</span>
        <span class="result-value">{{ experience.after }}</span>
      </div>
    </div>
    {% endif %}
    <p>{{ experience.summary | escape }}</p>
    <a class="experience-link"
       href="{{ experience.url | relative_url }}">
      Leggi l'esperienza →
    </a>
  </article>
  {% endfor %}
</div>

> La semplicità non è il punto di partenza.
> È spesso il risultato della comprensione.
