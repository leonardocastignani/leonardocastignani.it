---
title: "Ottimizzazione Immagini in Astro: astro:assets, Sharp e Formati Moderni"
description: "Come usare astro:assets, Sharp e il componente Image per convertire in WebP/AVIF e servire immagini responsive senza sacrificare il Largest Contentful Paint."
cardDescription: "Pipeline astro:assets e Sharp: conversione automatica in WebP/AVIF e immagini responsive per massimizzare l'LCP."
pubDate: "2026-11-30"
updatedDate: "2026-11-30"
heroImage: "/blog/ottimizzazione-immagini-astro-assets-sharp-webp-avif-lcp-italia.webp"
imageAlt: "Schema della pipeline astro:assets e Sharp che converte un'immagine in varianti WebP e AVIF responsive per migliorare l'LCP."
imageTitle: "Ottimizzazione Immagini in Astro: Sharp, WebP e AVIF"
imageCaption: "Conversione automatica in WebP e AVIF, immagini responsive e priorità di caricamento per proteggere LCP e CLS."
tags: ["sviluppo-astro-performance", "seo-tecnica", "case-study"]
lang: "it"
alternateSlug: "image-optimization-astro-assets-sharp-webp-avif-lcp"
faqs:
  - question: "Qual è la differenza tra src/assets/ e public/ in Astro?"
    answer: "I file in public/ vengono copiati così come sono, senza ottimizzazione. Le immagini importate da src/assets/ passano invece per astro:assets e Sharp: vengono ridimensionate, convertite (di default in WebP) e ricevono width e height calcolati, che evitano il Cumulative Layout Shift."
  - question: "Come si proteggono LCP e CLS con le immagini in Astro?"
    answer: "Per il CLS basta importare l'immagine da src/assets/, così Astro inserisce width e height. Per l'LCP, sull'immagine in cima alla pagina si usa la prop priority, che imposta loading eager, decoding sync e fetchpriority high. Tutte le altre immagini restano lazy, che è il default."
  - question: "Ottimizzi le immagini di siti aziendali ed e-commerce in Astro nelle Marche?"
    answer: "Sì. Dal mio studio a Civitanova Marche configuro per siti aziendali ed e-commerce in Astro la pipeline astro:assets con Sharp, le immagini responsive e la priorità di caricamento della hero, verificando LCP e CLS sulla build reale, anche per le immagini provenienti da un CMS headless."
---

Le immagini sono tra le risorse più pesanti di una pagina web. Puoi scrivere il JavaScript più pulito del mondo e distribuire l'HTML su una rete Edge globale, ma se carichi nella hero una fotografia da 4 MB esportata direttamente da una fotocamera, il tuo **Largest Contentful Paint (LCP)** crollerà e gli utenti su rete mobile abbandoneranno la pagina prima ancora di leggerne il titolo.

Uno dei motivi per cui scelgo **Astro** per i progetti dei miei clienti è la sua pipeline integrata di gestione degli asset: il modulo `astro:assets`. Nei flussi di lavoro tradizionali lo sviluppatore (o peggio, il cliente dal pannello di un CMS) deve ricordarsi di comprimere e ridimensionare ogni foto prima di caricarla. Astro automatizza l'intero processo in fase di build grazie a **Sharp**, una libreria Node.js veloce basata su libvips.

**In breve:** importa le immagini da `src/assets/` e usa il componente `Image` di `astro:assets`. Astro le ridimensiona e le converte con Sharp in fase di build (di default in WebP), calcola `width` e `height` per evitare il CLS e, con la prop `priority`, protegge l'LCP dell'immagine in cima alla pagina. Alla fine trovi anche i numeri reali di questo sito, compresi i punti in cui non applico ancora quello che consiglio.

## `src/assets/` vs `public/`: la regola fondamentale
Il primo errore che vedo su molti progetti Astro è salvare le immagini nella cartella `public/`. Tutto ciò che finisce lì viene copiato così com'è nella build finale, saltando qualsiasi ottimizzazione.

Per attivare la pipeline, le immagini devono risiedere in `src/assets/` ed essere importate. Quando importi un'immagine, Astro ne legge i metadati reali al momento della compilazione, calcola le proporzioni esatte e inietta automaticamente `width` e `height` nel tag HTML finale. Il browser riserva lo spazio prima del download e il **Cumulative Layout Shift (CLS)** resta sotto controllo. Nelle Content Collections lo stesso risultato si ottiene dichiarando il campo nello schema con l'helper `image()` al posto di una semplice stringa.

`public/` non è sbagliato in assoluto: è il posto giusto per ciò che deve avere un URL stabile e non va elaborato, come favicon, `robots.txt` o le immagini Open Graph. È sbagliato per le immagini che compaiono nel contenuto della pagina.

## Il Componente `Image` e la Conversione in WebP e AVIF
Sotto il cofano Astro usa **Sharp** per ridimensionare i file e convertirli in formati di nuova generazione. Se non indichi nulla, il formato di output è **WebP**. Con il componente `Image` puoi scegliere un altro formato e la qualità con poche props:

```astro
---
import { Image } from 'astro:assets';
import productPhoto from '../assets/macchinario-industriale.jpg';
---

<Image
  src={productPhoto}
  alt="Dettaglio del macchinario industriale in funzione"
  format="avif"
  quality={80}
  width={800}
/>
```

Il testo alternativo non è opzionale: se manca `alt`, Astro interrompe la build con un errore. Un ottimo promemoria per l'[accessibilità](/blog/sviluppo-siti-web-accessibili-a11y/), che spesso nasce proprio da queste piccole costrizioni.

Come ordine di grandezza, WebP pesa in media il 25-35% in meno di un JPEG a parità di qualità percepita e AVIF fino al 50% in meno. Sono medie, non garanzie: sul mio sito ho un controesempio, che trovi più sotto. AVIF ha poi un costo: è più lento da codificare, quindi allunga i tempi di build quando le immagini sono molte.

## Immagini Responsive: `widths`, `sizes` e `Picture`
Servire un'immagine larga 1600 pixel su uno smartphone largo 390 pixel significa far scaricare all'utente quattro volte i pixel che lo schermo può mostrare.

Per risolvere il problema, `astro:assets` genera più varianti della stessa immagine tramite le props `widths` e `sizes`. Quando vuoi combinare più formati moderni con un fallback automatico per i browser più datati, usa il componente `Picture`:

```astro
---
import { Picture } from 'astro:assets';
import teamBanner from '../assets/team-ufficio.jpg';
---

<Picture
  src={teamBanner}
  alt="Il team di sviluppo al lavoro in ufficio"
  formats={['avif', 'webp']}
  widths={[400, 800, 1200]}
  sizes="(max-width: 640px) 400px, (max-width: 1024px) 800px, 1200px"
/>
```

In fase di build Astro genera tutte le varianti e produce un elemento `<picture>` con `srcset`: il browser sceglie da solo il formato più leggero tra quelli supportati e la risoluzione adatta al viewport. Nelle versioni recenti di Astro (su questo sito, la 7) puoi anche impostare `layout="constrained"` sul singolo componente, oppure `image.layout` in `astro.config.mjs`, e lasciare che sia Astro a generare `srcset` e `sizes` al posto tuo.

## Proteggere l'LCP: Mai `loading="lazy"` sulla Hero
Di default `Image` e `Picture` applicano `loading="lazy"` e `decoding="async"`. È l'impostazione ideale per tutto ciò che sta sotto la piega, perché non consuma banda finché l'utente non scorre la pagina.

Lasciare però `loading="lazy"` sull'immagine principale visibile al caricamento, che nella maggior parte dei layout è proprio l'elemento LCP misurato da Google, è uno degli errori di performance più dannosi. Il browser aspetta il calcolo del layout prima di avviare il download dell'immagine più importante dello schermo, e il rendering ritarda anche di centinaia di millisecondi: lo stesso ragionamento che applico al [Critical CSS e alle risorse render-blocking](/blog/critical-css-render-blocking-first-paint-astro/) e al [lazy loading avanzato](/blog/lazy-loading-avanzato-astro-performance-siti-web-marche/).

Per la hero la prop da usare è `priority`: imposta in un colpo solo `loading="eager"`, `decoding="sync"` e `fetchpriority="high"`.

```astro
---
import { Image } from 'astro:assets';
import heroCover from '../assets/hero-cover.jpg';
---

<Image
  src={heroCover}
  alt="Panoramica della piattaforma digitale"
  width={1400}
  priority
/>
```

Con `loading="eager"` e `fetchpriority="high"` comunichiamo al browser di scaricare la risorsa con la massima priorità, in parallelo al CSS critico. Il default lazy ha morso anche me: il logo nell'header, che è sopra la piega, ho dovuto forzarlo a `loading="eager"`.

## Immagini Remote: Autorizzare i Domini
Se i contenuti arrivano da un CMS headless o da un bucket cloud esterno, Astro non ottimizza immagini remote arbitrarie, per evitare abusi o costi imprevisti in fase di build. Basta autorizzare i domini fidati in `astro.config.mjs`, con `domains` oppure con `remotePatterns` se serve restringere protocollo e percorso:

```javascript
import { defineConfig } from 'astro/config';

export default defineConfig({
  image: {
    domains: ['cdn.tuodominio.it', 'images.unsplash.com'],
  },
});
```

Una volta autorizzato il dominio, le immagini esterne passate a `Image` vengono scaricate, elaborate da Sharp e servite localmente nei formati moderni. Per le immagini remote servono `width` e `height` espliciti, oppure la prop `inferSize` per farle ricavare ad Astro.

## Come lo Applico su Questo Sito (e Dove Ancora No)
Prima di consigliare qualcosa, controllo cosa faccio io. Ecco lo stato reale di questo sito, misurato sulla build di produzione:

* **Foto profilo nella home.** Il sorgente è un JPEG da circa 301 KB in `src/assets/`. Il componente `Image` ha `quality={80}`, `widths={[192, 256, 384, 512]}` e `sizes`: Astro genera quattro varianti WebP da circa 10, 18, 40 e 75 KB e il browser sceglie quella adatta allo schermo.
* **Il controesempio sul formato.** Lo stesso scatto convertito in WebP alla dimensione piena (1152×1201 px), a qualità 80, pesa circa 316 KB: più del JPEG di partenza. Il guadagno reale non viene dal formato ma dal ridimensionamento.
* **Un mio errore.** Fino a poco fa l'avatar del box autore, che compare in fondo a ogni articolo, era un `Image` senza `widths` né `sizes`: serviva un unico WebP da circa 370 KB per un cerchio largo 96 o 112 px. Essendo lazy e sotto la piega non toccava l'LCP, ma sprecava banda. Ora ha le varianti responsive.
* **Le hero degli articoli.** Sono file WebP già pronti in `public/blog/`, fino a circa 170 KB ciascuno. Nella pagina dell'articolo la hero ha `loading="eager"`, `fetchpriority="high"` e `width`/`height` espliciti, quindi LCP e CLS sono protetti. Fuori dalla pipeline restano però le varianti responsive e AVIF: nelle card dell'elenco del blog la stessa immagine da 1200 px viene mostrata in un riquadro molto più piccolo. Un vantaggio collaterale è l'URL stabile, riusato come immagine Open Graph.

Spostare le hero in `src/assets/` con `image()` nello schema è il margine di miglioramento più grande che vedo su questo sito: richiede di spostare i file e aggiornare ogni articolo, ma porterebbe varianti responsive e formati moderni su ogni pagina.

## Conclusione
Automatizzare l'ottimizzazione delle immagini a livello di architettura libera i clienti dal peso tecnico di gestire file e risoluzioni, e fa in modo che ogni nuovo articolo o scheda prodotto mantenga buoni punteggi Core Web Vitals nel tempo, con effetti diretti sulla [velocità e sulle vendite](/blog/velocita-sito-web-impatto-vendite-seo/). Il consiglio vale però solo se lo si verifica: misura la build reale, come spiego nella [guida ai Core Web Vitals 2026](/blog/ottimizzazione-seo-tecnica-core-web-vitals-2026/), e correggi anche ciò che hai tralasciato nel tuo stesso sito.
