---
ref: reflections
layout: default
title: Riflessioni
description: Riflessioni sull'ingegneria del software, approfondimenti tecnici, esperimenti e diari di sviluppo.
---

<p class="eyebrow">Riflessioni</p>

# Continuare a comprendere.

<div class="accent-line" aria-hidden="true"></div>

Uno spazio per fermarsi a ragionare, approfondire,
sperimentare e condividere ciò che si impara.

Scrivo di ingegneria del software, di progettazione,
di formazione e delle domande che emergono
durante il lavoro.

Non necessariamente per trovare risposte definitive,
ma per comprendere meglio i problemi
e osservare le cose da prospettive differenti.

---

## Riflessioni e approfondimenti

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
        {{ article.date | date: "%d/%m/%Y" }}
      </time>
      {% endif %}
    </p>

    <a href="{{ article.url | relative_url }}">
      Leggi l'articolo →
    </a>

  </article>
  {% else %}
  <p>
    Le prime riflessioni sono in preparazione.
  </p>
  {% endfor %}
</div>

---

## Diari di sviluppo

Raccontare un progetto mentre prende forma
significa condividere non soltanto i risultati,
ma anche le domande, le decisioni,
gli esperimenti e i ripensamenti.

<div class="devlog-project">

  <p class="eyebrow">
    Progetto personale · In inglese
  </p>

  <h3>BookTrail</h3>

  <p>
    Un progetto nato per approfondire Spring Boot
    e diventato un'occasione per esplorare
    la progettazione, lo sviluppo e la messa
    online di un servizio reale.
  </p>

  <p>
    Un diario di sviluppo nel quale racconto
    il percorso, non soltanto la destinazione.
  </p>

  <a href="{{ '/devlog/' | relative_url }}">
    Esplora il dev log →
  </a>

</div>

---

> Comprendere qualcosa significa anche
> imparare a osservarla da un altro punto di vista.
