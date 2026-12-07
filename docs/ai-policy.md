# Policy IA personale

Documento interno (non pubblicato sul sito) redatto ai sensi dell'art. 4 del
Regolamento UE 2024/1689 (AI Act) — obbligo di alfabetizzazione IA in vigore
dal 2 febbraio 2025.

**Redatto il:** 2026-08-10
**Ultimo aggiornamento:** 2026-12-06 (aggiunto Gemini per le immagini)
**Da rivedere:** con cadenza annuale, o prima se cambiano gli strumenti usati
o il quadro normativo (vedi `docs/ai-facing-feature-checklist.md`).

## Strumenti di IA generativa utilizzati

- **Claude (Anthropic)** — assistente IA usato per: sviluppo e debug del
  codice di questo sito, stesura di bozze per gli articoli del blog,
  ricerca e verifica di informazioni (incluse normative, come in questo
  stesso documento). È anche lo strumento usato per la code review
  assistita descritta nell'articolo del blog dedicato.
- **Gemini (Google)** — uso occasionale, quasi esclusivamente per generare
  le immagini di copertina (hero) degli articoli del blog. Non viene usato
  per scrivere codice o testi.

Nessun altro strumento di IA generativa è attualmente integrato nel
workflow editoriale o di sviluppo.

## Per cosa NON viene usata l'IA

- Nessun trattamento automatizzato di dati personali di clienti o utenti
  del sito (form di contatto, cookie, analytics) coinvolge sistemi di IA.
- Nessuna decisione con effetti giuridici o significativi su terzi viene
  presa da un sistema di IA senza intervento umano.

## Principio guida: revisione umana sistematica

Ogni bozza di contenuto o modifica di codice prodotta con il supporto
dell'IA viene **sempre rivista, verificata e approvata personalmente**
prima di essere pubblicata o messa in produzione. Questo principio è:

1. la base per l'esenzione dall'obbligo di etichettatura dei contenuti
   generati da IA prevista dall'art. 50 §4 dell'AI Act (revisione
   editoriale umana con soggetto responsabile identificato — vedi la nota
   di trasparenza pubblicata in
   [Privacy Policy → Trasparenza sui Contenuti e Intelligenza
   Artificiale](https://www.leonardocastignani.it/privacy-policy/#ai-transparency));
2. la garanzia di qualità e correttezza tecnica per il codice e i
   contenuti pubblicati sotto il proprio nome.

## Impegno di aggiornamento (alfabetizzazione IA)

- Seguire le release note e i cambiamenti di comportamento degli
  strumenti IA usati, per capacità e limiti aggiornati.
- Tenersi informato sugli aggiornamenti normativi rilevanti (AI Act,
  linee guida della Commissione UE, decreti attuativi nazionali).
- Prima di introdurre un nuovo strumento IA nel workflow, valutarne
  brevemente lo scopo e aggiornare questo documento.

## Prima di aggiungere IA visibile ai visitatori del sito

Per qualsiasi funzionalità IA-facing (chatbot, generatore di contenuti,
raccomandazioni automatiche, ecc.), consultare prima
`docs/ai-facing-feature-checklist.md`.
