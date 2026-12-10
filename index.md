---
ref: home
layout: default
title: Ingegnere del software freelance
description: Progettazione, sviluppo ed evoluzione del software. Formazione tecnica e mentoring per sviluppatori.
wide: true
---

<section class="home-hero">
  <p class="eyebrow">
    Ingegnere del software freelance
  </p>

  <h1>
    Rendere il software comprensibile
    e le persone autonome.
  </h1>

  <div class="accent-line" aria-hidden="true"></div>

  <p class="hero-description">
    Aiuto le aziende a far evolvere il software
    e a far crescere le persone che lo sviluppano.
  </p>

  <div class="home-actions">
    <a class="action-primary"
       href="{{ '/attivita/' | relative_url }}">
      Il mio approccio
    </a>

    <a class="action-secondary"
       href="{{ '/contatti/' | relative_url }}">
      Parliamone
    </a>
  </div>
</section>

<section class="home-section">
  <h2>Due attività, un unico metodo.</h2>

  <div class="home-grid">
    <div>
      <h3>Ingegneria del software</h3>

      <p>
        Progettare, sviluppare e far evolvere
        applicazioni comprensibili, utili
        e sostenibili.
      </p>
    </div>

    <div>
      <h3>Formazione e mentoring</h3>

      <p>
        Accompagnare gli sviluppatori
        nell'acquisizione di metodo, autonomia
        e capacità di scelta critica.
      </p>
    </div>
  </div>

  <blockquote class="home-principle">
    Ogni intervento dovrebbe lasciare
    il software più comprensibile
    e chi ci lavora più autonomo.
  </blockquote>
</section>

<section class="home-section">
  <h2>Esperienze sul campo</h2>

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

  <a href="{{ '/esperienze/' | relative_url }}">
    Tutte le esperienze
  </a>
</section>

<section class="home-section">
  <h2>Continuare a comprendere.</h2>

  <p>
    Riflessioni, approfondimenti tecnici,
    esperimenti e diari di sviluppo.
  </p>

  <p>
    <a href="{{ '/riflessioni/' | relative_url }}">
      Esplora le riflessioni
    </a>
  </p>

  <p>
    <a href="{{ '/devlog/' | relative_url }}">
      BookTrail dev log
    </a>
    — il diario di sviluppo di un servizio reale,
    in inglese.
  </p>
</section>

<section class="home-section home-contact">
  <h2>Parliamone.</h2>

  <p>
    Un progetto da realizzare, un problema
    da comprendere, un'idea sulla quale
    confrontarsi.
  </p>

  <p>
    Disponibile per nuove collaborazioni
    freelance da aprile 2027.
  </p>

  <div class="home-actions">
    <a class="action-primary"
       href="{{ '/contatti/' | relative_url }}">
      Contattami
    </a>
  </div>
</section>
