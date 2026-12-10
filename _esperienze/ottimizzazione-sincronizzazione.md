---
ref: exp-sync
layout: experience
title: Da quaranta minuti a pochi secondi
category: Ottimizzazione applicativa
summary: Un intervento circoscritto sul meccanismo di sincronizzazione, sfruttando informazioni già presenti nel sistema.
order: 1
featured: true
before: 40 minuti
after: Pochi secondi
---

## Il contesto

Una piattaforma Liferay consentiva a una redazione
centrale di definire le pagine di riferimento,
successivamente distribuite ai siti gestiti dalle
singole redazioni locali per la traduzione
dei contenuti.

In condizioni di carico, il processo di
sincronizzazione richiedeva circa quaranta minuti.

## L'analisi

Esaminando il meccanismo di sincronizzazione,
ho osservato che la raccolta delle pagine coinvolgeva
l'intero insieme dei contenuti, indipendentemente
dalle modifiche effettivamente apportate.

La struttura dati conteneva già i riferimenti
temporali necessari per individuare le differenze.

Non era quindi necessario riprogettare il processo
nel suo complesso.

## L'intervento

Ho modificato il meccanismo di raccolta delle pagine,
passando da una selezione completa a una selezione
delle sole differenze.

La modifica è stata implementata attraverso
un modulo OSGi personalizzato, intervenendo
in maniera circoscritta sul comportamento
della piattaforma.

## Il risultato

Il tempo di sincronizzazione è passato da circa
quaranta minuti a pochi secondi.

Le modifiche della redazione centrale sono diventate
disponibili alle redazioni locali praticamente
in tempo reale.

## La riflessione

Prima di cercare un modo più efficiente per eseguire
un'attività, vale la pena chiedersi se sia davvero
necessario eseguirla.

In questo caso, il miglioramento non è derivato
dall'introduzione di una nuova tecnologia,
ma da una migliore comprensione del sistema
esistente e delle informazioni che già possedeva.
