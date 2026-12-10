---
ref: exp-search
layout: experience
title: Progettare un sistema che possa evolvere
category: Progettazione architetturale
summary: Integrare nuove fonti informative in un sistema di ricerca senza doverne modificare l'architettura complessiva.
order: 2
featured: true
---

## Il contesto

Un sistema di ricerca doveva integrare contenuti
provenienti da fonti eterogenee: articoli, documenti
gestiti da un CMS e contenuti provenienti
dai social network.

L'obiettivo era consentire l'integrazione
di nuove fonti senza dover modificare
il funzionamento complessivo del sistema.

## La scelta progettuale

Ho definito un'interfaccia comune per rappresentare
i dati, separando la raccolta delle informazioni
dalla loro indicizzazione, ricerca e presentazione.

Elasticsearch è stato utilizzato come motore
di ricerca, sfruttandone le funzionalità native
di replica in una configurazione di produzione
a tre nodi.

L'aggiornamento dell'indice poteva avvenire
attraverso attività pianificate, controllando
il traffico in ingresso, oppure su richiesta
mediante un'API REST.

Anche la presentazione dei risultati seguiva
lo stesso principio: un modello dati comune
e modalità di rappresentazione specifiche
per le diverse tipologie di contenuto,
gestite attraverso un plugin JavaScript.

## Il risultato

L'integrazione di una nuova fonte richiedeva
l'implementazione di un endpoint e di un template
di rappresentazione.

Era sufficiente distribuire questi nuovi componenti,
senza riprogettare o ridistribuire l'intero sistema.

## La riflessione

Progettare per l'evoluzione non significa
necessariamente anticipare ogni possibile
esigenza futura.

Significa riconoscere ciò che può cambiare,
separarlo da ciò che rimane stabile
e rendere il cambiamento il più semplice possibile.
