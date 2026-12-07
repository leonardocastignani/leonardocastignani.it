---
title: "Come Uso l'AI per il Code Review (Senza Delegarle il Giudizio)"
description: "Il mio flusso di lavoro per usare un assistente AI come secondo paio d'occhi nella code review: git diff, validazione, accessibilità e dove dico no."
cardDescription: "Come uso l'AI per revisionare git diff, validazione e accessibilità senza delegare le scelte architetturali."
pubDate: "2026-12-07"
updatedDate: "2026-12-07"
heroImage: "/blog/ai-code-review-flusso-lavoro-qualita-codice-italia.webp"
imageAlt: "Flusso di code review assistita dall'AI su git diff, validazione degli input e accessibilità WCAG, con supervisione umana finale."
imageTitle: "AI Code Review: Flusso di Lavoro e Qualità del Codice"
imageCaption: "Come integrare l'AI nella revisione di git diff, sicurezza e accessibilità mantenendo il giudizio architetturale umano."
tags: ["ai-innovazione", "sviluppo-software-qualita", "privacy-sicurezza"]
lang: "it"
alternateSlug: "ai-code-review-workflow-code-quality-software"
faqs:
  - question: "Come si usa l'AI per la code review senza ottenere suggerimenti superficiali?"
    answer: "Si passa all'assistente solo il git diff delle modifiche appena scritte, chiedendo di ignorare lo stile e di cercare casi limite, blocchi try/catch che nascondono errori e residui di debug. Su file interi e senza un obiettivo preciso le risposte restano quasi sempre generiche."
  - question: "Quando bisogna ignorare i suggerimenti dell'AI in una code review?"
    answer: "Quando propone astrazioni inutili che aumentano il debito tecnico, quando segnala come ridondanti regole di business del cliente che solo tu conosci, e quando suggerisce API o opzioni obsolete o inesistenti, da verificare sempre con il compilatore, la build e la documentazione ufficiale."
  - question: "Sviluppi software su misura con controlli di qualità del codice nelle Marche?"
    answer: "Sì. Dal mio studio a Civitanova Marche sviluppo siti, e-commerce e gestionali su misura in Astro e TypeScript, con revisione del codice assistita dall'AI ma sempre approvata da me. Così le aziende marchigiane e italiane ricevono software sicuro, accessibile e facile da mantenere."
---

Chi lavora come sviluppatore freelance o consulente indipendente conosce bene un limite strutturale della propria quotidianità: non c'è un collega senior seduto alla scrivania accanto pronto a revisionare ogni Pull Request prima del rilascio. Quando lavori da solo sul codice di un cliente, il rischio di sviluppare una "cecità da contesto" dopo ore passate sullo stesso file è altissimo.

Negli ultimi anni ho integrato stabilmente un assistente AI (nel mio caso Claude) nel processo di controllo qualità. Non lo uso per farmi scrivere intere applicazioni alla cieca, come invece succede nel [vibe coding](/blog/vibe-coding-ai-limiti-sviluppo-software-marche/), ma come un **secondo paio d'occhi instancabile** prima di ogni commit importante. La regola fondamentale resta non negoziabile: l'AI segnala e propone, ma il giudizio architetturale e la firma finale restano al 100% umani, lo stesso principio che dichiaro nella [sezione sull'intelligenza artificiale della mia Privacy Policy](/privacy-policy/#ai-transparency).

**In breve:** passo all'assistente solo il `git diff` delle modifiche appena scritte, con un prompt preciso, e gli chiedo di cercare casi limite, errori silenziosi, input non validati e problemi di accessibilità. Scarto ciò che complica il codice o ignora le regole del cliente, e verifico tutto con la build e la documentazione ufficiale.

## 1. Revisione Mirata del `git diff` Prima del Commit
Chiedere a un modello linguistico *"Controlla questo file da 600 righe e dimmi se va bene"* produce quasi sempre risposte superficiali o suggerimenti estetici inutili. Per ottenere un feedback reale, restringo sempre il campo d'azione alle sole modifiche appena scritte.

Prima di chiudere una funzionalità estraggo il diff con `git diff --staged` (le modifiche già in staging; senza `--staged` ottieni quelle non ancora aggiunte) e lo passo all'assistente con un prompt estremamente specifico:

```text
Rivedi solo questo git diff. Ignora stile e formattazione.
Cerca: casi limite, blocchi try/catch che nascondono errori,
console.log di debug e valori hardcoded.
Per ogni problema indica file, riga e motivo.
Se non trovi nulla, dimmelo invece di inventare suggerimenti.
```

L'ultima riga conta più di quanto sembri: senza, un modello tende a produrre sempre qualche osservazione, anche quando non ce n'è bisogno. Le categorie su cui lo faccio concentrare sono tre:
* **Casi limite (Edge Cases):** cosa succede se un array arriva vuoto, se una stringa contiene caratteri speciali o se una chiamata API esterna va in timeout?
* **Gestione degli errori silenziosi:** ci sono blocchi `try/catch` che inghiottono un'eccezione senza loggarla o senza restituire uno stato coerente all'interfaccia?
* **Dimenticanze da sviluppo:** variabili temporanee, `console.log` lasciati per debug o condizioni hardcodate durante i test.

## 2. Audit di Sicurezza e Validazione degli Input
Nei progetti dei clienti con endpoint API in Astro SSR o gestori di form che ricevono dati dall'esterno, uso l'AI per simulare il punto di vista di un revisore di sicurezza. Le chiedo esplicitamente di cercare modi per rompere quella specifica rotta.

Ad esempio, su un endpoint che riceve un payload JSON, verifico insieme all'AI che la validazione tramite **Zod** copra davvero tutti i campi, che non ci siano informazioni sensibili esposte nei messaggi di errore restituiti al client e che i controlli sui permessi avvengano sempre lato server prima di qualsiasi operazione sul database: è il tema del *Broken Access Control* che spiego nella [guida all'OWASP Top 10](/blog/owasp-top-10-vulnerabilita-sicurezza-siti-web-aziendali/). Capita che l'AI individui subito un parametro opzionale non validato che, sotto pressione, era sfuggito alla prima stesura.

Una precisazione di onestà: questo sito è statico e non ha endpoint di questo tipo (il form di contatto passa da Netlify Forms). Qui Zod lavora altrove: valida il frontmatter degli articoli in fase di build.

## Cosa Non Incollare nell'Assistente: Segreti e Dati dei Clienti
Un diff può contenere più di quanto sembri. Prima di condividerlo con un servizio esterno, ripulisci il materiale:
* **Segreti:** chiavi API, token, password e file `.env` non devono mai finire in un prompt.
* **Dati personali:** nomi, email o record reali presenti in fixture e log vanno sostituiti con dati finti, anche per ragioni di [conformità al GDPR](/blog/adeguamento-gdpr-2026-siti-web-pmi-marche/).
* **Contratto e riservatezza:** controlla se l'accordo con il cliente o un NDA limita l'uso di strumenti di terze parti sul suo codice, e verifica nelle impostazioni del servizio come vengono conservati e usati i dati inviati.

## 3. Leggibilità e Manutenibilità a Sei Mesi
Il codice viene letto molte più volte di quanto venga scritto. Quando riaprirò quel repository tra sei mesi per aggiungere una funzionalità richiesta dal cliente, dovrò capire al volo cosa fa ogni funzione senza dover decifrare enigmi.

Uso l'AI come "lettore esterno": le mostro un modulo appena completato e le chiedo di riassumere in tre righe cosa fa quel codice. Se l'assistente fraintende lo scopo di una funzione o fatica a seguirne il flusso logico, significa che i nomi delle variabili sono ambigui o che la funzione sta facendo troppe cose contemporaneamente. È un test immediato per capire se il codice è davvero auto-esplicativo, in linea con i principi del [clean code](/blog/vantaggi-clean-code-sviluppo-software-open-source/).

## 4. Controllo Accessibilità e Semantica HTML
Nei progetti frontend è facile concentrarsi sul layout visivo e dimenticare un attributo `aria-label` su un pulsante icona, un'associazione corretta tra `<label>` e `<input>` oppure una gestione incompleta della navigazione da tastiera in una modale. Passare il markup di un componente Astro all'assistente con un check dedicato all'accessibilità (WCAG) permette di intercettare queste sviste in pochi secondi.

È il tipo di dettaglio su cui ho lavorato anche su questo sito: nella [release v2.0.0](/blog/changelog-v2-0-0-tema-light-upgrade-astro-7-tailwind-4/) ho reso più espliciti gli `aria-label` del selettore di lingua e di altri controlli dell'header. Il quadro generale è nella mia [guida all'accessibilità web](/blog/sviluppo-siti-web-accessibili-a11y/).

## Dove Dico "No" all'AI: Il Filtro Umano
La parte più importante di questo flusso di lavoro non è cosa accetto dall'AI, ma **cosa scarto**. Accettare passivamente ogni suggerimento di refactoring è il modo più veloce per rovinare un progetto sano. Ci sono tre situazioni in cui ignoro sistematicamente i consigli del modello:

1. **L'accanimento verso l'astrazione (Over-engineering):** gli LLM hanno una forte tendenza a trasformare una funzione lineare e leggibile di 20 righe in tre classi astratte, un pattern Factory e due file di interfacce "per renderla più estensibile". Nel mondo reale delle PMI la complessità non richiesta è debito tecnico puro. Se il codice è chiaro, diretto e fa esattamente ciò che serve, non va complicato.
2. **La cecità verso le regole di business:** l'AI non partecipa alle call con i clienti. Se nel codice c'è un controllo apparentemente strano su un codice fiscale o un arrotondamento legato al gestionale contabile dell'azienda, l'assistente potrebbe segnalarlo come "logica ridondante" e proporre di rimuoverlo. Solo chi conosce il dominio del cliente sa perché quella riga esiste. Mi è successo anche con le mie regole: lavorando su questo blog, l'assistente aveva dedotto dai dati che ogni articolo dovesse avere al massimo due tag, perché nessuno ne aveva di più. La regola vera, che conoscevo solo io, era un'altra: tre.
3. **Suggerimenti su API inesistenti o obsolete:** capita ancora che un modello proponga opzioni di configurazione di TypeScript o direttive di Astro che appartengono a versioni vecchie o che non sono mai esistite. Ogni modifica proposta viene verificata sul compilatore, con la build e nella documentazione ufficiale.

## Un Esempio Reale su Questo Sito
Quando ho chiesto all'assistente di confrontare ciò che scrivo negli articoli con il codice di questo sito, ha trovato due problemi veri: il selettore di lingua dell'header ignorava `alternateSlug` e mandava sempre all'elenco generico del blog invece che alla traduzione dell'articolo, e tutti gli articoli saltavano da H1 a H3, così nel sommario ogni voce veniva mostrata come sotto-voce rientrata. Li ho verificati io nel codice prima di correggerli.

Il controllo tecnico di base, invece, resta deterministico. `astro check` segnala 0 errori e la build fa fallire la pubblicazione se, per esempio, una `description` supera i 160 caratteri. Non ho però una suite di test automatici: per un sito statico senza logica applicativa il cancello che conta è la build. Dove c'è logica applicativa i test restano indispensabili, come spiego in [Testing & Debugging](/blog/testing-debugging-sviluppo-software-sicuro/).

## Conclusione
Integrare l'intelligenza artificiale nella code review non serve a lavorare con meno attenzione, ma a elevare lo standard qualitativo di ciò che consegno. L'AI è uno strumento straordinario per individuare sviste meccaniche e punti ciechi, ma la responsabilità di un'infrastruttura stabile, sicura e allineata agli obiettivi di business non è delegabile a nessun algoritmo.
