---
ref: profile
layout: default
title: Profilo
description: Il mio percorso professionale, la curiosità e i principi che guidano il mio lavoro di ingegnere del software.
---

<p class="eyebrow">Profilo</p>

# Chi sono.

<div class="accent-line" aria-hidden="true"></div>

<div class="profile-intro">
  <div>
    <h2>Curioso, per professione e per natura.</h2>

    <p>
      Sono un ingegnere del software freelance con
      25 anni di esperienza nella progettazione,
      nello sviluppo e nell'evoluzione di applicazioni.
    </p>

    <p>
      Integro il lavoro di sviluppo con la formazione
      tecnica e il mentoring, aiutando gli sviluppatori
      ad acquisire metodo, autonomia e capacità
      di scelta critica.
    </p>
  </div>

  <div class="profile-photo">
    {% assign photo = site.static_files | where: "path", "/assets/img/profilo.jpg" | first %}
    {% if photo %}
      <img src="{{ photo.path | relative_url }}"
           alt="Ritratto di Pietro Maggi">
    {% endif %}
  </div>
</div>

---

## Da dove nasce tutto

Avevo undici anni quando vidi il mio primo videogioco
su un home computer che aveva acquistato mio fratello.

Volevo creare *quello*.

Non soltanto videogiochi: volevo capire come fosse
possibile muovere quelle cose sullo schermo,
dare loro vita.

Quella curiosità mi ha accompagnato attraverso
la scuola tecnica e la facoltà di ingegneria.

Mi sono appassionato alla matematica, cercando
punti di vista sempre nuovi per spiegarmi le cose,
comprenderle e ricordarle.

Gli algoritmi di ottimizzazione, i sistemi operativi,
la robotica: ogni nuova conoscenza apriva
altre possibilità.

Oggi, dopo 25 anni di professione, quella curiosità
è ancora qui. La voglia di comprendere il mondo,
la tecnologia, le persone e me stesso.

E magari, prima o poi, scrivere un videogioco
sul 6502.

---

## Il mio percorso

Mi sono laureato in Ingegneria Informatica
all'Università di Pavia.

Nel corso della mia attività professionale
mi sono occupato principalmente di applicazioni
enterprise in Java, progettazione architetturale,
integrazione di sistemi e manutenzione evolutiva.

Lavorare su sistemi esistenti mi ha insegnato
quanto sia importante comprendere il software
prima di modificarlo.

Negli ultimi anni ho dedicato una parte significativa
della mia attività alla formazione tecnica
e all'affiancamento di nuovi sviluppatori.

Un'esperienza che ha rafforzato la mia convinzione:
la crescita del software e quella delle persone
che lo sviluppano possono procedere insieme.

<div class="profile-stats">
  <div>
    <span class="stat-value">25 anni</span>
    <span class="stat-label">
      Di esperienza professionale
    </span>
  </div>

  <div>
    <span class="stat-value">20+</span>
    <span class="stat-label">
      Sviluppatori affiancati
    </span>
  </div>
</div>

---

## In cosa credo

Credo nella teoria come strumento di comprensione
e nel pragmatismo come criterio di scelta.

Credo che la qualità di una soluzione non dipenda
dalla sua sofisticazione tecnologica, ma dalla sua
adeguatezza al problema che deve risolvere.

Credo nella semplicità, nella chiarezza
e nella responsabilità delle decisioni.

Credo che sviluppare software significhi
comprendere problemi e costruire soluzioni,
non semplicemente eseguire task.

Credo che formare uno sviluppatore significhi
trasmettergli un metodo, non soltanto delle nozioni.

Credo che si possa essere professionisti competenti
senza essere infallibili, appassionati senza essere
ossessionati, responsabili senza sacrificare
la propria vita.

> Ogni intervento dovrebbe lasciare il software
> più comprensibile e chi ci lavora più autonomo.

---

## Approfondire

Il mio percorso professionale è raccontato
anche attraverso le esperienze e le riflessioni
che condivido in questo sito.

- [Esperienze professionali]({{ '/esperienze/' | relative_url }})
- [Riflessioni]({{ '/riflessioni/' | relative_url }})

{% assign cv = site.static_files | where: "path", "/assets/docs/curriculum.pdf" | first %}
{% if cv %}
<div class="home-actions">
  <a class="action-secondary"
     href="{{ cv.path | relative_url }}">
    Scarica il curriculum vitae (PDF)
  </a>
</div>
{% endif %}
