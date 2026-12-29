# Athena's — Erboristica Site · Contesto Progetto

> **⚠️ IMPORTANTE PER CLAUDE — INIZIA QUI**:
> 1. Leggi **[HANDOFF.md](HANDOFF.md)** — ultimi lavori (sessione mag 2026), setup ambiente e cosa resta da fare.
> 2. Leggi **[KNOWLEDGE.md](KNOWLEDGE.md)** — azienda, 4 brand, tutti i prodotti con attivi/claim/note olfattive, estratti dai documenti ufficiali in [`_docs/`](_docs/). Contiene anche le **discrepanze/decisioni aperte** col cliente.
> 3. Leggi la **sezione HANDOFF** in cima a [PROGRESS.md](PROGRESS.md) e poi il resto per lo storico completo.
> 4. Aggiorna PROGRESS.md / HANDOFF.md dopo ogni modifica significativa.
>
> **Documenti ufficiali sorgente**: `_docs/` (catalogo 2026, brief Everby, brochure Sphea, testi sito docx).

## 🔥 In una frase
Stiamo lavorando alle **93 schede prodotto** (`prodotto.html?id=...`): layout zig-zag già definito, 4 foto per prodotto. Le foto vanno generate con **Higgsfield** tramite "ricette" che l'utente compila in `Desktop/_athena_gallery/ricette.html` ed esporta come CSV.

## 📌 Path chiave fuori dal repo
- **Backup completo server**: `C:\Athena_Backup\` (26.7 GB offline)
- **Gallery foto + strumenti**: `C:\Users\jagio\Desktop\_athena_gallery\` (con `index.html`, `stile.html`, `ricette.html`)
- **Backup vecchio sito** (per reference layout): `C:\Users\jagio\Desktop\erboristica-site-backup-2026-05-06\`
- **Script Python helper**: `C:\Users\jagio\Desktop\_athena_inventory\`
- **CSV selezioni utente**: `C:\Users\jagio\Downloads\athena_selezioni_2026-05-26.csv` (573 foto USA)
- **Zip gallery condivisibile**: `C:\Users\jagio\Desktop\athena_gallery_DA_CONDIVIDERE.zip` (21 MB per WeTransfer)


## Cos'è questo progetto
Sito web statico per **Athena's s.r.l.**, manufacturer di cosmetica naturale dal 1969, Pianoro (BO).
HTML puro + CSS tokens, zero framework. Niente TypeScript, niente build step.

## Stack tecnico
- HTML statico, un file per pagina
- `assets/tokens.css` — tutti i design token (colori, font, spacing, motion)
- `assets/app.js` — logica condivisa: `initAthenas(pageKey)` inietta topbar + footer + scroll reveal + i18n
- `assets/data.js` — dati prodotti
- Font: Fraunces (display), Cormorant Garamond (serif), Inter (sans)
- Niente dipendenze esterne oltre Google Fonts

## Struttura pagine
| File | Pagina | Hero style |
|------|--------|-----------|
| `azienda.html` | Homepage/Azienda | Dark botanico con parallax JS, 3D tilt cards, word-by-word reveal |
| `brand.html` | Portfolio brand | Editorial Presence — sticky scroll, pannello testo sx cambia con slide dx |
| `catalogo.html` | Linee prodotto | Split dark + 10 linee alternanti testo/immagine con filtri brand |
| `sostenibilita.html` | Sostenibilità | Full-height verde foresta + numeri impatto + pilastri + 8 certificazioni |
| `laboratorio.html` | Laboratorio R&S | Scuro scientifico con cerchi concentrici animati + 4 fasi processo |
| `contatti.html` | Contatti | Minimal crema + form + placeholder mappa |

## Regole di sviluppo
- Leggere sempre il file prima di modificarlo
- Un file alla volta, confermare se tocca più di 2 file
- Niente TypeScript, niente framework, niente dipendenze
- Niente commenti ridondanti nel codice
- Niente emoji nel codice o nei file
- I commenti `<!-- SOSTITUIRE: ... -->` vanno preservati finché non ci sono immagini reali
- Scroll reveal: `[data-reveal]` + `.is-visible` via IntersectionObserver (già in app.js)
- i18n: `data-it="..."` `data-en="..."` su ogni elemento testuale

---

## INFO AZIENDA (da DOCX "TESTI PER SITO")

### Athena's s.r.l.
- **Fondata**: 1969 da **Antonio Venturino e Luisa Sanguettoli** a Pianoro (BO)
- **Sede produzione**: Via del Lavoro 32, 40065 Pianoro (BO) — stessa fabbrica dal 1969
- **Origini**: detergenza + oggettistica regalo (saponi artistici scolpiti, bagni schiuma, sali profumati). Cosmetica trattante dal 2000
- **Seconda generazione**: figli **Alessandro** e **Gloria** entrati in azienda fine anni '80 / inizio '90
- **Vegan da sempre** — scelta dell'azienda da prima che diventasse trend
- **Fotovoltaico**: copre oltre **80%** del fabbisogno energetico
- **Certificazioni (chiarito da Athena's, giu 2026)**: si parla di "certificazione" SOLO per **Plant Based (Bioagricert)** e **ISO 22716 (GMP)** — le uniche con sistema di gestione + audit di terza parte in azienda. Tutto il resto NON è certificazione: Dermatologico/Nichel-Cromo-Cobalto = **test** di laboratorio; Made in Italy / OPIMM = **garanzie/collaborazioni**; Vegan = **scelta di formulazione dichiarata**. **NON più VeganOK** (non più iscritti), **NON più biologico**, **niente ISO 14001** sul sito (non sostanziata). Niente "CAPA" né "8 audit" (max 2). Un occhio del settore/estero nota subito i claim gonfiati.
- **Formula**: 0% petrolchimici, siliconi, coloranti sintetici — 95%+ ingredienti naturali

### Cose da NON dire sul sito (decisioni utente)
- Niente "biologico" / "bio certificato" (anche se storicamente vero, non lo siamo più)
- Niente partnership USA / export
- Niente "mass market" né "grande distribuzione" / "GDO" (svaluta percezione)
- Niente "era gourmand" (Mojito, biscotto, ecc. → evitare)
- Tricobio (brand storico 2018, NON più attivo) — non menzionare
- **Spaccio aziendale** (decisione giu 2026): questione chiusa, **non deve essere menzionato da nessuna parte** — né testi, né meta, né dati/Schema.org (rimosso da contatti.html, index.html JSON-LD, data.json, data-inline.js, search-data.js)

---

## I 4 BRAND

### 1. L'Erboristica (dal 2010)
Primo brand di casa Athena's. Cosmetica naturale per viso, capelli, corpo. 10 linee, 250+ referenze.
Colori: verde/forest `#2d3a2e`, gold `#c9a96e`, sage `#5a6b4e`
**10 linee prodotto:**

| # | Linea | Prodotti | Attivi chiave | Palette visiva |
|---|-------|----------|---------------|----------------|
| 01 | Antietà Globale | 8 | Peptidi biomimetici, HA multimolecolare, rosa selvatica | Verde giada e bianco, luminoso (`#2e9e82` su `#e9f5f0`) |
| 02 | Estratti Botanici | 25 | Calendula, camomilla, echinacea, rosmarino, lavanda, melissa | Verde botanico |
| 03 | Argan | 9 | Olio argan biologico estratto a freddo | Amber/gold, noci di argan, superficie sabbiosa |
| 04 | Cocco & Monoï | 7 | Olio di cocco + monoï di Tahiti | Bianco/azzurro chiaro, tropicale |
| 05 | Mandorle Dolci | 6 | Olio mandorle dolci emolliente | Rosa/soft rose, piedistalli ceramica, fiori mandorlo |
| 06 | Purysens | 4 | Hypoallergenico, parfum free, testato dermato | Azzurro polvere, minimal |
| 07 | Skincare Innovation | 12+ | Doppia Detersione (K-beauty), Pearls (microsfere), Mineral Infusions (bifasici) | Lavanda/viola (detersione), perle colorate (pearls), teal/acqua (infusions) |
| 08 | Illumià | 2 | Niacinamide, vitamina C liposomiale, estratto liquirizia | Oro caldo/ocra |
| 09 | Nutra Repair | 4 | Olio baobab, burro karité, ceramidi vegetali | Terracotta/ruggine arancio |
| 10 | Uomo | 12 | Dopobarba, idratanti, detergenti, balsami | Blu/grigio-blu, maschile (`#5a6e9a` su `#d4dce6`) |

---

### 2. Everby (dal 2024)
K-beauty Gen Z con etica Athena's. Texture gel, formule waterless, packaging iridescente/teal.
Colori: verde acqua/teal `#5fb6ab` e `#74d0c4` su sfondo `#eef6f4`, riflessi iridescenti. NON rosa.
**Prodotti su erboristica.com (5):**
- Cica Cloud
- Milky Rice
- No Cry Zone
- Pepti Boom
- (+ 1 extra)

**Prodotti named (6):**
- Don't Call Me Panda
- Feel Butter
- Lash Me
- Pump & Plump
- Stay Porefect
- Yes I Glow

---

### 3. Kaley (dal 2022)
Profumi roll-on in olio concentrato, senza alcol. 10ml, €19,60 cad.
Colori brand: magenta/bordeaux `#e58aa8` e `#a8385e` su sfondo `#f4e6ec`. Packaging jewel-tone geometrico (teal, burgundy, purple, orange, ambra) per le singole fragranze.
**6 fragranze (+1):**
- Crystal Rouge
- Dark Sea
- Golden Hour
- Monty Tonka
- Spring Symphony
- Sweet Whisper
- Moka Rose

---

### 4. Sphea (dal 2025)
Alta gamma. Tecnologia perle di biopolimeri marini che rilasciano il principio attivo per pressione.
Colori: blu profondo `#4a6aa0` / `#1d3157` e bianco ghiaccio `#eef1f7` (come da `linee/sphea.html`). NON nero/oro.
**5 sieri:**
- Anti Pollution Face Serum (Ectoin)
- Eyelift Perfector (Argireline + Uplevity)
- Radiant Up-Lift (Uplevity + Vitamina C)
- Sculpt & Firm Body Serum (Actigym)
- Slim Silhouette Body Serum (Nocturshape)

---

## VISUAL LANGUAGE DAL CATALOGO (JPG analizzati)

### Copertina catalogo
4 quadranti: Antietà (verde giada, luminoso), Everby (holographic teal), Kaley (scatola rosa Moka Rose), L'Erboristica Argan (gold).
Titolo: "ATHENA'S ITALY MANUFACTURER SINCE 1969"

### Palette fotografica per linea
- **Antietà**: verde giada e bianco, luminoso e pulito, molto premium
- **Argan**: ambra/gold caldo, noci di argan, superficie sabbiosa
- **Cocco/Monoï**: bianco/azzurro chiaro, estetica tropicale
- **Mandorle Dolci**: rosa/soft rose, piedistalli ceramica, fiori
- **Nutra Repair**: terracotta/ruggine, olio di baobab
- **Purysens**: azzurro polvere, clean minimal
- **Doppia Detersione**: lavanda/viola, sistema due flaconi
- **Illumià**: oro caldo/ocra, ritratto pelle luminosa
- **Pearls Face Serum**: 3 sieri con perle colorate (rosa/blu/giallo) su superfici geometriche, molto premium
- **Mineral Infusions**: teal/acqua, spray bifasici, splash d'acqua
- **Everby**: holographic iridescente, teal/mint, spread Gen Z
- **Kaley**: magenta/bordeaux, packaging jewel-tone geometrico (teal, burgundy, purple, orange), editoriale tropicale
- **Uomo**: blu/grigio-blu, editoriale maschile

---

## STATO ATTUALE (Maggio 2026)

### Online
- Sito pubblicato su **Netlify**: https://creative-sunburst-9a3c92.netlify.app
- Repo GitHub `JayThug-The-Coder/erboristica-site` con **deploy automatico** ad ogni push
- Vedi `PROGRESS.md` → sezione "SESSIONE Maggio 2026" per dettaglio deploy/cleanup/UI

> ⚠️ **NETLIFY SERVE URL "PULITI" SENZA `.html`** (`/prodotto` non `/prodotto.html`). Causa discrepanze online↔locale: ogni JS che fa match sul path (`pathname`, `=== 'x.html'`, regex `\.html$`) si **rompe SOLO online** (è così che sparivano il tasto Indietro e la palette cookie). REGOLA: qualunque controllo sul path deve essere **estensione-agnostico** (`.replace(/\.html$/,'')` o `(\.html)?$`). In locale (`file://`/dev) i bug non si vedono perché l'URL ha `.html`. Quindi: **se "sul file è giusto ma online no", sospettare (1) deploy non ancora pushato, (2) bug URL-puliti.**

> 🔎 **PRIMA DI OGNI PUSH — audit rapido** (proattività richiesta dall'utente): controllare path immagine nei dati vs file su disco (refuso tipo `stay-porefect` vs `stay-po`), `data-it` senza `data-en` (l'i18n crasha in EN), controlli `.html` nel path, link interni. Vedi PROGRESS round 4 per gli script di audit usati.

### Completato
- [x] Tutte le 15 pagine reali costruite e responsive (desktop + mobile)
- [x] Pagine brand individuali `linee/erboristica.html`, `everby.html`, `kaley.html`, `sphea.html`
- [x] Pagina dinamica linea singola `linee/linea.html?id=...`
- [x] Privacy e Cookie policy via embed Iubenda
- [x] SEO completa, Schema.org, GA4, cookie banner
- [x] Infrastruttura deploy (GitHub + Netlify, auto-publish)

### Da fare (agg. 31 mag, round 4)
- [ ] **PUSH**: round 3-4 sono ancora **solo locali** (round 1-2 già online). `git push` per allineare Netlify (back-button, foto Stay Porefect, etichette, ricerca+titoli EN, sedi lab, ecc.).
- [ ] **i18n prodotti**: tradurre i **116 `name_en` + `subtitle_en`** in `assets/data.json` + `assets/data-inline.js` (solo 24 hanno `name_en`, 0 hanno `subtitle_en`). Sblocca: ricerca prodotti in EN + titoli dinamici scheda/linea in EN.
- [ ] **Verificare Kaley/Sphea**: i path `images.*` in `data.json` puntano a file inesistenti (ma pagine custom) → confermare che non si aprano mai via `prodotto.html` (mostrerebbe il mock).
- [ ] 1 nota hardcoded in `linee/prodotto-kaley.html` (redirect, minore).
- [ ] Still-life `det-02` mancanti (92) — generare o lasciare placeholder.
- [ ] Inserire foto/video reali rimanenti (placeholder `<!-- SOSTITUIRE -->`)
- [ ] Form contatti: endpoint Brevo reale (vedi action items)
- [ ] Redirect 301 dai vecchi URL WordPress · Foto Open Graph (`immagini/og/`)

### Fatto in sessione 31 mag (sintesi; dettaglio in PROGRESS round 1-4)
- [x] Sphea: hero **video** + poster = primo frame (niente flash foto vecchia)
- [x] Sostenibilità: **6 loghi certificazioni** (5 mask oro: Plant Based/Vegan/Dermatologico/Nichel/OPIMM + Made in Italy **img tricolore** generata su Higgsfield, sfondo trasparente). Griglia 3-col uniforme. Fix bug logo "quadrato" al click (rimosso tilt 3D che rompeva il CSS-mask).
- [x] Footer "Catalogo prodotti" → `linee.html`; `catalogo.html` eliminata.
- [x] Foto scheda **Stay Porefect** (fix path `stay-porefect`→`stay-po`).
- [x] **Fix URL puliti Netlify** (tasto Indietro, cookie, GA) — vedi caveat sopra.
- [x] Rimosse etichette "Foto · …" sovrapposte alle foto reali (home).
- [x] **i18n**: bande home Territorio/Dentro tradotte; **ricerca bilingue**; **titoli `<title>` bilingui** (7 pagine statiche); `presentazione.html` eliminata.
- [x] Laboratorio: sedi card partner (Ferrara · **Complife Milano** · **Gelt Bologna**), bilingui.

---

## STRUTTURA SITO (post-cleanup maggio 2026)

### Pagine top-level
- `index.html` — HOME (era `azienda.html`, rinominata). Contiene storia + timeline + brand showcase + quote + banner conto terzi.
- `linee.html` — Editorial Presence dei 4 brand (sostituisce vecchia `brand.html`). Nel footer il link "Catalogo prodotti" punta QUI (in futuro "Linee" verrà rinominata "Catalogo").
- `laboratorio.html` — R&S, attivi, tecnologie
- `sostenibilita.html` — Pilastri eco + certificazioni (griglia 6 card 3-col; loghi: 5 mask oro + Made in Italy img tricolore)
- `terzisti.html` — Conto terzi B2B
- `contatti.html` — Sede + form
- `privacy.html` — Privacy policy
- `cookie-policy.html` — Cookie policy
- `404.html` — Errore branded

### Pagine linee/*
- `erboristica.html`, `everby.html`, `kaley.html`, `sphea.html` — hub brand
- `linea.html` — pagina dinamica linea singola (carica da `?id=`)
- `prodotto-sphea.html` — scheda prodotto Sphea
- `prodotto-everby.html`, `prodotto-kaley.html` — redirect a erboristica.com

### File eliminati
- ❌ `brand.html` (sostituita da `linee.html`)
- ❌ `home.html` (obsoleta)
- ❌ vecchio `index.html` (era indice dev)
- ❌ `catalogo.html` (31 mag — funzione assorbita da `linee.html`; footer ripuntato, tolta da sitemap/search)
- ❌ `presentazione.html` (31 mag — pagina interna, eliminata su richiesta; tolta da robots)

---

## INFRASTRUTTURA & SEO (maggio 2026)

### File di configurazione root
- `sitemap.xml` — 12 URL pubblici con priorità
- `robots.txt` — Allow / + Sitemap + Disallow private (data.json, uploads/, _dev/)
- `.htaccess` — Apache config (DirectoryIndex, force HTTPS, security headers HSTS+X-Frame+CSP, Gzip, Cache, block file sensibili)

### Meta tags
- Su tutte le 15 pagine reali: `<meta name="description">`, Open Graph completo (og:type, og:url, og:title, og:description, og:image, og:locale, og:site_name), Twitter Cards, `<link rel="canonical">`
- Foto OG path predisposti: `immagini/og/<pagina>.jpg` (1200x630px da caricare)

### Schema.org JSON-LD
Sulla home `index.html` c'è `@graph` con 3 nodi:
- Organization + LocalBusiness + Manufacturer (con vatID, geo, brand, contactPoint, sameAs placeholder per social)
- WebSite (publisher → Organization)
- WebPage

### Cookie consent
File: `assets/app.js` — banner self-hosted GDPR-compliant (gratuito, no dipendenze esterne). API esposta: `window.CookieConsent.{show, hide, get, accepted}`. Salva preferenze in `localStorage` chiave `athenas.cookie-consent` con scadenza 12 mesi. Evento `cookie-consent-change` per attivare GA quando arriva.

**Iubenda**: l'azienda ha account Iubenda. Quando arrivano le credenziali, il banner attuale va sostituito (basta rimuovere il blocco `COOKIE_STYLES` + `setupCookieConsent` da app.js e includere lo script Iubenda).

### Encoding fix
Diversi file avevano caratteri rotti (`â€"`, `Ã `, ecc.) da decodifica errata UTF-8. Fixati in batch su tutti gli HTML reali + `app.js`. Se vedi questi pattern in nuove modifiche, applica encoding UTF-8 senza BOM.

---

## DATI AZIENDA CONFERMATI (maggio 2026)

- Capitale sociale: **€ 52.000 i.v.**
- P.IVA: **02002061204** (agg. giu 2026) · Cod. Fiscale: **01457020392**
- R.E.A.: BO 404236
- Tel: +39 051 0925111
- Email: info@athenas.it
- Instagram: https://www.instagram.com/athenasitaly/
- Facebook: https://www.facebook.com/athenasofficial/
- LinkedIn: https://www.linkedin.com/company/athena's-srl/
- Privacy policy pubblica originale: https://www.athenas.it/privacy-policy/
- Tracker dichiarati (ufficiale): Google Analytics + Facebook Pixel + Google Tag Manager
- Acqua di Parma / La Perla: possono essere menzionati come clienti private label (no sezione dedicata per ora)

---

## BREADCRUMB SCHEMA (maggio 2026)
Aggiunto su 13 pagine interne: linee, catalogo, laboratorio, sostenibilita, terzisti, contatti, privacy, cookie-policy, linee/* (5 brand hub + prodotto-sphea).

---

## FORM CONTATTI (contatti.html)
- Honeypot anti-spam (campo `name="website"` nascosto)
- Checkbox GDPR obbligatoria con link a privacy.html
- Submit fa POST JSON a `BREVO_ENDPOINT` (oggi `/api/contact` placeholder — **da configurare quando arriva API key**)
- Fallback automatico a `mailto:info@athenas.it` se l'endpoint non risponde
- Stato success/error inline visibile

---

## ACTION ITEMS IN ATTESA DI DATI ESTERNI

| Task | Cosa serve |
|------|-----------|
| Form contatti via Brevo | API key + endpoint server side (sostituire `BREVO_ENDPOINT` in contatti.html) |
| Google Analytics install | Tracking ID GA4 (account esiste). Va inserito **dopo** consenso cookie tramite listener `cookie-consent-change` |
| Facebook Pixel install | Pixel ID + listener consenso marketing |
| Redirect 301 vecchi URL | Export URL da Search Console (papà ha accesso) |
| Iubenda cookie banner | Credenziali Iubenda (sostituisce banner self-hosted; struttura 3 categorie già allineata) |
| Foto OG | 11 file 1200x630 in `immagini/og/` (vedi `immagini/og/README.md`) |
| Foto reali contenuto pagine | 77 placeholder con `<!-- SOSTITUIRE -->` distribuiti su 16 pagine |

---

## DESIGN TOKEN PRINCIPALI
```css
--cream: #f3eee4
--cream-2: #ede6d7
--ink: #1a1a1a
--forest: #2d3a2e
--gold: #c9a96e
--gold-deep: #9a7f4a
--sage-deep: #5a6b4e
--sage: #8a9a7b
--display: 'Fraunces'
--serif: 'Cormorant Garamond'
--sans: 'Inter'
--ease: cubic-bezier(.22,.61,.36,1)
```
