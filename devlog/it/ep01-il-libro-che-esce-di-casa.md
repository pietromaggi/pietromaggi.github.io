---
ref: devlog-ep01
layout: devlog
title: "Episodio 1 – Il libro che esce di casa"
permalink: /devlog/it/ep01-il-libro-che-esce-di-casa/
description: "BookTrail dev log: come un obiettivo di una riga è diventato un MVP, e cosa è rimasto fuori."
---

# Episodio 1 – Il libro che esce di casa

_BookTrail dev log · Passo 1 del framework di system design: i requisiti · ~8 minuti di lettura_

> **In questo episodio:** come un obiettivo di una riga è diventato un MVP; tre modi per valutare una funzionalità; l'unica domanda che decide cosa entra e cosa resta fuori; e come capirò se funziona.

---

## Una copia dei *Promessi sposi* a Pavia

Il primo libro registrato sul server di produzione di BookTrail è stato una vecchia copia dei *Promessi sposi*. Città: Pavia. Distanza percorsa: 0,0 km. Lettori: 0.

Sulla mappa è un punto solo, ed è il punto più importante di tutto il progetto. BookTrail esiste perché quel punto si muova: qualcuno prende il libro, registra dove l'ha trovato, e il proprietario vede comparire una linea sulla mappa. Poi un'altra. Poi un'altra ancora.

Quel punto si è mosso un paio di settimane dopo. La storia comincia un lunedì sera, poco prima di mezzanotte, con un obiettivo definito male apposta.

## La domanda

**Cosa entra nella prima versione di un prodotto, e cosa resta fuori?**

## Una riga e due vincoli

Questo è il brief da cui sono partito (ho corretto solo i refusi):

> Goal: create a book sharing app.
> - implement at least one distinguishing feature that similar apps do not have
> - implement a "follow the book around the world" style of site

(Obiettivo: creare un'app per condividere libri, con almeno una funzionalità distintiva che app simili non hanno, e un sito in stile "segui il libro in giro per il mondo".)

È un progetto di formazione, ma ho deciso di trattarlo come un prodotto vero: persone vere lo avrebbero usato, e avrebbero continuato ad arrivare nuove funzionalità e nuovi vincoli. Questa sola decisione condiziona tutto quello che segue. Una demo deve *funzionare una volta*. Un prodotto deve *continuare a funzionare mentre cambia*.

Due parole sugli strumenti, una volta per tutte. Sviluppo BookTrail con un assistente di programmazione basato sull'intelligenza artificiale. Il frontend è interamente scritto dall'AI. Il backend lo scrivo in coppia con l'AI, e sono io a rivederlo, gestirlo in produzione e risponderne: se si rompe alle 3 di notte, il problema è mio, non dell'AI. Questo diario parla della parte che l'AI non può fare al posto mio: decidere cosa costruire, perché, e come capire se è stata la scelta giusta. Se cerchi qualcuno che scrive ogni riga a mano, questo non è il diario per te. Se ti interessano il giudizio, i compromessi e le evidenze, benvenuto a bordo.

Con un obiettivo così vago, la mossa peggiore è mettersi a scrivere codice. Quindi il primo risultato non è stato codice. È stato un **elenco di funzionalità candidate, ognuna con un punteggio**.

## Tre lenti su una funzionalità

Il primo elenco aveva 14 funzionalità, valutate da 1 a 5 per **impatto** e **difficoltà**. Quasi tutto prendeva 4 o 5 di impatto, e quando tutto è importante il punteggio smette di aiutarti a scegliere. Così ho diviso "impatto" in tre domande:

| Lente | La domanda a cui risponde | Cosa determina |
|---|---|---|
| **Impatto** | Risolve il bisogno principale dell'utente? Senza, l'app sembra rotta? | Se il prodotto ha senso, prima di tutto |
| **Wow** | Sorprende la prima volta? La gente la mostrerà a un amico? | Prima impressione, passaparola |
| **Ritorno** | Fa tornare le persone dopo settimane e mesi? | Fidelizzazione |

Alcuni risultati:

| Funzionalità | Impatto | Wow | Ritorno | Difficoltà |
|---|---|---|---|---|
| Passaporto del libro (codice univoco + etichetta QR stampabile) | 5 | 3 | 2 | 2 |
| Mappa del viaggio nel mondo | 5 | 5 | 3 | 3 |
| Avvisi email "Il tuo libro si è mosso!" | 5 | 3 | **5** | 2 |
| Posizione rispettosa della privacy (solo a livello di città) | 4 | 1 | 1 | 2 |
| ★ Capsula del tempo (un messaggio sigillato che si apre dopo X km o Y lettori) | 4 | **5** | 4 | 2 |
| ★ Note ancorate alle pagine, senza spoiler (i lettori lasciano note su una pagina; il lettore successivo le vede solo quando ci arriva) | 5 | 5 | 4 | **4** |

_★ = non offerta da app simili, per quanto ne so._

La parte interessante emerge confrontando le colonne, non solo i totali:

- **Gli avvisi email** prendono poco di wow (nessuno mostra un'email agli amici), ma il massimo di ritorno: sono loro a far tornare le persone.
- **La capsula del tempo** ha il wow più alto con una delle difficoltà più basse: il modo più economico per sorprendere gli utenti.
- **La posizione rispettosa della privacy** prende 1 sia di wow sia di ritorno. Gli utenti non se ne accorgono mai, eppure la loro fiducia dipende da questo.

**Il concetto:** un unico numero di "priorità" nasconde *tipi diversi* di valore. Lenti separate rendono esplicito il ragionamento: "la facciamo per far tornare le persone" è una frase su cui un team può discutere; "vale 4" no.

## Il coltello: il core loop si rompe senza?

I punteggi mettono in ordine le funzionalità, ma non dicono dove tagliare. Per questo servono due definizioni:

- **MVP** (minimum viable product, prodotto minimo funzionante): la versione più piccola di un prodotto che permette ancora a utenti veri di fare l'unica cosa per cui esiste. Il suo scopo è imparare, in fretta e a basso costo, se vale la pena costruire altro.
- **Core loop** (il ciclo principale): quell'unica cosa, scritta come la sequenza di passi che un utente ripete. Per BookTrail è così:

![Il core loop di BookTrail](/devlog/img/ep01-core-loop-it.svg)

A quel punto ogni funzionalità affronta la stessa domanda: **il core loop si rompe senza?**

| Funzionalità | Nell'MVP? | Perché |
|---|---|---|
| Passaporto del libro | ✅ Dentro | Senza codice, niente tracciamento. Ridotto a un codice generato e a un'etichetta stampabile. |
| Mappa del viaggio | ✅ Semplificata | È il vincolo "segui il libro". Puntine e linee su una mappa gratuita, senza animazioni. |
| Registrare "trovato qui / rilasciato là" | ✅ Semplificata | L'azione centrale. Città, data e una breve nota; le foto possono aspettare. |
| Avvisi di spostamento | ✅ Semplificati | Il motivo per tornare. Solo email, niente notifiche push. |
| Posizione rispettosa della privacy | ✅ Dentro | Quasi gratis dal primo giorno, costosa da aggiungere dopo. |
| ★ Capsula del tempo | ✅ Dentro | Copre il vincolo della "funzionalità distintiva" al costo più basso. |
| ★ Note ancorate alle pagine | ❌ Versione 2 | La funzionalità distintiva più forte, ma troppo difficile per una prima versione. |
| Moderazione | ⚠️ Minima | Un pulsante "segnala" e un'azione "nascondi" per l'amministratore. Niente di più. |

**"Costosa da aggiungere dopo"** è il miglior argomento per mettere in un MVP qualcosa di poco appariscente. Memorizza per un anno le posizioni GPS esatte, poi decidi di proteggere la privacy, e ti ritrovi con un anno di dati sensibili da ripulire. BookTrail memorizza solo il nome della città e coordinate arrotondate a circa 1 km, fin dalla primissima riga.

Poi ci sono gli **abilitatori**: gli account utente, la pagina del libro che si apre quando scansioni il QR code, una home page. Nessuno li chiama funzionalità, eppure senza di loro non funziona niente. Mettili nell'elenco.

## Una decisione che rimetterei in discussione

Tra le prime scelte (prima il web, interfaccia in inglese, il proprietario decide se la capsula si apre a chilometri o a lettori) una merita un secondo sguardo: **serve un account a tutti per registrare un libro.** La raccomandazione era di lasciare che chi trova un libro lo registri in forma anonima; io ho scelto l'account per tutti, per avere meno spam e un modello più semplice.

Oggi la rimetterei in discussione. E se il libro lo trova uno sconosciuto? È la persona da cui dipende l'intero ciclo, e quella con meno motivi per darsi da fare. Chiedergli prima di registrarsi è un motivo in più per lasciar perdere. E siccome BookTrail è andato online **solo su invito**, non può nemmeno registrarsi: può vedere la pagina del libro, ma *non può registrarne lo spostamento*.

Mantengo la decisione, consapevolmente: i primi utenti sono amici. Ma è scritta come rischio noto, insieme all'evento che mi costringerà a rivederla: il primo libro trovato da qualcuno fuori dalla cerchia.

## Come capirò se funziona?

Un MVP è un esperimento, quindi bisogna decidere come misurarlo **prima** che arrivino i risultati.

BookTrail per scelta **non ha strumenti di analytics**, ma non gli servono per cominciare: ogni passo del core loop lascia già una riga in una tabella. Qualche query SQL mi dice se i libri vengono trovati da qualcuno diverso dal proprietario, se le persone usano la capsula del tempo, se tornano nelle settimane successive.

Quelle righe registrano ciò che **è successo**. Su ciò che **non è successo** tacciono. Se l'ultima registrazione di un libro è di tre settimane fa, la tabella non può dirmi se è fermo su uno scaffale, se qualcuno l'ha trovato e non si è preso la briga di registrarlo, o se ci ha provato e ha rinunciato. Eppure sono proprio quei passi mancanti i punti in cui il ciclo si rompe. E con dieci amici invitati, anche i numeri che ci sono sono troppo pochi per significare molto.

Per questo parlerò anche con gli utenti: cinque brevi chiacchierate, di persona o al telefono, costruite attorno a una domanda: *"Cosa hai fatto l'ultima volta che hai avuto il libro tra le mani?"* Chiedere di fatti reali, non di opinioni ("lo useresti…?"), fa emergere i passi che il database non ha mai visto: l'etichetta che nessuno ha notato, la registrazione che è sembrata troppo faticosa. I dati dicono *cosa* hanno fatto le persone; le chiacchierate dicono *perché*, e cosa non hanno fatto.

## Uno sguardo critico

- **Le lenti le ha valutate una persona sola.** Wow e ritorno sono ipotesi finché non arrivano utenti veri; li rivaluterò dopo i primi riscontri.
- **Il rischio più grande non è tecnico.** È se uno sconosciuto si prenderà la briga di registrare un libro, e un MVP provato solo da amici risponde a questa domanda solo in parte.

## Cosa portarsi a casa

- Prima di scrivere codice per un obiettivo vago, **elenca e dai un punteggio** alle funzionalità candidate. Metterlo per iscritto è la forma di progettazione più economica.
- Usa **lenti separate** (impatto, wow, ritorno): trasformano "è importante" in un argomento.
- Taglia il perimetro con una domanda: **il core loop si rompe senza?** Poi elenca gli **abilitatori**.

## Il prossimo episodio

L'MVP era definito, costruito e funzionante sul mio portatile. La copia dei *Promessi sposi* era pronta a uscire di casa. Un'ultima domanda separava il portatile dal mondo reale, ed era molto meno romantica di mappe e capsule del tempo: *quante persone potevo davvero invitare?*

Ho stimato la capacità dell'intero sistema e l'ho misurata con un test di carico. Il limite non era il server, né il database, né la rete. Era una quota di **300 email al giorno**.

**Episodio 2: 450 utenti e una quota di email.**

_Cosa avresti tagliato da questo MVP che io ho tenuto? Dimmelo nei commenti._
