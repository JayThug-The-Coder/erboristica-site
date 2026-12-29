# Athena's — Erboristica Site · Progress

> Questo file traccia tutto quello che è stato fatto sul sito e contiene la mappa **"Se voglio cambiare X, devo modificare Y"** — utile per modifiche future.

> ✅ **4 giu — TUTTO ONLINE** (commit `7bcc940`, push su `origin/main`): parti 2ª-4ª (corsivo schede Sphea, testo blu peso 500, scroll trackpad, overlay ricerca per-pagina, font-display swap, ingrandimenti testi, ricerca sieri) + eyebrow hero rimossi (linee/sostenibilità/terzisti/contatti) + attivi brevettati in blu. `app.js` a **v=14**. Le note "NON pushato" / "PRE-PUSH" più sotto sono **superate**.

---

# Sessione 29 Dicembre 2026 — Hero L'Erboristica dallo shop, allineamento Everby

**Stato: SOLO LOCALE, nessun commit/push. Verificato in preview :8088 (desktop, IT+EN).**

- [x] **59 `hero.webp` L'Erboristica** sostituite con quelle di `Desktop/erboristica-shop/foto-prodotti/` (le altre 11 erano già identiche). Kaley, Sphea ed Everby non toccati. I 7 Antietà nello shop esistono solo a 900x1200.
- [x] **Everby**: i singoli di everby.it sono 11 e nel repo ci sono tutti. Don't Call Me Panda 15 -> **12 ml** (come confezione ed everby.it); CityProof 365 aggiunto a `EVERBY_COPY` (card correlati) e scheda attivo **Ectoina** IT+EN in `prodotto.html`; routine: ordine Feel Butter · Cica Cloud.
- [x] Versioni: `app.js?v=17`, `data.js?v=9`, `data-inline.js?v=10`, `datastore.js?v=12`, `search-data.js?v=4`, `tokens.css?v=3`, `data.json?v=10`; foto hero `?v=4` in `prodotto.html`, `?v=7` in `linee/linea.html`.

- [x] **CityProof 365, nuova hero** (Higgsfield `gpt_image_2_5`, high, 2k, reference: vecchia hero + hero Panda): packaging acqua più tenue, come Don't Call Me Panda.
- [x] **Link "Acquista su everby.it"** (`.pd-hero__cta` in `prodotto.html`): da Inter a Cormorant corsivo, come il sottotitolo.

**Decisione utente:** i 6 kit/pack combo di everby.it (Water Gang, Clean Start, Daily Three, Pore Patrol, Eye Team, Glow Squad) **NON vanno su athenas.it**, solo prodotti singoli.

**Scoperta:** athenas.it (nginx) serve file del **31 luglio 2026**: 10 Everby, senza CityProof. Il push aggiorna solo Netlify; per athenas.it serve il caricamento sull'hosting.

**Se voglio cambiare X -> Y:** foto hero -> `immagini/<linea>/<prodotto>/hero.webp` + bump `?v=` nei due file sopra; testo card correlati Everby -> `EVERBY_COPY` in `prodotto.html`; scheda di un attivo -> dizionari IT ed EN + `ING_KEY_MAP` in `prodotto.html`.

---

## Seconda parte (29 dic): foto di linea, Estratti avorio, card con texture

- [x] **Illumià**: `det-01-en.webp` (BEFORE/AFTER) accanto a `det-01.webp`; campo `images.detail_1_en` in `data.json`, la foto cambia con la lingua.
- [x] **Everby**: foto della borsa a righe dello shop in `linee.html` (`cover-generale.jpg`) e in `linee/everby.html` (`hero-borsa.jpg`, stesso scatto con il fondo prolungato a sinistra perché logo e testi restino leggibili).
- [x] **Mineral Infusions**: foto lilla/turchese dello shop in card e testata della linea Skincare Innovation (`immagini/mineral-infusions/card.jpg`, `hero.jpg`; prima si usavano file in `pearls/`).
- [x] **Estratti Botanici**: foto avorio dello shop; palette da verde a bianco sporco (tint `#f3eee4`, accento `#6f6656`) in `app.js`, `linea.html`, `erboristica.html`, `prodotto.html`; tolte le tinte per singolo prodotto (`productTints`).
- [x] **Rosa Essenziale eliminata** (crema e olio corpo): dati, testi, ricerca, sitemap; i vecchi URL `/product/...` puntano alla linea Estratti. Estratti ora ha 14 prodotti.
- [x] **Card di linea** (tutte le linee L'Erboristica): `images.card`, prodotti alla stessa scala e sulla stessa base; 4 per fila, card più basse, entrano in una schermata da 680 px.
- [x] **Foto texture** (`images.texture`, 68 prodotti, dallo shop): nella card al passaggio del cursore o con lo scorrimento del dito; in `prodotto.html` con le freccine.
- [x] **Purysens**: foto di linea dello shop (azzurro più grigio) in `immagini/purysens/{card,cover,hero}.jpg` (`?v=2`); titolo chiaro su desktop in `linea.html`. Le foto dei singoli prodotti erano già quelle dello shop.
- [x] Tolto "Miele e Camomilla" / "Honey and Chamomile" dal testo della linea Estratti (`data.js`).
- [x] **Bug card**: dopo il passaggio del cursore restava la texture. Causa: `[data-reveal].is-visible img { opacity: 1 }` in `tokens.css` vince sui selettori a una o due classi; le foto sovrapposte dentro un `data-reveal` vanno nascoste con un selettore più specifico.
- [x] **Illumià**: foto di linea dello shop (sfondo crema chiaro) in `immagini/illumia/{card,hero}.jpg`, `?v=2`; su desktop velo caldo più deciso e titolo chiaro.
- [x] **Uomo**: foto di linea dello shop (sfondo blu invece che verde petrolio); titolo chiaro su desktop. Per Uomo e Purysens `hero.jpg` è la `hero-wide.jpg` dello shop (`?v=3`): su desktop l'altezza della testata segue la larghezza, così il testo non tocca i flaconi.
- [x] **Testata di linea su telefono/tablet** (`linee/linea.html`, sotto 1280 px, tutte le linee L'Erboristica): come sullo shop, foto intera sopra senza velo e testo scuro sotto; barra in alto color linea. Desktop invariato.
- [x] **Azienda, foto del tubo in linea** (`immagini/azienda/natura-cosmetica.webp`): base della macchina ripulita, dischi bianchi e piatto in acciaio. Il `.jpg` omonimo, non usato, è ancora la foto originale.
- [x] Conteggio prodotti in `linee/erboristica.html` letto da `data-inline.js` (prima dai dati vecchi di `data.js`: Estratti risultava 5).

**Decisione:** le card usano un file a parte (`card.webp`) e non `hero.webp`. Perché: le hero hanno scale e orizzonti diversi e con il solo CSS non si allineano. Le card vengono da `erboristica-shop/tools/build_cards.py`; quelle Antietà sono ritagli della hero.

**Se voglio cambiare X -> Y:** foto della card -> `card.webp` del prodotto + `?v=7` in `linee/linea.html`; foto texture -> `texture.webp` + `?v=1` in `linee/linea.html` e `prodotto.html`; colore Estratti -> i quattro file sopra.

---

# Sessione 8 Ottobre 2026 — Audit completo del sito live + fix SEO schede, CityProof 365, versioning asset

**Stato: tutto SOLO LOCALE, nessun commit/push. Verificato in preview :8088 (110 URL `?id=` testati via iframe: title, description, canonical, schema, nessun noindex errato). Il confronto file-per-file con www.athenas.it del 8 ott mostrava il repo identico al live (tranne `contatti.html`), quindi la nota "15 lug NON ancora pushato" qui sotto è superata.**

**Bug/lacune trovati nell'audit e risolti:**
- **Schede prodotto invisibili ai motori**: tutte le pagine `prodotto*.html?id=` / `linea.html?id=` avevano title generico, nessuna description/canonical (Kaley/Erboristica) o canonical fisso SENZA `?id=` (Sphea, Saponi, linea: tutte le schede si dichiaravano duplicato dello stesso URL). Fix: nuova funzione condivisa **`ATH.setSeo()`** in `assets/app.js` (title, description <=160, canonical con id, og/twitter, schema `Product` senza prezzo, `noindex` per id inesistenti). Chiamata da `prodotto.html`, `linee/prodotto-sphea.html`, `linee/prodotto-kaley.html`, `linee/prodotto-saponi.html`, `linee/linea.html`. Sempre in italiano (lingua dei crawler); in EN cambia solo il title.
- **Sitemap**: aggiunte 110 URL (70 schede Erboristica + 11 Everby con CityProof + 5 Sphea + 7 Kaley + 7 Saponi + 10 linee; totale sitemap 122). `puro.html` NON aggiunta (contenuto non finale).
- **CityProof 365 mancava** dal dataset (la routine Everby la nominava senza scheda). Aggiunta in `assets/data.json` + `assets/data-inline.js` (sku 7746, 40 ml, INCI da everby.it, testi dal brochure `_docs/everby_text.txt`, **nessun claim quantitativo nuovo**, `natural_pct` 93 non mostrato a schermo), foto in `immagini/everby/cityproof-365-crema-viso-idratante-anti-inquinamento/` (**generate su Higgsfield l'8 ott via CLI (`higgsfield generate create gpt_image_2_5 ... --quality high --resolution 2k`, account jagi@blue-ocean-robotics.com)**: `hero.webp` 1360x2048 = 2:3 come le altre hero Everby, prodotto dalla foto `Desktop/TuboeconfezioneCityProof365.webp` con scena/luce/sfondo/orizzonte presi dalla hero Yes I Glow come reference (scelta la 2a di 3 varianti: testi del packaging corretti; la 1a generazione aveva "DAACE CREAM" sul tubo, **controllare sempre i testi stampati sul pack zoomando**); `det-01.webp` 2048x1360 = 3:2 come i det-01 Everby, still-life di Ectoina + Niacinamide + aloe in stile Pump & Plump), testi `subtitle`/`description` ridotti a ~165 caratteri (prima 355, le altre Everby 176-245), card in `linee/everby.html` (sub accorciato), contatore Everby 10->11 in `linee.html`. **Senza campo `url`: il bottone "Acquista" non compare** (gli altri Everby puntano a erboristica.com; decidere se mettere everby.it/products/cityproof-365).
- **Cache 1 anno su JS/CSS/data.json** (l'host ignora l'Expires di .htaccess): senza `?v=` i visitatori ricorrenti non vedevano gli aggiornamenti. Ora: `app.js?v=15`, `data.js?v=8`, `data-inline.js?v=8`, `datastore.js?v=10`, `search-data.js?v=2`, `tokens.css?v=2`, e `data.json?v=8` nei due fetch (`datastore.js`, `search-data.js`). **Regola: quando cambi uno di questi file, bump del suo numero in TUTTE le pagine** (script Python con regex `src="(../)?assets/NOME.js(?v=N)?"`; `data.json` va bumpato anche dentro `datastore.js` e `search-data.js`).
- **Testi**: `terzisti.html` risposta "24 ore"->"48 ore lavorative" (IT+EN, allineato a contatti); `sostenibilita.html` "Da 55 anni"->"Da oltre cinquantacinque anni" (IT+EN); `index.html` refuso "delokalizziamo"->"delocalizziamo".
- **Accessibilità**: contrasto link "Indietro" (opacity .55->.72) e pulsante lingua inattivo (.5->.68) in `tokens.css`; menu mobile con `aria-hidden` ma elementi focalizzabili -> aggiunto `inert` (open/close) in `app.js`.
- **Peso home**: 6 JPG `immagini/azienda/` convertiti in WebP (-520 KB); i JPG restano su disco ma non sono più referenziati.
- **Altro**: `robots.txt` tolto `Disallow: /assets/data.json` (inutile e rischioso per il rendering); `.htaccess` redirect 301 `www.athenas.it` -> `athenas.it` (canonical e sitemap puntano all'apex); aggiunto `favicon.ico` (il browser lo richiedeva e dava 404).

**Bottone "Acquista" Everby (8 ott, dopo il push `9f3f447`, ancora non committato):** tutte e 11 le schede Everby (CityProof inclusa) puntano ora a `https://everby.it/products/<handle>` (campo `url` in `data.json` + `data-inline.js`); l'etichetta in `prodotto.html` diventa "Acquista su everby.it" / "Buy on everby.it" in base al dominio; il tracking GA `click_acquista` in `app.js` riconosce anche `everby.it`. **Bug preesistente risolto**: `adaptJsonProduct()` in `prodotto.html` non copiava `url`, quindi il bottone era nascosto per tutti i prodotti da `data.json`; ora lo copia SOLO per `brand === 'everby'` (le schede Erboristica restano senza bottone: hanno url erboristica.com nei dati ma non vanno mostrati senza una decisione). Versioni: `app.js?v=16`, `data-inline.js?v=9`, `datastore.js?v=11`, `search-data.js?v=3`, `data.json?v=9`.

**Decisioni prese dall'utente (8 ott):** fix SEO "leggero via JS" (non pagine statiche generate; da rivalutare solo se si vuole visibilità sui crawler AI che non eseguono JS); **naturalità resta "95%+"** su athenas.it (everby.it dice minimo 93%: da allineare quando l'azienda conferma); **claim sugli attivi invariati** (+33% fermezza, +87% crescita capello, +100% labbra: dati del fornitore dell'ingrediente, rischio regolatorio accettato); foto team in home: l'utente ha risolto, il segnaposto non si vede.

**Ancora aperto (non toccato di proposito):** form contatti (`BREVO_ENDPOINT='/api/contact'` risponde 404, oggi cade nel fallback `mailto:`) e `contatti.html` ha una modifica non committata (etichette campi extra) -> da chiudere insieme nel push finale; `puro.html` non in sitemap/ricerca; 404 `det-02.webp` noti (fallback gestito); apex `athenas.it` aveva risposto 304 vuoto in audit (intermittente, ora 200: se si ripresenta, svuotare la cache dell'hosting).

**Se voglio cambiare X -> Y:**
- SEO di una pagina dinamica (title/description/canonical/schema) -> `ATH.setSeo()` in `assets/app.js` + la chiamata nel template (`seoMeta()` in `prodotto.html`; blocco `ATH.setSeo` in fondo/ramo "else" degli altri 4).
- Aggiungere una scheda Everby/Erboristica -> record in `assets/data.json` **e** `assets/data-inline.js` (stesso JSON, `window.ATH_DATA_JSON = ...;`), poi URL in `sitemap.xml`, bump `data-inline.js`/`data.json`.

---

# 🛠️ Sessione 15 Luglio 2026 — Fix bug encoding Netlify + round correzioni cliente

**Verificato in preview locale :8088, 0 errori console. NON ancora pushato (in attesa di conferma). Vedi `HANDOFF.md` (blocco "SESSIONE 15 lug 2026") per il dettaglio completo.**

Sintesi: `netlify.toml` (disattivato post-processing/asset optimization, probabile causa del mojibake+foto rotte visti solo su Netlify, mai su athenas.it/Apache — da riconfermare dopo deploy); 4 prodotti "doccia" rinominati in "Bagno Doccia X" dopo verifica etichetta reale su foto (Camelia Japonica, Patchouli e Neroli, Mandorle Dolci, Bergamotto & Abete Bianco); rimosso "Olio Essenziale di Neroli" (ghost ingredient) da Bagno Doccia Patchouli; "Acido Poliglutammico"→"Collagene vegetale: Natto Gum" in 3 prodotti Antietà dove l'INCI lo conferma (Crema Viso Giorno lasciata invariata, INCI senza Natto gum); tolto "100% naturale" da Olio Mandorle Dolci e Olio da Barba Uomo; Sphea Nocturshape "fermezza"→"tono e compattezza"; Everby Feel Butter attivo esteso; Kaley: rimosso claim/bollino Vegan da tutte le fragranze (template unico), aggiunta foto mancante Spring Symphony (`ambient-2.webp`).

**Rimandato su richiesta cliente**: fix filtro Capelli/Viso/Corpo nel menu Linee (bug strutturale, serve categoria prodotto in data.json, non esiste ancora).

**Se voglio cambiare X → Y**: vedi `HANDOFF.md` blocco dedicato.

---

# 🛠️ Sessione 9 Luglio 2026 — Saponi Artistici: foto opere d'arte reali, sezioni "L'opera d'arte"/"Lo Stampo", audit SEO+ricerca

**Vedi `HANDOFF.md` (blocco "SESSIONE 09 lug 2026") per il dettaglio completo. Verificato in preview :8088, 0 errori console.**

- **Foto**: nuova foto hero+card collezione (`immagini/saponi/hero.webp`, `linea.webp`); confezione di 5 prodotti ricollegata all'opera pittorica reale d'ispirazione (Cupido→Trionfo di Galatea, Amorini→Madonna Sistina, Il Sogno→Diana ed Endimione di Carracci, Cameo→Primula/Cowslip di Mucha, Primo Bacio→Bouguereau); macro "Lo Stampo" mancante generata per Cupido (GPT Image 2); fix rapporto 3:2 su Serenata/Botticelli. **Rifiutata la generazione AI del dipinto originale di Bouguereau** (nudità infantile esplicita) — usato solo un ritaglio fornito dall'utente senza area genitale visibile.
- **Rinominato** "I Sogni" → "Il Sogno" ovunque (card, scheda, ricerca).
- **Ristrutturata `linee/prodotto-saponi.html`**: sezione "L'ispirazione"→**"L'opera d'arte"** (racconto lungo e accurato del dipinto reale, spostata subito dopo l'hero) + nuova sezione **"Lo Stampo"** (era "L'arte della confezione") che corregge il claim di produzione: non più "sapone fatto/scolpito a mano" ma **"lo stampo è scolpito a mano da uno scultore"** (stessa correzione su `linee/saponi.html` e `linee.html`).
- **Fix**: header topbar chiaro su `linee/saponi.html` (mancava `{light:true}`, testo nero invisibile su hero scura); numerazione card collezione uniformata "0X / 07".
- **SEO** (mancava del tutto su queste 2 pagine): aggiunti canonical/robots/Open Graph/Twitter Card/BreadcrumbList JSON-LD; `sitemap.xml` aggiornata con `linee/saponi.html`.
- **Ricerca interna**: aggiunto brand "Saponi Artistici" + i 7 prodotti singoli in `assets/search-data.js` (prima non erano cercabili).

**Se voglio cambiare X → Y:** vedi blocco dedicato in `HANDOFF.md` (oggetto `S` in `prodotto-saponi.html`, mappe `BOX`/`INTAGLIO`, `SAPONI_PRODUCTS` in `search-data.js`).

**Aperto:** Cameo/Serenata/Primo-Bacio senza foto "Lo Stampo" dedicata (riusano macro esistenti); profili olfattivi/INCI/prezzi Saponi Artistici ancora da fare.

**Agg. stessa sessione (2ª tranche) — round di copy Saponi Artistici + Terzisti:** vedi `HANDOFF.md` per il dettaglio completo. Sintesi: `linee.html` (tag "100% Made in Italy" spostato sotto il titolo, testo card riscritto con "sapone in pasta"); `linee/saponi.html` (hero "Il Profumo e l'Arte.", manifesto arricchito, rimossa sezione "Il saper fare", nuovo invito finale in CTA con `mailto:info@athenas.it`); quantità corrette **Amorini 3×100g** (racconto opera d'arte resta sui "due angeli" per scelta cliente), **Serenata sapone unico 100g**, **Cupido 3×30g**; Primo Bacio "perfetto come primo regalo importante"; Botticelli "racchiusa in"; "sulla biancheria"→"nella biancheria" (sezione Il profumo). `terzisti.html`: card R&S include "saponi solidi e saponi artistici"; nuovo paragrafo claim medico-scientifico sotto l'H2 "Tutto quello che serve...", **stile pull-quote** (testo grande corsivo, bordo oro, `<em>` oro su "alta valenza medico-scientifica") su richiesta esplicita di maggior rilevanza visiva.

**Agg. (3ª tranche):** pull-quote R&S (`terzisti.html` `.tz-cap__intro`) andava su 4 righe → richiesto 2 righe. Fix: `max-width` 42ch→74ch + font-size ridotto (clamp 19-25px). Verificato 2 righe esatte IT+EN.

---

# 🛠️ Sessione 4 Giugno 2026 (4ª parte) — Ricerca "siero" incompleta/incoerente — FIX recall + rumore

**Verificato in preview :8088 via DOM. NON pushato.** L'utente: cercando "siero" comparivano solo 2 dei 5 sieri Sphea, più risultati incoerenti (Kaley, Olio Corpo).

**Cause (3):**
1. **La descrizione prodotto NON era indicizzata** (`search-data.js` `getIndex`): l'haystack usava nome + sottotitolo + tag + attivi, ma NON `description_*`. Tutti e 5 i sieri Sphea hanno "Siero…" come prima parola della descrizione → non venivano trovati da "siero" (Radiant Up-Lift / Eyelift non hanno "serum" nel nome né "siero" nel sottotitolo).
2. **Sinonimi troppo larghi**: `'siero': [...,'concentrato','booster']` → "concentrato" pescava Kaley ("olio concentrato") e gli oli corpo; "booster" pescava la "Crema Viso Uomo Active" ("un booster di vitalità"). Rumore non-siero.
3. **Tetto risultati a 8** (`app.js`) + ordine alfabetico → con molti sieri reali, i Sphea in fondo all'alfabeto (Radiant/Sculpt/Slim) venivano tagliati.

**Fix:**
- `search-data.js`: aggiunti `description_it`/`description_en` al campo `alt` del documento prodotto (campo solo-match, non mostrato) → la descrizione è ora cercabile. Sinonimo `'siero'` ridotto a `['siero','serum','fiale']` (tolti `concentrato` e `booster`).
- `app.js`: tetto risultati overlay `search(q, 8)` → **`search(q, 20)`** (la lista scrolla; serve per query ampie come "siero" che matchano molti prodotti reali).

**Risultato verificato (IT):** "siero" → **16 risultati, tutti sieri veri**, con **tutti e 5 i Sphea** (Anti Pollution, Eyelift, Radiant, Sculpt & Firm, Slim) + Antietà (Fiale + Acido Ialuronico + Collagene), Pearls (3), Mineral (2 corpo), Everby (Lash Me + Pump&Plump), Uomo (Siero Viso). Zero rumore (niente Kaley/olio/crema). 0 errori console.

**Se voglio cambiare X → Y (ricerca):**
- Campi indicizzati per i prodotti → `getIndex()` in `search-data.js` (doc: title/desc=sottotitolo, name, sub, **alt**=name+subtitle+**description** IT/EN, actives, tags=brand+line+actives).
- Sinonimi/espansione query → oggetto `SYNONYMS` in `search-data.js` (attenzione a termini generici tipo "concentrato"/"booster" che pescano non-target).
- Numero massimo risultati overlay → `search(q, 20)` in `app.js` (`render()` della ricerca).
- Ordinamento risultati → alfabetico per titolo in `search()` (`search-data.js`).

**⚠️ PRE-PUSH:** `search-data.js` e `app.js` non hanno `?v=` su tutte le pagine come app.js… in realtà `app.js` SÌ (`?v=13`): ricordare il bump `app.js?v=13 → v=14` (16 pagine) già segnato nelle parti 2-3. `search-data.js` è senza versione (must-revalidate).

---

# 🛠️ Sessione 4 Giugno 2026 (3ª parte) — FIX font globale (font-display swap) + ingrandimenti testi

**Verificato in preview :8088 via DOM. NON pushato.**

**⚠️ REGRESSIONE "font diverso su tutto il sito" — RISOLTA.** L'utente segnalava font cambiato su TUTTE le pagine (footer/linee/prodotto compresi). **Causa**: `assets/fonts.css` aveva `font-display: optional` su tutti i @font-face → se il font non arriva entro ~100ms il browser usa il fallback di sistema e **non lo sostituisce più** per quella sessione. L'**hard-reload** (suggerito a fine 2ª parte) ha svuotato la cache font → intero sito sul fallback (Inter→Arial, Cormorant→Times, Fraunces→Georgia). **NON era una modifica CSS/JS mia** (verificato: token `--serif/--display/--sans` intatti; mie modifiche limitate a `.search-overlay`/`.sp-*`). **Fix**: `font-display: optional → swap` (36 occorrenze in `fonts.css`) → il font del brand viene sempre mostrato appena caricato. Verificato: font caricati/resi su prodotto, prodotto-sphea, linee (H1 Fraunces 200 reso). Trade-off: `swap` può dare un breve FOUT al primo load freddo (vs `optional` che evitava il flash ma rischiava il fallback permanente); per un sito brand è preferibile mostrare sempre il font giusto. Reversibile a `optional`/`fallback`.

**Ingrandimenti testi (richiesta utente):**
- **Schede prodotto** (`prodotto.html`, vale erboristica + everby): `.pd-hero__sub` + `.pd-hero__desc` da `clamp(17,1.4vw,19)` → **`clamp(18,1.7vw,21)`** (+2px desktop). Es. "A hydrating plant cleanser…", "3-in-1 cleansing balm-gel…".
- **Sphea intro** (`prodotto-sphea.html` `.sp-hero__intro`): `clamp(16,1.25vw,18)` → **`clamp(17,1.45vw,20)`** (+2.5px). Es. "Ectoin is an extremophile molecule…". Parole blu (`.sp-prod__hl`) ereditano la dimensione → uguale al testo (verificato 18.56=18.56, peso 500).

**Se voglio cambiare X → Y:**
- Strategia caricamento font (flash vs fallback) → `font-display` in `assets/fonts.css` (ora `swap`).
- Dimensione sottotitolo/descrizione schede prodotto → `.pd-hero__sub` / `.pd-hero__desc` in `prodotto.html`.
- Dimensione intro Sphea → `.sp-hero__intro` in `prodotto-sphea.html`.

**⚠️ PRE-PUSH:** (1) `app.js?v=13 → v=14` su 16 pagine (app.js modificato in 2ª parte). (2) `fonts.css` cambiato ma senza `?v=`: online i visitatori di ritorno potrebbero avere la vecchia in cache → valutare cache-bust del link o affidarsi alla rivalidazione Netlify. In locale basta un reload (hard-reload una volta se resta la vecchia; con `swap` il font si vede comunque).

---

# 🛠️ Sessione 4 Giugno 2026 (2ª parte) — Schede Sphea: font corsivo, testo blu, scroll trackpad, overlay ricerca per-pagina

**Verificato in preview :8088 via DOM (screenshot va in timeout per Lenis). NON pushato.** 5 richieste utente:

1. **Font "cambiato" schede Sphea** — NON era un bug di caricamento (Cormorant upright E italic sono entrambi caricati, `document.fonts.status: loaded`). Su `sphea.html` i testi corpo sono **Cormorant corsivo**, su `prodotto-sphea.html` erano **dritti** → sembrava un altro font. Fix CSS: `.sp-hero__claim` + `.sp-hero__intro` → `font-style: italic` (vale per tutti e 5 i sieri, è un unico template). Le sezioni funzionali/cliniche (modale attivi, efficacia, B2B, INCI) restano dritte (testo tecnico, più leggibile; nessun equivalente su sphea.html).
2. **Testo evidenziato blu "più grosso"** — misurato: stessa dimensione del corpo (era solo `font-weight:600` = faux-bold su Cormorant corsivo). Portato a **peso 500** (enfasi leggera, scelta utente), resta blu. Su **entrambe** le pagine: `linee/sphea.html` (`.sp-prod__hl` ×2: regola base + `.sp-pearl p`) + `linee/prodotto-sphea.html` (`.sp-hero__intro .sp-prod__hl`).
3. **Scroll trackpad bloccato** (overlay ricerca + modale attivi Sphea) — era **Lenis** che dirottava il wheel. ⚠️ Il vecchio fix `lenis.stop()` in `openSearch` (round 8) NON basta: Lenis fa comunque `preventDefault` quando è stopped → niente scroll col pad. Soluzione corretta: **`data-lenis-prevent`** sull'elemento scrollabile (Lenis esce prima del preventDefault → scroll nativo). Aggiunto a `.search-overlay__results` (`app.js`) e `.sp-modal__panel` (`prodotto-sphea.html`, prima non fermava Lenis affatto).
4. **Overlay ricerca per-pagina** — era palette fissa cream/oro su ogni pagina. Ora sfondo box/risultati = colore del `body` della pagina corrente + accenti (etichetta tipo, nome linea, hover) = `--footer-accent` della pagina (Sphea: #eef1f7 + #7da0d4). `tokens.css` usa `var(--so-bg, var(--cream))` / `var(--so-accent, var(--gold-deep))`; `app.js` (`openSearch`) valorizza i due var leggendo `body`. **Guard luminanza**: su pagine SCURE (es. `prodotto-kaley`, body #2c1311) NON adotta il colore (testo overlay è scuro) → resta cream/oro leggibile. I font dell'overlay erano già quelli della pagina (Fraunces/Cormorant/Inter), nessuna modifica tipografica.
5. **Copy** — claim EN Eyelift "...Eyes 20 years younger." → **"Reduces expression lines, lifts drooping eyelids and erases bags. Eyes that look 20 again."** (allineato a `sphea.html`). IT già ok; gli altri 4 claim Sphea già nello stile corretto.

**Se voglio cambiare X → Y:**
- Stile testi corpo schede Sphea (corsivo/dritto) → `.sp-hero__claim` / `.sp-hero__intro` in `prodotto-sphea.html`.
- Enfasi testo blu evidenziato → `.sp-prod__hl` (`sphea.html` + `prodotto-sphea.html`).
- Scroll dentro overlay/modali con Lenis attivo → **`data-lenis-prevent`** sull'elemento scrollabile (NON `lenis.stop()`).
- Palette overlay ricerca → var `--so-bg`/`--so-accent` (default in `tokens.css`, valorizzati in `openSearch` di `app.js` dal `body`/`--footer-accent`; guard luminanza per pagine scure).

**⚠️ PRIMA DEL PUSH:** `app.js` modificato → bump `app.js?v=13 → v=14` su tutte le 16 pagine (altrimenti Netlify serve la versione vecchia in cache). `tokens.css` non ha `?v=` (must-revalidate, si aggiorna da sé).

---

# 🛠️ Sessione 4 Giugno 2026 — LinkedIn footer, autoplay video Sphea, sezione "Ingredienti attivi" (dedup + fantasmi), legenda INCI

**Vedi `HANDOFF.md` (blocco "SESSIONE 4 giugno") per il dettaglio.** Sintesi (verificato in preview :8088, NON pushato):
- **LinkedIn footer** (`assets/app.js`): apostrofo grezzo nell'URL → `%27`; ora apre la pagina ufficiale.
- **Video hero Sphea mobile** (`linee/sphea.html`): autoplay forzato via JS (`muted` proprietà + `play()` con retry su gesti/visibilità) → niente più tasto play su mobile.
- **Ingredienti attivi**: (a) **duplicati** risolti via codice in `renderActives()` (dedup per chiave, tetto 6); (b) **fantasmi** (dichiarati ma non in INCI) rimossi/corretti nei dati dopo verifica voce-per-voce contro l'INCI + revisione utente (HA = Tremella, ecc.); aggiunta libreria **Natto Gum** + mapping `tremella`→HA; nomi brevettati (®/™) mostrati verbatim.
- **Legenda INCI** (`prodotto.html`): "(\*) da Agricoltura Biologica" fuori dalla tendina, in palette, solo se l'INCI ha "(\*)".

**Se voglio cambiare X → Y (sezione attivi scheda prodotto):**
- Logica lista attivi (dedup, integrazione INCI, tetto, nomi brevettati) → `renderActives()` + `openKiModal()` in `prodotto.html`.
- Quali attivi mostra un prodotto → `actives_main` in `assets/data.json` **e** `assets/data-inline.js` (identici; slug-id = L'Erboristica regular + Everby). Innovation = `it.actives`/`en.actives` in `assets/data.js` (`inn-*`).
- Descrizione/benefici di un attivo (pannello + modale) → `ACTIVES_LIB` (IT) + `ACTIVES_EN` (EN) in `prodotto.html`; mapping nome→chiave in `ING_KEY_MAP`.
- Legenda "(\*)" → elemento `#pdInciNote` in `prodotto.html` (mostrato se `product.inci` contiene "(\*)").

**Agg. (2ª tranche):** rimossa "PURYSENS" dal nome Maschera Argilla; tolti "Oro di Baobab"/"Nutra Repair" dai TITOLI dei 4 prodotti Nutra (la LINEA resta "Nutra Repair"); ri-verifica video Sphea mobile (autoplay best-practice + fallback al primo tocco; emulazione preview più severa del device reale). Solo `data.json`+`data-inline.js` per i nomi → titolo = `toTitleCase(short || name)`.

**Agg. (3ª tranche):** video Sphea compresso 12,4→1,8 MB (1600x800 CRF23, backup in `immagini/_hero_backup_sphea_video/` gitignored); Privacy+Cookie → topbar ora presente (fix `defer` su app.js) + tasto Indietro (`getHierarchyParent`→index.html) + topbar sempre visibile (CSS `transform:none`); hero Terzisti → foto `immagini/terzisti/hero.webp` con scrim, rimossi atomo/particelle/scritta "MADE".

**Agg. (4ª tranche) — ONLINE:** testo hero Terzisti riscritto con interruzioni (EN+IT); form contatti confermato → info@athenas.it (fallback mailto, nessuna modifica); `app.js?v=10→v=11` su 16 pagine (avevo toccato app.js); CONSEGNA-TECNICO.md → nuove sezioni "⭐ COSA CONSEGNARE" (consegnare il repo GitHub; cartelle foto-archivio gitignored = non online; form→info@athenas.it) e "🔌 COSA ABBIAMO GIÀ COLLEGATO" (GA4, banner cookie GDPR, Iubenda, `.htaccess`+`netlify.toml`, Facebook Pixel, SEO/Schema.org, form, font self-hosted, tutto spiegato con stato). **Push su origin/main** (Netlify auto-deploy).

**Agg. (5ª tranche) — batch correzioni (NON ancora pushato):** ricerca (`search-data.js`) ora linka alle schede interne (non a erboristica.com) + prefisso linea/brand su ogni risultato; Privacy (rimossi watermark+righe verticali, fix titolo sotto topbar); Cookie hero allineato a Privacy; Linee lead ":"→"." + "Una" maiuscola + max-width 42ch (no overlap foto); Linea hero padding responsivo + titolo ridotto (titoli lunghi non più tagliati); preload immagine hero (linee+terzisti). ⚠️ overlap/clearance da confermare su desktop largo (preview 731px).

**Agg. (6ª tranche) — ricerca rifatta (NON pushato):** ricerca ora lingua-aware (EN→nomi EN, IT→IT) + prodotti cercabili da ogni pagina (lazy-fetch `data.json`, 92 voci con name_en) + minimo 2 caratteri + etichetta tipo tradotta (Prodotto/Product…) + titoli linea/brand in corsivo (`search-data.js`+`app.js`). Card prodotto: titolo in corsivo title-case (non maiuscolo). Sphea pagina linea: testi target/desc ingranditi. Perf: preload hero su `linea.html` (inline, legge `?id`). `app.js?v=11→v=12`. ⚠️ cache immagini resta `must-revalidate` (round-trip per nav).

**Agg. (7ª tranche, NON pushato):** card correlate "Dalla stessa linea" (`prodotto.html`) → corsivo title-case (era maiuscolo); risolta regressione mia (toTitleCase fuori scope in renderRelated → card sparite → inline title-case). Crop hero pagine Linea `center`→`right center` (prodotti a destra interi, era il problema Cocco). ⚠️ crop da confermare su desktop largo.

**Agg. (8ª tranche, NON pushato):** ricerca da **1 carattere** + ordine **alfabetico** per titolo (`search-data.js` `search()`; `app.js` `render()` min-length 1) — coerenza ("a"→A-Z); **scroll trackpad** sui suggerimenti riparato (era Lenis che dirottava il wheel → `lenis.stop()` in `openSearch`/`start()` in `closeSearch` + `overscroll-behavior:contain` su `.search-overlay__results`; effetto solo su desktop >860px dove Lenis è attivo); **lentezza foto online** → `netlify.toml` immagini da `must-revalidate` a `stale-while-revalidate` (jpg/jpeg/png/webp 86400, mp4 604800): niente più round-trip bloccante per foto, serve la cache e rivalida in background (effetto solo online; primo load resta legato a rete/peso). `app.js?v=12→v=13` (16 pagine).

**Aperto:** legenda "(\*)" su Sphea/Kaley custom; fantasmi peptidi residui fuori List A; claim SPF/Omega/Pigmenti lasciati. **Da pushare: blocco 5ª-8ª tranche.**

---

# 🛠️ Sessione 2 Giugno 2026 — doc correzioni + fix foto stirate + archivio galleria

**Vedi `HANDOFF.md` (blocco "SESSIONE 2 giugno") per il dettaglio completo.** Sintesi:
- **Doc correzioni** applicate e **pushate** su 11 pagine/file: Home, `linee.html`, Sphea (scheda: testi ingranditi+breathing+arricchimento brochure), Everby (filosofia/routine/Cityblock 365/Lash Me clinico/fix Pump&Plump-HA/Pepti Boom clinico), Kaley (piramidi olfattive ora renderizzate + restyle, testi hero ingranditi), Erboristica (Argan/Antietà "Skin Longevity"/Estratti raggruppati con intestazioni/Uomo + descr. siero), Laboratorio (rimozioni + blocco "Dove cerchiamo gli ingredienti"), Sostenibilità (rimosse statistiche X/87 + descr. lunghe cert), Contatti (referenti reali).
- **Fix foto stirate** (pushato): 17 hero Everby+Uomo forzati a 3:4 (stiramento orizzontale) → ripristinati a 0.664 da `_GALLERIA/.../prodotto-pack/`. Cache-buster card `linea.html` → `?v=5`.
- **Archivio galleria unico** (SOLO LOCALE, `_GALLERIA` è gitignored): consolidate le foto del sito nella galleria (pack/attivi + Kaley/Sphea `pagina-prodotto/` + `_pagine/`). Rimossa `illumia/siero-viso-antimacchie` (obsoleta).
- **Pulizia dati**: rimossi 12 blocchi `images` morti Kaley/Sphea da `data.json`+`data-inline.js`.

**Se voglio cambiare X → Y (foto):**
- Foto prodotto Erboristica/Everby/Uomo (hero scheda + card linea) → `immagini/<linea>/<prodotto>/hero.webp`; 2ª foto → `det-01.webp`; 3ª → `det-02.webp` (mancante per tutti).
- Foto Kaley → `immagini/kaley/<frag>/pack-gradiente.webp` (pagina custom `prodotto-kaley.html`). Foto Sphea → `immagini/sphea/<slug>/packaging.webp`+`attivi.webp` (pagina custom `prodotto-sphea.html`).
- Cambiata una foto e online resta vecchia? → bump `?v=N` in `linee/linea.html` (card) / cache CDN.
- Archivio master di tutte le foto (NON online) → `immagini/_GALLERIA/` (gitignored).

**Aperto:** terza foto `det-02` tutti i prodotti; foto reali pagine principali; cocco/scrub pack landscape in galleria.

---

# 🛠️ Sessione 1 Giugno 2026 — i18n completo schede prodotto + libreria attivi + rimozione tag

**Obiettivo utente:** completare la traduzione EN delle schede `prodotto.html` (linea L'Erboristica; Kaley/Everby/Sphea esclusi = nomi propri), tradurre anche le finestrelle attivi/ingredienti, rimuovere i tag riquadrati in fondo al modale attivi (Lenitiva/Cica/Riparatrice/Anti-rossori), confermare che il modale usi la palette della linea.

**Se voglio cambiare X → Y:**
- Testo statico scheda (heading sezioni, INCI, placeholder) → `prodotto.html`, attributi `data-it/data-en` (li gestisce `applyLang()` di `app.js`).
- Nome/claim/descrizione/uso/specs + lista attivi + formula + correlati al **cambio lingua** → `renderLocalized()` in `prodotto.html` (richiamata su evento `lang-change`).
- Testo libreria attivi (modale + righe) → `ACTIVES_LIB` (IT) + **`ACTIVES_EN`** (EN) in `prodotto.html`; fusione via `actLoc(key)`.
- Nome/claim/descrizione/uso prodotto → `name_en/subtitle_en/description_en/usage_en` in **`assets/data.json` E `assets/data-inline.js`** (devono restare identici; `data-inline.js` è la fonte runtime). I 6 innovation legacy (`inn-*`) stanno in `assets/data.js` (oggetto `it`/`en` già completo).

**Fatto (3 blocchi, tutti verificati in preview :8088):**
1. **UI/tecnica** — listener `lang-change` + `renderLocalized()` (la scheda prima NON si ri-traduceva); chrome statico → `data-it/data-en`; label righe attivi lang-aware; **tag riquadrati rimossi** dal modale (`ki-modal__tags`) e dalla riga espansa (`ki-detail__tags`); palette modale = tint linea (confermato). Righe/card ricostruite con `.is-visible` (il reveal observer non le ri-osserva).
2. **Libreria attivi** — `ACTIVES_EN` per 55 attivi (nome descrittivo tradotto, INCI/nomi propri invariati); `actLoc` rifattorizzato a chiave.
3. **Dati prodotto** — `_en` (4 campi) aggiunti a tutti i **70 prodotti L'Erboristica** via script (insert dopo `_it`, round-trip JSON fedele, i 2 file restano identici: `files identical: true`).

**Verifiche:** antietà/uomo/estratti — nome+claim+descrizione+correlati passano a EN; modale attivi (es. "Bergamot Essential Oil", "Hyaluronic Acid") con role/origine/meccanismo/evidenza EN; bg modale = tint linea. `node --check` script OK; nessun riferimento orfano (kiCount/kiModalTags/data.tags rimossi).

**Bloccanti risolti (stessa sessione):**
- `terzisti.html` (pagina pubblica): 3 `<h2>` + 6 `tz-cap__name` + 4 `tz-step__name` → `data-it/data-en` (erano IT hardcoded). Verificato EN.
- `prodotto.html` card correlate: sottotitolo EN-aware (`firstSent(subtitle_en)` in EN, `DESC_SHORT` solo IT). Nome + claim card ora tradotti.

**EN esteso a Kaley / Everby / Sphea (NON esclusi — solo i nomi propri restano):**
- Datastore `data.json`+`data-inline.js`: `_en` per everby 10 + kaley 7 + sphea 5 (file identici). Everby → `prodotto.html`, EN completo.
- `linee/prodotto-sphea.html`: `SPHEA_EN` (5 sieri) + `ACTIVES_EN` (7) + meta/clinical/dossier EN; **re-render in-place su `lang-change`, niente reload** (`renderPage(id)` idempotente, flag `_spheaOnce` per i listener una-tantum, `curLang()` a runtime).
- `linee/prodotto-kaley.html`: `KALEY_EN` (7 fragranze) + card EN + tutti i statici (piramide, spec, formula, INCI, "Altre fragranze"); **re-render in-place** (`paintKaley()` + `renderRelated(lang)`), niente reload.
- Hub `everby/kaley/sphea.html`: già bilingui (0 gap).
- **Audit:** 0 gap `data-it`/`data-en`; `data.json`≡`data-inline.js`; 0 prodotti senza `_en`.

**Push in sospeso.**

---

# 🛠️ Sessione 31 Maggio 2026 (round 5: banner B2B "Porta … nel tuo assortimento" su pagine linea)

**Banner CTA B2B in fondo a tutte le pagine di linea (tranne Sphea).** Stessa struttura del `.ev-cta` di Everby (heading + sottotitolo + 2 bottoni: "Richiedi campioni" → `../contatti.html#scrivici`, "Scarica catalogo" → download diretto `../uploads/catalogo-athenas-2026.pdf` con nome file localizzato IT/EN via `data-dl-it/en` + script `apply()` su `lang-change`). Bilingue IT/EN.
- **`linee/everby.html`**: già fatto (round precedente) — "Porta Everby nel tuo assortimento".
- **`linee/kaley.html`**: gli stili `.kf-cta`/`.kf-btn` (bordeaux, in palette) c'erano ma mancava il markup → **aggiunto** ("Porta Kaley nel tuo assortimento" / "Bring Kaley to your assortment", `#kfCatalogDownload`). Padding ridotto `clamp(80,11vw,140)`→`clamp(48,7vw,88)`.
- **`linee/linea.html`** (linee L'Erboristica dinamiche): aggiunta nuova `.line-cta` dopo la sezione prodotti. Heading **dinamico** col nome breve linea: `Porta la linea <em>${line.shortName}</em> nel tuo assortimento.` / `Bring the <em>${shortName}</em> line to your assortment.` (settato in JS via `setAttribute data-it/data-en` + `ATH.applyLang()`; `&`→`&amp;`). **Sfondo in palette della linea**: `--line-cta-bg` = `linear-gradient(150deg, dk(accent,0.6), dk(accent,0.4))` (riusa l'accento/`dk()` già calcolati per il footer). Bottoni: solid usa `var(--gold)` (=accento linea), ghost cream. `#lineCatalogDownload` con stessa logica nome-file. Verificato cocco (teal) e uomo (navy).
- **Sphea**: escluso (come richiesto).
- ⚠️ **Reveal non testabile nel preview**: l'IntersectionObserver headless del preview NON scatta (test minimale: `ioFired:null` su hero in viewport) → tutti i `[data-reveal]` (hero/prodotti/CTA) appaiono opacity:0 solo nel preview; in browser reale si rivelano (meccanismo `initReveal()` in app.js, identico al resto pagina). Contenuto/palette/bottoni/PDF 200 verificati via DOM.

---

# 🛠️ Sessione 31 Maggio 2026 (round 4: sedi laboratorio + AUDIT sito + i18n bande index)

**Sedi card partner laboratorio (`laboratorio.html`):** aggiunta/corretta la riga "Sede" (bilingue IT/EN, città→`<span data-it/data-en>`): **Ferrara** (Università di Ferrara, "Italia"→bilingue), **Milano** (Complife, prima era solo "· Italia"), **Bologna** (Gelt International, prima NON aveva la riga Sede → aggiunta).

**AUDIT approfondito sito (script una-tantum, poi rimossi):**
- **URL puliti Netlify** (`.html`): oltre ad app.js (round 3), scansionati TUTTI gli `<script>` inline delle pagine → nessun altro controllo `.html` fragile. ✅
- **Link interni `.html` rotti:** nessuno (il `/linee.html` in 404.html è root-relative, valido). ✅
- **Path immagine nei dati vs disco:** Erboristica/Everby → tutti gli `hero`/`det-01` presenti (Stay Porefect era l'unico mancante, già fixato round 3). ⚠️ **Kaley (7) e Sphea (5)** hanno `hero`/`det-01` in `data.json` che puntano a file inesistenti — ma quei brand usano pagine custom (Kaley redirect erboristica.com; Sphea pagina dedicata) → da confermare che non vengano mai aperti via `prodotto.html` (mostrerebbe il mock). **92 `det-02`/still-life mancanti** = placeholder attesi (404 gestito).
- **i18n HTML (`data-it` senza `data-en`):** con parsing robusto **0 gap reali** (i "24" di un primo scan erano falsi positivi: i `<em>`/`<br>` dentro i valori `data-it` confondevano il regex). Nota tecnica: `applyLang()` (app.js) fa `el.innerHTML/textContent` e **crasherebbe** su un `data-it` senza `data-en` → quindi il bilanciamento è di fatto garantito.
- **Testo hardcoded senza i18n (pagine pubbliche):** trovate e **FIXATE** le 2 bande `index.html` "Territorio/Tra Toscana ed Emilia" e "Dentro/Le persone prima delle macchine" (eyebrow+titolo+corpo, prima solo IT → aggiunto `data-it`/`data-en`, verificato switch EN). `presentazione.html` (~35 stringhe IT) **esclusa** = pagina interna (robots disallow).

**i18n COMPLETATO (questa parte):**
- **Ricerca bilingue** (`assets/search-data.js`): aggiunti `title_en`/`desc_en` a PAGES/BRANDS/LINES; `getIndex()` risolve titolo+descrizione nella lingua attiva (`window.ATH.lang`) e tiene entrambe in `alt` per il match cross-lingua (query IT trova in EN e viceversa, `scoreDoc` include `alt`); prodotti usano `name_en`/`subtitle_en` dove presenti, fallback IT. Verificato: "lab"→"R&D Lab", "sustainability"→"Sustainability", "men"→"Men" (linea Uomo). ⚠️ Solo **24/116 prodotti hanno `name_en` e 0 hanno `subtitle_en`** → i nomi/sottotitoli prodotto senza EN restano IT (task dati a parte: tradurre 116 `name_en`/`subtitle_en` in data.json+data-inline.js).
- **Titoli pagina bilingui** (`<title data-it data-en>` su 404/contatti/index/laboratorio/linee/sostenibilita/terzisti): `applyLang()` aggiorna `document.title` allo switch lingua. Verificato (IT↔EN). I titoli **dinamici** (prodotto/linea/brand hub, impostati via JS col nome prodotto/brand) lasciati invariati = parte del task traduzione prodotti.
- **`presentazione.html` ELIMINATA** (pagina interna) + tolta la riga `Disallow` da `robots.txt` (nessun link reale vi puntava).

**⚠️ i18n RESIDUO:** tradurre i 116 `name_en`/`subtitle_en` prodotto (per ricerca + titoli dinamici scheda/linea in EN); 1 nota hardcoded in `linee/prodotto-kaley.html` (redirect, minore).

**Nota proattività:** creati 3 script di audit (i18n gap, path immagine, link/`.html`) riutilizzabili come QA gate prima di ogni push.

---

# 🛠️ Sessione 31 Maggio 2026 (round 3: laboratorio cleanup + i18n EN completo)

**`laboratorio.html`:**
- **Rimosso** l'eyebrow del hero "Laboratorio R&S · Pianoro (BO)" (`.lh__eyebrow`).
- **Rimosso** l'intero banner CTA finale "Vuoi vedere il laboratorio? / Visite su appuntamento…" (`<section class="lab-cta">`): ora dopo la sezione GMP segue direttamente il footer (la regola CSS `.lab-gmp ~ .footer` dà già il margine; gli stili `.lab-cta`/`.lab-btn` restano come dead-CSS innocuo).
- **Traduzione EN completa** della pagina. Aggiunti `data-it`/`data-en` mancanti su: eyebrow "01 · Dal concept al prodotto", numeri fase "— Fase 0X", titoli fase (`<h2>` con `<br>`/`<em>` dentro l'attributo → `applyLang` usa `innerHTML` quando il valore contiene `<`), h3 "La rete di controllo indipendente", h4 "Università di Ferrara", titolo origine "Dove cerchiamo gli ingredienti".
- **Fix bug i18n h2 GMP**: aveva `data-it="Una sola fabbrica"` (senza `<em>`) → in EN `textContent` cancellava la parte "tracciata lotto per lotto". Spostato tutto il markup (`<em>`) negli attributi dell'`<h2>`.
- **Globo origini i18n**: i contenuti erano generati via JS solo in IT (`nameIt`/`placeIt`/`descIt`). Aggiunti campi `labelEn`/`placeEn`/`nameEn`/`placeEnLong`/`descEn` a tutti i 15 marker + `placeEn` all'HQ; getter `mLabel/mPlace/mName/mPlaceLong/mDesc` che leggono `window.ATH.lang`; counter, righe accordion, pin e pannello dettaglio resi language-aware con listener `lang-change` (aggiorna anche il dettaglio se aperto). Counter default "15 origini · 14 ingredienti" / "15 origins · 14 ingredients".

**Verificato (preview :8088, `preview_eval`):** load IT di default corretto; switch EN traduce tutto (statico + globo); switch IT↔EN bidirezionale ok incl. dettaglio aperto; 0 errori console; hero senza eyebrow, CTA assente, footer subito dopo GMP. (Screenshot non affidabile: il loop di animazione globo/particelle manda in timeout la cattura → verifica fatta via DOM.)

**`sostenibilita.html` (3 fix):**
- **Header certificazioni duplicato**: l'eyebrow aveva `data-it="— 03 / Le nostre certificazioni"` mentre accanto c'è già `<span class="num">— 03</span>` → rendeva "— 03 — 03 / …". Eyebrow ridotto a "Le nostre certificazioni"/"Our certifications" (come "— 02 / I pilastri").
- **Traduzione EN**: aggiunti `data-it`/`data-en` a `pillar-block__index` "— Pilastro 01/02" → "— Pillar 01/02" (unici gap reali; card certificazioni JS già tradotte). Resta in IT solo il banner cookie globale (app.js, condiviso, → Iubenda) e il placeholder foto "Foto · Natura".
- **Numeri impatto "tagliati"**: il watermark `.impact-item__ghost` (95/0/8) era a `right:-0.1em; bottom:-0.15em`, sbordava ~22px ed era tagliato dall'`overflow:hidden` sul bordo inferiore (section `padding-bottom:0`) → sembrava un numero mozzato sul confine con la sezione nera. Portato a `right:.04em; bottom:0` → fantasma interamente dentro la card (verificato overflow 0px).

**Nota file Higgsfield logo**: il PNG sorgente (`hf_..._43e9ac68-...png`, anche la copia "(1)") è **2688×1520 Format24bppRgb, NON trasparente** — lo "scacchiere" è disegnato nei pixel (finta trasparenza). Va sempre processato (chroma-key + crop) prima dell'uso.

**Logo l'Erboristica aggiornato (`immagini/brand-erboristica/logo.png`):** usato da `linee.html` (`.line-logo`, sezione `ls-cream`) e `linee/erboristica.html` (`<h1><img>`, hero verde scuro). Sorgente fornita era un export Higgsfield 2688×1520 con **sfondo checkerboard bakeato nei pixel** (no alpha) + molto margine. Processato via System.Drawing/LockBits: chroma-key per luminanza (trasparente >215, opaco <165, ramp anti-alias) + crop al bounding box → PNG 32bpp ARGB trasparente **2543×435** (ratio 5.85, vs 5.03 del vecchio). ⚠️ Logo marrone su hero verde scuro di erboristica.html = contrasto basso (stato preesistente, vecchio logo era anch'esso marrone); valutare versione chiara dedicata se serve più leggibilità.

**Sezione download catalogo (`contatti.html`):** nuova banda `.cat-section` `#catalogo` inserita **tra il banner foto (`.loc-banner`, — 01) e il form (`.form-section`)**; form rinumerato **— 02 → — 03**, catalogo **— 02**. Titolo+sottotitolo bilingui ("Scarica l'ultimo catalogo." / "Download our latest catalogue.") + bottone gold con icona download. PDF copiato dal backup in **`uploads/catalogo-athenas-2026.pdf`** (5.26 MB). Link `#catalogDownload` con `data-href-it/en` + `data-dl-it/en` e piccolo script (`applyCatLang`, hook `lang-change`) che imposta `href` e **`download`** per lingua: il file salvato si chiama `Catalogo Athena's 2026.pdf` (IT) / `Athena's Catalogue 2026.pdf` (EN) — il nome interno reale non è mai mostrato. Verificato IT↔EN + PDF 200. ⚠️ `uploads/` è in **robots Disallow** → PDF non indicizzato (scaricabile comunque); il PNG sorgente `hf_...png` è opaco (vedi nota sopra). Anchor aggiunti: form `#scrivici`, catalogo `#catalogo`.

**Everby CTA (`linee/everby.html`) — bottoni + banner:** sezione `.ev-cta` ("Porta Everby nel tuo assortimento"):
- **"Richiedi campioni"** → `../contatti.html#scrivici` (atterra sul form).
- **"Scarica catalogo"** → ora **download diretto** del PDF (`../uploads/catalogo-athenas-2026.pdf`, `target=_blank`), con nome file localizzato via `data-dl-it/en` + script `apply()` su `lang-change` (id `evCatalogDownload`): `Catalogo Athena's 2026.pdf` / `Athena's Catalogue 2026.pdf`.
- **Banda meno alta**: padding `clamp(80px,11vw,140px)` → **`clamp(48px,7vw,88px)`** (troppo nero sopra/sotto). Verificato (EN/IT, PDF 200, padding-top 56px @viewport).

---

# 🛠️ Sessione 31 Maggio 2026 (round 3: bug URL puliti Netlify + etichette "Foto ·")

**ROOT CAUSE discrepanze online/locale — Netlify serve URL SENZA `.html`** (`/prodotto` invece di `/prodotto.html`). Diversi controlli in `assets/app.js` facevano match su `.html` → si rompevano **solo online**:
- **`getHierarchyParent`** (tasto **Indietro**): `if (file === 'prodotto.html')` → online `file` = `'prodotto'` → falliva → **nessun tasto Indietro** (es. scheda Stay Porefect). Fix: path normalizzato con `.replace(/\.html$/,'')`, confronto `=== 'prodotto'`, regex linea/brand rese estensione-agnostiche (`...sphea$`, `...linea$`, ecc.).
- **`resolveCookieTheme`** (palette banner cookie): `/\/prodotto\.html$/` → `/\/prodotto(\.html)?$/`.
- **`trackFunnelStep`** (GA analytics): tutti i `\.html$` → `$` con path normalizzato.
- Verificato con simulazione node: `/prodotto` e `/prodotto.html` (everby) → entrambi `linee/everby.html`; sphea/linea/erboristica ok. Tasto Indietro visibile nel DOM (href `linee/everby.html`). `node --check app.js` OK, 0 errori console.

**Etichette "Foto · …" sovrapposte alle foto reali (`index.html`):** rimosse le 3 `ve-zz__ph-tag` (Cosmetica naturale / Laboratorio R&S / La famiglia) che mostravano il titolo-placeholder SOPRA le foto vere nella sezione zig-zag. (La regola CSS `.ve-zz__ph-tag` resta inutilizzata/innocua.) Le altre `photo-slot__label` rimaste sono in slot SENZA foto reale (placeholder legittimi) → lasciati.

**Nota "Tra Toscana ed Emilia":** l'immagine `immagini/azienda/panorama-appennini.webp` esiste (449 KB) — non è rotta; la differenza vista dall'amico era il deploy vecchio.

**Stato deploy (verificato `git`):** `HEAD == origin/main` (0/0) — i round 1-2 sono **già committati e online** (video Sphea, loghi certificazioni, Made in Italy, footer→linee, ecc., incl. commit `9b7e6dd`). **NON ancora committate/online: solo le 5 modifiche di questo round 3** → `assets/app.js` (fix URL puliti / tasto Indietro), `assets/data-inline.js` + `assets/data.json` (path foto Stay Porefect `stay-porefect`→`stay-po`), `index.html` (etichette "Foto ·" rimosse), `PROGRESS.md`. **Ecco perché online il tasto Indietro manca e le foto Stay Porefect non si vedono.** Serve un `git push` per allinearle (Netlify auto-build).

---

# 🛠️ Sessione 31 Maggio 2026 (round 2: footer/catalogo, video Sphea, loghi certificazioni)

**Foto scheda Everby "Stay Porefect" (`prodotto.html?id=everby-...-stay-po`):** non comparivano per **mismatch di path** nei dati — `images.*` puntava a `immagini/everby/...-stay-porefect/` mentre la cartella reale (e lo slug = id senza prefisso `everby-`) è `...-stay-po/`. Corretto in `assets/data-inline.js` (sorgente runtime) **e** `assets/data.json` (mirror). Foto flat già presenti e corrette: `hero.webp` (pack mint) + `det-01.webp` (attivi: salice + zinco/sale + semi bakuchiol + gel), dai master in `immagini/_GALLERIA/everby/trattamento-viso-perfezionatore-pori-dilatati-stay-po/`. `det-02` (ambient/still-life) non disponibile → slot placeholder. Verificato: hero 200 + det-01 200 caricano, 0 errori console. **Mappa**: foto scheda = `images.hero/detail_1/detail_2` del prodotto in `data-inline.js`; lo slug cartella DEVE combaciare con l'`id` senza `everby-`/linea.



**Footer "Catalogo prodotti" → Linee (`assets/app.js`):** il link B2B "Catalogo prodotti" puntava a `catalogo.html` (pagina obsoleta) → ora punta a **`linee.html`** (etichetta invariata, in futuro Linee verrà rinominata "Catalogo"). Stessa cosa nella ricerca (`assets/search-data.js`): rimossa la voce `/catalogo.html`, accorpati i tag `catalogo`/`referenze` nella voce `/linee.html`.

**`catalogo.html` ELIMINATA** (`git rm -f`): nessun link reale vi puntava più (solo commenti CSS in `linee.html` e doc). Rimosso anche l'`<url>` da `sitemap.xml`. ⚠️ I file doc (CLAUDE.md, AUDIT-2026.md, ecc.) citano ancora "catalogo.html" come storico — non sono link serviti.

**Flash hero Sphea risolto (`linee/sphea.html`):** prima del video appariva per un istante la **foto vecchia** (`poster="...lifestyle-01.jpg"`). Estratto il **primo frame del video** (`immagini/sphea/hero-poster.jpg`, 3000×1500, via `imageio` — niente ffmpeg sulla macchina) e impostato come `poster` + `preload="auto"`. Ora il poster coincide col primo fotogramma → transizione invisibile, nessuna foto vecchia. Sfondo di fallback `#0e1a2c`.

**Loghi certificazioni ovunque + fix bug "quadrato" (`sostenibilita.html`):**
- Prima mostrava il logo solo su **Dermatologico**; ora logo (mask oro) su **4 card**: Plant Based → `--cert-plant-based`, Vegan → `--cert-vegan`, Dermatologico → `--cert-dermatologicamente`, Nichel·Cromo·Cobalto → `--cert-nickel-cobalto` (file in `immagini/certificazioni/`, mask base64 in `assets/cert-masks.css`). **OPIMM**: logo fornito dall'utente (`OPIMM.jpg`, teal su bianco, 225px) → convertito in `immagini/certificazioni/opimm.png` (alpha da non-bianco), aggiunto `opimm` ai `slugs` di `_gen_mask_css.py` e **rigenerato `assets/cert-masks.css`** (`--cert-opimm`), attivato in `CERT_LOGOS` → ora **logo oro** come gli altri (sorgente 225px = un filo morbido a 120px, ma ok). **Made in Italy**: il file fornito era un **preview Adobe Stock con watermark** → scartato. Su richiesta utente **rigenerato su Higgsfield** (`nano_banana_pro`, 2k, 21:9, fondo bianco) identico al riferimento — barra tricolore + "MADE IN ITALY". **Tutto il bianco reso trasparente** (sfondo esterno + striscia centrale bandiera + buchi interni delle lettere) con keying alpha sfumato sulla luminanza → la card si vede attraverso ovunque; la bandiera resta verde–[card]–rosso col bordo grigio, leggibile come tricolore. `immagini/certificazioni/made-in-italy.png` (trasparente, 800×254, ~125 KB). Agganciato come **immagine a colori** (mantiene il tricolore, NON mask oro) via nuova mappa `CERT_LOGO_IMG` + branch nel render (`.cert-card__logo--img img`, max 240×72, contain). **Ora tutte e 6 le card hanno il logo.**
- **Bug "logo diventa quadrato coi bordi rovinati" al click/hover**: causato dal tilt 3D (`perspective()` inline + `transform-style:preserve-3d` + `will-change:transform`) che rompeva il CSS-mask in compositing → si vedeva il quadrato oro pieno. **Rimosso il tilt 3D** (IIFE + regole CSS), lo `scale` hover spostato dal `.cert-card__logo-mark` (mascherato) al contenitore `.cert-card__logo` (non mascherato). Resta il lift `translateY(-3px)`.
- **Card Plant Based ridimensionata**: era `2×2` (`.cert-card--big`), troppo grande. Ora **griglia a 3 colonne, tutte le 6 card uguali 1×1** (richiesta utente), niente più card in evidenza. Tagline Plant Based estesa (IT+EN, "due parole in più").
- Box simbolo uniforme: card con logo → mask oro; card senza → icona SVG ingrandita a 54px nello stesso box (heights coerenti; quando arrivano i loghi OPIMM/Made in Italy la griglia resta identica).

**Verificato (preview :8088, `preview_eval` — screenshot inaffidabile su pagina Lenis):** sostenibilità 3 col / 6 card, 4 mask oro 120×120 risolte + 2 icone 54px, 0 errori console, mousemove non applica più transform (tilt sparito), click apre ancora il pannello dettaglio; footer `Catalogo prodotti`→`linee.html`; `hero-poster.jpg` 200; `catalogo.html` 404.

---

# 🛠️ Sessione 31 Maggio 2026 (correzioni cliente — round 1: copy/UI sicure)

Lista correzioni cliente valutata insieme. Eseguite **solo le modifiche sicure e autonome**; tutto ciò che richiede conferma azienda/laboratorio è **congelato** e raccolto in **[DOMANDE-AZIENDA.md](DOMANDE-AZIENDA.md)** (NON modificare quelle voci finché non arriva conferma).

**Fatto — menu & home (`assets/app.js`, `index.html`):**
- **Menu**: rimossa la voce **Catalogo** (resta **Linee**; in futuro Linee → rename "Catalogo"). `catalogo.html` resta raggiungibile dal footer.
- **Hero home leggibilità**: overlay scuro rinforzato in basso/sx + `text-shadow` su `.pg-hero h1` e `.pg-hero__lead`.
- **Banda "Quaranta minuti da Bologna" eliminata** (blocco + foto `stabilimento-esterno.jpg`); contenuto utile fuso nella banda precedente "Tra Toscana ed Emilia" (`.az-band--01`). Rimossa la regola CSS orfana `.az-band--02`.
- **Banda 03**: titolo "Una cucina, non una fabbrica" → **"Le persone, prima delle macchine."** (la parola "cucina" sfiorava il gourmand vietato). Sfondo banda 03 reso più scuro (override `.az-band--03 .az-band__overlay`) per leggibilità testo.
- **Riquadro verde conto terzi** (`.az-terzisti`): rimossa pill **COSMOS / "Cosmetica bio certificata"**; desc riscritta senza "cosmetica naturale **certificata**" né "**farmacie ed erboristerie**".
- **Timeline**: ridotta la lunghezza di scroll (`.tl-pin-outer` desktop `8000→5000px`, mobile `3400→2200px`).

**Fatto — sostenibilità (`sostenibilita.html`):**
- Riformulata la frase difensiva "Non è una scelta di marketing…" → "È il motivo per cui siamo nati, prima ancora che diventasse una tendenza…".
- **Packaging consapevole**: lasciato com'è (decisione utente "c"; eliminarlo lascerebbe l'header "Due impegni" con un solo pilastro).

**Fatto — i18n "Scorri":**
- L'indicatore in basso a destra ora è **"Scorri" (IT) / "Scroll" (EN)** su `index.html` (×2), `linee.html`, `catalogo.html`, `terzisti.html`, `sostenibilita.html`, `laboratorio.html` (prima "Scroll" fisso, alcuni senza i18n).

**Fatto — contatti (`contatti.html`):**
- Rimosso il campo upload **"Allegati"** (HTML + handler JS): su sito statico senza backend non era funzionante (`mailto` non porta allegati).

**Fatto — Sphea (`linee/sphea.html`):**
- Reveal foto: observer inline da `add + unobserve` (una sola volta) → **`toggle('is-visible')`**: l'effetto di comparsa si **ripete** a ogni rientro nel viewport (su e giù).

**Fatto — scheda prodotto, modale attivi (`prodotto.html`):**
- Modale ingrediente **agganciato alla palette**: box `background: var(--topbar-bg, var(--cream))` (= tint pagina) invece di `--cream` fisso; divisori su accento (`color-mix(--gold-deep)`); num/label già su `--gold-deep`.
- **Rimosso l'effetto "rewind"** alla chiusura: eliminata la tecnica `body.ki-modal-open { position: fixed }` + `window.scrollTo`; ora solo `overflow:hidden` + `lenis.stop()/start()`, la pagina resta dove era.

**Mappa "cambiare X → modifica Y":**
- Voci menu = `navLinks` in `renderTopbar` (`assets/app.js`).
- Testo "Scorri/Scroll" = `<span data-it="Scorri" data-en="Scroll">` dentro `.scroll-hint` di ogni pagina.
- Lunghezza scroll timeline = `.tl-pin-outer { height: calc(100vh + Npx) }` (desktop/mobile in `index.html`).
- Colore modale attivi = `--topbar-bg` (tint, impostato via JS in `prodotto.html`) per lo sfondo; `--gold-deep` per accenti/linee.
- Domande aperte da confermare con l'azienda = `DOMANDE-AZIENDA.md`.

**Decisioni di questo round:** menu → eliminare Catalogo / tenere Linee; "Terzisti" invariato; timeline NON si elimina (va riempita di foto); Packaging consapevole → lasciare (c); policy bio confermata (tenere Plant Based + cert. materia prima fornitore, togliere "biologico" sul prodotto finito).

**Nota operativa:** d'ora in poi aggiornare HANDOFF.md + PROGRESS.md a ogni modifica (regola utente). Verifica finale a occhio dall'utente (preview in timeout per Lenis): leggibilità hero/banda scura, scroll timeline, toggle Sphea, colore + assenza rewind del modale attivi.

---

# 🎨 Sessione 31 Maggio 2026 (sera) — Footer scuri contrastanti + topbar Kaley vinaccia

**Problema utente:** i footer "tintati chiari" erano quasi dello stesso colore dello sfondo pagina → effetto monocromo, nessuno stacco. Regola data: *footer in tonalità DIVERSA (più scura) della stessa palette-linea.*

**Fatto:**
- **Footer scuri per-linea** (nuovo blocco `body.footer-brand` in `assets/tokens.css`): testo chiaro, titoli/link-hover sull'accento brillante. `prodotto.html` + `linee/linea.html` passati da `footer-tinted` a `footer-brand`, `--footer-bg = darken(accent, 0.6)`.
- **Kaley** (`linee/kaley.html`): footer vinaccia `#481629` + topbar vinaccia `#330d1e` con testo cream **solo da scrollati** (`.topbar.solid`); in cima resta trasparente come ovunque (no barra colorata fissa in cima).
- **Sphea** (`linee/sphea.html` + `prodotto-sphea.html`): footer navy `#1d3157`, accento `#7da0d4`, topbar azzurro chiaro. Non più nero/oro originale.
- **Everby** (`linee/everby.html`): footer teal più profondo dello sfondo (`#bfe0d8` su `#eef6f4`) + titoli colonna verdi `#2f8c80`.
- **Banner "Skincare Innovation"** (hub `erboristica.html`): titolo scurito a viola `#4c326a` (non più monocromo).
- **Rifinitura "footer meno scuri"**: alleggerite le tonalità (darken `0.72 → 0.6`; kaley `#330d1e → #481629`; sphea `#14213d → #1d3157`) mantenendo lo stacco dallo sfondo chiaro.

**Mappa "cambiare X → modifica Y":**
- Colore footer scheda prodotto/linea = `--footer-bg` impostato via JS (helper `darkenHex`/`dk` con fattore 0.6) in `prodotto.html` / `linee/linea.html`; tema CSS in `body.footer-brand` (`tokens.css`).
- Footer/topbar Kaley = regole locali `.footer` e `.topbar.solid` nel `<style>` di `linee/kaley.html`.
- Footer Sphea = regola locale `.footer` in `linee/sphea.html` + `--footer-bg` JS (sphea hub e prodotto-sphea).

**Note tecniche:**
- ⚠️ Per leggere colori reali via `preview_eval` su elementi con `transition`, disabilitare la transizione (`el.style.transition='none'; void el.offsetHeight`) PRIMA di `getComputedStyle` — altrimenti si legge un valore a metà animazione (i falsi "link cream" di Everby erano questo, non un bug).
- `.topbar.solid { background: var(--topbar-bg, var(--cream)); color: var(--ink) }`: per topbar scuro serve override locale di background E colore testo.

---

# ✍️ Sessione 31 Maggio 2026 — Testi schede prodotto uniformati + fix card linea + push online

**Fatto:**
- Riscritti i testi delle **79 schede prodotto** Everby + L'Erboristica (`prodotto.html?id=...`): claim in diagonale = 1 frase pulita, descrizione = 2 frasi / max 3-3,5 righe con attivi chiave, senza emoji/bullet/"biologico". Kaley e Sphea NON toccati (già a posto). Modello di riferimento: `uomo-shampoo-doccia-uomo-active`.
- Modificati **insieme** `assets/data.json` + `assets/data-inline.js` (data-inline.js è la fonte runtime via `datastore.js`; vanno tenuti identici).
- Fix card pagina linea `linee/linea.html`: aggiunta voce `DESC_SHORT['inn-min-2']` (Mineral Infusions Rigenerante) che mancava e rendeva la card a 4 righe; ora tutte le mini-card a 2 righe coerenti con le Pearls.
- `.gitignore`: escluso scratch root (`/_*`) e backup immagini locali pesanti (`immagini/_GALLERIA`, `immagini/_hero_backup_*`).
- **Push online**: commit `f9ca739` → `origin/main` (212 file, ~38 MB, include foto reali prodotto/azienda/certificazioni sessioni precedenti). Netlify deploy automatico.

**Mappa "cambiare X → modifica Y":**
- Claim diagonale scheda prodotto = `subtitle_it` (1ª frase) in `data.json`+`data-inline.js`.
- Descrizione scheda prodotto = prime 2 frasi di `description_it` in `data.json`+`data-inline.js`.
- Testo card mini in pagina linea = `DESC_SHORT[id]` in `linee/linea.html` (fallback: 1ª frase desc legacy).

**Note tecniche:**
- Il rendering scheda spezza il claim sulla prima `.` → subtitle = 1 sola frase, niente punti interni problematici.
- 2 id master troncati a 60 char: `everby-...-stay-po`, `mineral-infusions-...-elasticizzan`.
- Verifica solo via `preview_eval` (screenshot in timeout per Lenis); navigazione con path assoluti.

---

# 📸 Sessione 28 Maggio 2026 (pomeriggio) — Generazione foto

> Vedi **HANDOFF.md** per il dettaglio operativo aggiornato. Sintesi:

**Foto generate (gpt_image_2, 2k, high):**
- **Cocco**: 7 HERO packshot ri-ambientati su gradiente azzurro polvere (`immagini/cocco/_reambient/`) + 8 concept attivi macro (`immagini/cocco/_concept/`).
- **Everby**: 11 concept attivi completi (incl. Cityblock 365); 2 HERO su mint fatti (Cica Cloud, Milky Rice in `immagini/everby/_reambient/`), **8 HERO in sospeso** per outage `media_confirm` Higgsfield.
- **Uomo**: 8 concept attivi in stile realistico (`immagini/uomo/_concept/`).

**Workflow foto consolidati:**
- *Re-ambiance HERO*: packshot reale + (per uniformare) un HERO già approvato come 2ª reference di sfondo/luce → es. Everby usa `job_id 78bf0297` (Cica Cloud). Confermare i media SINGOLARMENTE (batch confirm rotto).
- *Concept attivi*: prompt macro strutturato (WORLD/LIGHTING/CAMERA/COLOR/MOOD/NEGATIVE/QUALITY), attivi reali dal DOCX, sfondo coordinato alla linea, imperfezioni naturali, "real photo not AI".
- *Uomo realistico*: luce naturale soft ~5000K (no faretto/tungsten/vignette), sfondo `#3a2e26`, imperfezioni, no CGI.

**Dati corretti (DOCX = verità)** su `data-inline.js`+`data.json`+`data.js`: attivi Cocco di Crema Corpo, Scrub (albicocca, non zucchero), Shampoo (mallo di noce, non seta), Olio Secco (mandorle, non jojoba), Spray.

**Da fare:** completare 8 HERO Everby; packshot Cityblock 365; cablare foto nelle schede (webp + `images.*` in data); fix INCI residui `data.js` + encoding SKU/`Mono�`.

---

# 🚀 HANDOFF — Sessione 26-27 Maggio 2026

> **Per la nuova conversazione Claude Code**: leggi questa sezione prima di tutto. Riassume dove siamo, cosa è stato deciso, e cosa rimane da fare.

## Stato attuale

Il sito è **funzionante online** su Netlify (`https://creative-sunburst-9a3c92.netlify.app`). Stiamo lavorando alla **scheda prodotto dinamica** (`prodotto.html?id=<slug>`) — era stata trasformata in redirect a erboristica.com, ora ripristinata e in fase di redesign.

### Cosa è stato fatto in questa sessione

1. **`prodotto.html` ripristinato** dal backup `Desktop/erboristica-site-backup-2026-05-06/prodotto.html` (1.360 righe) — prima era un redirect di 15 righe.

2. **Link prodotti ridiretti a scheda interna**:
   - `linee/linea.html` (riga ~1009): `ctaHref` ora punta a `../prodotto.html?id=${p.id}` invece di `erboristica.com`.
   - `linee/everby.html`: 11 bottoni "Acquista su erboristica.com" sostituiti con "Scopri il prodotto →" verso schede interne.
   - `linee/kaley.html`: 7 bottoni idem.
   - Lo script che ha fatto il rewrite: `C:\Users\jagio\Desktop\_athena_inventory\rewrite_brand_links.py`.

3. **Layout scheda prodotto in redesign**. Decisione finale presa con l'utente (Jagio):
   - **HERO** invariato: foto sinistra full-height, info a destra (brand, nome, sub, desc, specs, CTA Acquista).
   - **Sezione 1 — ATTIVI**: split foto sinistra + lista attivi destra (`pd-row pd-row--photo-left`).
   - **Sezione 2 — MODO D'USO**: split testo sinistra + foto destra (`pd-row pd-row--photo-right`).
   - **Sezione 3 — FORMULA CLEAN + CERTIFICAZIONI + INCI**: split foto sinistra + tutto destra (Formula pills + certificazioni + INCI accordion).
   - **Prodotti correlati**: invariato.
   - **4 foto totali per prodotto** (hero + 3 detail), non più 7.
   - **CTA "Acquista su erboristica.com"** spostata nell'hero (sotto le specs) come link sobrio gold con underline animato, non bottone colorato.
   - **Eliminata sezione B2B** "Richiedi campioni / Scarica scheda tecnica" (era in fondo, ora non serve perché siamo in scheda consumer).
   - **`natural_pct`** (es. "98% origine") rimosso dalle visualizzazioni dirette — l'utente vuole solo il claim generico "Formula clean".

### File modificati in questa sessione

| File | Modifica |
|------|----------|
| `prodotto.html` | Ripristinato dal backup vecchio + Edit sezioni body (righe 783-872 sostituite con 3 sezioni `.pd-row` zig-zag) + CSS nuovo `.pd-row*` + CTA Acquista hero |
| `linee/linea.html` | `ctaHref` punta a `../prodotto.html?id=...` |
| `linee/everby.html` | 11 link riscritti |
| `linee/kaley.html` | 7 link riscritti |
| `prodotto.html.bak_old_layout` | Backup del prodotto.html copiato dal backup vecchio prima delle modifiche (puoi cancellarlo) |

### Ruoli foto definiti (4 per prodotto)

| Slot | Ruolo | Path JSON | Esempio |
|------|-------|-----------|---------|
| `images.hero` | Pack shot ambientato | `immagini/{linea}/{slug}/hero.webp` | Crema su gradient palette linea |
| `images.detail_1` | Ingrediente / texture macro | `immagini/{linea}/{slug}/det-01.webp` | Foglia, fiore, goccia siero |
| `images.detail_2` | Applicazione / gesto | `immagini/{linea}/{slug}/det-02.webp` | Mano che applica, modella |
| `images.detail_3` | Ambient still-life | `immagini/{linea}/{slug}/det-03.webp` | Flacone su pietra + props naturali |

Il `data.json` ha già i path predisposti per i 93 prodotti. Le immagini reali ancora non esistono — placeholder visibili nel sito.

---

## Strategia foto (DA FARE)

L'utente ha capito che le foto attuali del server **non sono coerenti tra loro** (mix di pack bianchi, editorial, modelle diverse, mockup). Soluzione decisa:

### Higgsfield "Ricette"

Strumento già implementato: `Desktop/_athena_gallery/ricette.html`. Permette di creare ricette tipo:
- **STILE / Reference**: foto da cui prendere sfondo / ambientazione / luce / mood
- **TARGET / Soggetto**: foto su cui applicare lo stile (selezione manuale OR "tutta la linea")
- **SCOPE**: hero linea / pack shot riprocessato / banner / ambient / texture / applicazione / ingrediente / og-image / homepage / brand-page
- **LINEA**: antieta, argan, cocco, mandorle, purysens, nutra, perliance, illumia, mineral-infusions, doppia-detersione, uomo, everby, kaley, sphea, ecc.
- **ISTRUZIONE testuale**: linguaggio naturale

L'utente compila ricette → esporta CSV → il file va passato alla nuova conversazione Claude.

### Workflow Higgsfield (DA IMPLEMENTARE nella nuova conversazione)

1. Ricevi CSV ricette (`athena_RICETTE_*.csv`).
2. Verifica MCP Higgsfield disponibile (probabilmente sotto `mcp__higgsfield__*` o simile).
3. Per ogni ricetta:
   - Carica foto reference su Higgsfield (style image).
   - Carica foto target (se è "linea_intera", espandi caricando tutti i pack della linea).
   - Costruisci prompt: instruction + palette/mood automatici della linea (vedi sezione "VISUAL LANGUAGE DAL CATALOGO" in `CLAUDE.md`).
   - Genera 4 varianti per ricetta.
4. Mostra le varianti in una nuova pagina della gallery dove l'utente sceglie.
5. Le foto scelte vanno salvate in `Desktop/erboristica-site/immagini/{linea}/{slug}/` con i nomi `hero.webp`, `det-01.webp`, ecc.

### Backup completo del server

L'utente ha tutto offline in `C:\Athena_Backup\` (26.7 GB, ~4.657 file):
- `FOTO PRODOTTI/` — 427 file
- `DIGITAL MARKETING/` — 3.314 file
- `ECOMMERCE/` — 98 file
- `ATHENAS_FOTO_TEMP/ORGANIZZATO/` — 818 file

---

## Strumenti collaterali costruiti (vedi `Desktop/_athena_inventory/`)

| File | A cosa serve |
|------|--------------|
| `_athena_gallery/index.html` | Gallery navigabile di tutte le 2.783 foto/video deduplicati + pre-selezione automatica USA |
| `_athena_gallery/stile.html` | Marca foto USA come "STILE REFERENCE" (bordo viola) → CSV |
| `_athena_gallery/ricette.html` | **Strumento chiave**: crea ricette Higgsfield con multi-selezione foto |
| `_athena_gallery/pages/*.html` | 52 pagine categoria con USA/FORSE/NO toggle |
| `athena_gallery_DA_CONDIVIDERE.zip` | 21 MB zip pronto per WeTransfer (gallery autosufficiente) |
| `BACKUP_ATHENAS_OFFLINE.bat` | Script robocopy per backup totale del server |

### File CSV già esportati dall'utente

| File | Path | Contiene |
|------|------|----------|
| Selezioni USA | `Desktop/Downloads/athena_selezioni_2026-05-26.csv` | 573 foto marcate USA dall'utente |

### Decisioni utente importanti

- **Niente Higgsfield "puro"**: l'utente preferisce il workflow basato su "ricette" (reference + target + istruzione) invece di prompt-only generation.
- **Le foto giocose** (es. Modella Siyan, alcune Pietro Athena's) NON vanno bene per il sito definitivo — sono incoerenti col tono premium.
- **Sphea**: l'unica linea senza pack shot reali, deve essere generata interamente con Higgsfield partendo dai mockup.

---

## Cosa rimane DA FARE

### Priorità ALTA
1. **Finire il redesign `prodotto.html`** — aggiornare il JS che popola `kiRows`, `pdUsoSteps`, `formulaPills`, `pdCerts2`, `pdInci` perché il layout HTML è cambiato (ma gli ID sono rimasti uguali, il JS dovrebbe funzionare già). Verificare nel browser.
2. **Aspettare CSV ricette** dall'utente (file `athena_RICETTE_*.csv` esportato da `ricette.html`).
3. **Generare foto Higgsfield in batch** quando arriva il CSV.

### Priorità MEDIA
4. **Tradurre il sito in EN** per le pagine prodotto (data.json ha già `name_en`, `subtitle_en` ecc. quasi vuoti).
5. **Foto OG** per ogni linea (11 file 1200×630) — da generare con Higgsfield.
6. **Sitemap.xml** aggiornare con tutte le 93 schede prodotto.

### Priorità BASSA
7. **Form contatti Brevo** (aspetta API key dal cliente).
8. **Iubenda credenziali** (aspetta dal cliente).
9. **Redirect 301** dai vecchi URL WordPress.

---

## Comandi utili per la nuova conversazione

### Avvia server locale
```powershell
cd "C:\Users\jagio\Desktop\erboristica-site"
python -m http.server 8089
```
Poi `http://localhost:8089/prodotto.html?id=antieta-contorno-occhi`

### Apri gallery selezioni
Doppio clic su `C:\Users\jagio\Desktop\_athena_gallery\index.html`

### Apri pagina ricette
Doppio clic su `C:\Users\jagio\Desktop\_athena_gallery\ricette.html`

### Path importanti
- Sito live: `C:\Users\jagio\Desktop\erboristica-site\`
- Backup vecchio sito (per layout reference): `C:\Users\jagio\Desktop\erboristica-site-backup-2026-05-06\`
- Gallery foto: `C:\Users\jagio\Desktop\_athena_gallery\`
- Backup foto server: `C:\Athena_Backup\` (26.7 GB offline)
- Script Python helper: `C:\Users\jagio\Desktop\_athena_inventory\`

---

# 🗺️ MAPPA — Se voglio cambiare X, dove tocco?

## Testi e dati aziendali

| Cosa voglio cambiare | File da aprire | Punto |
|----------------------|---------------|-------|
| **Capitale sociale** (oggi € 52.000) | `assets/app.js` | cerca `Cap. soc.` |
| **P.IVA / REA / Cod. Fiscale** | `assets/app.js` | cerca `P.IVA 01457020392` |
| **Indirizzo Pianoro** | `assets/app.js` | cerca `Via del Lavoro` |
| **Telefono / Fax / Email** | `assets/app.js` | cerca `0510925111` |
| **Link Instagram / Facebook / LinkedIn** | `assets/app.js` | cerca `footer__social` |
| **Schema.org info Google** (founders, geo) | `index.html` | cerca `application/ld+json` |
| **Voci del menu** (Azienda / Linee / Laboratorio / ecc.) | `assets/app.js` | cerca `navLinks` dentro `renderTopbar` |
| **Newsletter form (footer)** | `assets/app.js` | dentro `renderFooter` cerca `Newsletter` |
| **Banner cookie** (testo, categorie) | `assets/app.js` | cerca `buildBanner` |

## Contenuti delle pagine

| Cosa voglio cambiare | File da aprire | Punto |
|----------------------|---------------|-------|
| **Timeline storia azienda** (8 tappe 1969→2025) | `index.html` | cerca `tl-track` |
| **Hero home** (titolo + sottotitolo) | `index.html` | cerca `pg-hero` |
| **Frase Acqua di Parma / La Perla** | `terzisti.html` | cerca `maison italiane di prestigio` |
| **Certificazioni nel footer terzisti** | `terzisti.html` | cerca `tz-cert-pill` |
| **Lista clienti / settori** (chi rifornisce) | `terzisti.html` | cerca `Lavoriamo con brand` |
| **Schede prodotti Everby** (11 cards) | `linee/everby.html` | cerca `ev-grid` |
| **Profumi Kaley** (7 cards) | `linee/kaley.html` | cerca `kf-frag` |
| **Sieri Sphea** | `linee/sphea.html` | cerca le card |
| **10 linee L'Erboristica** | `linee/erboristica.html` | cerca line cards |
| **Dettagli prodotto Sphea** | `linee/prodotto-sphea.html` | cerca `sp-pearl` |
| **Privacy policy testo** | `privacy.html` | testo libero |
| **Cookie policy testo** | `cookie-policy.html` | testo libero |
| **Pagina 404** | `404.html` | testo libero |

## Link verso erboristica.com

| Cosa | File | Note |
|------|------|------|
| **URL prodotti** (singoli prodotti Erboristica/Everby/Kaley) | `assets/data.json` | campo `url` di ogni prodotto. Modifica qui, è la fonte di verità |
| **Slug categoria Erboristica** (fallback) | `linee/linea.html` | cerca `ctaHref` |

## SEO e meta tags

| Cosa voglio cambiare | Dove |
|----------------------|------|
| **Titolo Google (`<title>`)** di una pagina | Dentro la `<head>` della pagina specifica |
| **Descrizione Google** | Stessa pagina, `<meta name="description">` |
| **Foto anteprima social** (Open Graph) | `<meta property="og:image">` su ogni pagina (path da popolare) |
| **Foto OG fisiche** | `immagini/og/` (vedi README dentro la cartella) |
| **Sitemap (lista pagine indicizzate)** | `sitemap.xml` |
| **robots.txt** | `robots.txt` |

## Aspetto visuale

| Cosa voglio cambiare | File | Punto |
|----------------------|------|-------|
| **Colori del sito** (cream, gold, sage, forest) | `assets/tokens.css` | variabili `--cream` `--gold` etc. in `:root` |
| **Font (Fraunces / Cormorant / Inter)** | `assets/tokens.css` | `--display`, `--serif`, `--sans` |
| **Caricamento font Google** | ogni pagina HTML | `<link href="https://fonts.googleapis.com/...">` in `<head>` |
| **Hamburger menu mobile** | `assets/app.js` (logica) + `assets/tokens.css` (CSS) | cerca `topbar__burger` |
| **Animazione timeline azienda** | `index.html` | sezione `tl-pin-outer` |

## Form contatti (quando arriva API Brevo)

**File**: `contatti.html` — riga ~695
```js
const BREVO_ENDPOINT = '/api/contact'; // TODO: sostituire con URL reale
```

## Configurazione server (`.htaccess`)

**File**: `.htaccess` nella root
- Forza HTTPS, security headers, cache, compressione
- **Quando si avranno i redirect 301 dal vecchio sito**: aggiungere righe sotto la sezione "Force HTTPS"

---

# ⚠️ DECISIONI PRESE — NON RIFARE GLI STESSI ERRORI

## Cosa NON dire sul sito

| Da NON dire | Perché |
|-------------|--------|
| "Biologico certificato" / Bioagricert / COSMOS | Non più certificati oggi |
| Partnership USA / Export USA | Decisione comunicativa |
| "Mass market" / "GDO" / "Grande distribuzione" | Svaluta percezione premium |
| "Era gourmand" / Mojito / Biscotto / Piña Colada | Decisione comunicativa |
| Tricobio (brand storico 2018) | Non più attivo |

## Fatti chiave (per evitare errori futuri)

- **L'Erboristica nasce nel 2010** (NON 1969 — il 1969 è solo Athena's azienda)
- **Fondatori = Antonio Venturino + Luisa Sanguettoli** (Luisa è la nonna del committente)
- **Brand naming = Kaley** (no H)
- **Inglese = UK English** (non US: "colour" non "color")
- **Vegan da sempre** (no certificato bio attuale)

---

# 📅 SESSIONE Maggio 2026 — Deploy GitHub, Cleanup, Revisione UI

## 🌐 Hosting & Deploy — INFRASTRUTTURA ATTUALE
- Sito online su **Netlify**: https://creative-sunburst-9a3c92.netlify.app
- Repository GitHub: **github.com/JayThug-The-Coder/erboristica-site** (privato)
- **Deploy automatico**: ogni `git push` su `main` → Netlify ripubblica da solo. Niente più drag & drop.
- `netlify.toml` in root: charset UTF-8; cache CSS/JS `max-age=0, must-revalidate` (niente versioni vecchie in cache); cache lunga font/immagini; redirect `/index.html` → `/`
- Build command vuoto (sito statico)

## 🧹 Pulizia repository
- File non usati dal sito spostati nel backup **`Desktop/erboristica-site-utilizzo`** (copia completa) e rimossi dalla cartella sito: `uploads/`, PDF e `.docx` in root, video segnaposto 71MB
- `.gitignore`: ignora `uploads/`, `*.pdf`, `*.docx`, `*.zip`, `.claude/`, `scraps/`
- Cartella sito da ~200MB → ~54MB

## 🔒 Iubenda
- `privacy.html` e `cookie-policy.html`: contenuto sostituito con embed Iubenda (ID **85420717**)

## 📱 Fix mobile (post-deploy)
- Timeline `index.html`: meccanismo pin come desktop anche su mobile (scroll verticale → movimento orizzontale automatico); loop `requestAnimationFrame` per fluidità; niente blur su mobile
- Footer: `.footer__content` sempre in flusso normale (non `absolute`) → intestazioni colonne non più tagliate; layout centrato sotto 600px
- Menu hamburger: z-index alzati (topbar 201, menu 200)
- Ricerca: fix bug listener (`document.querySelectorAll` invece di `el.`), aggiunto `ATH_DATA_JSON` a `data.js`
- `linee.html`: pannelli testo + foto interlacciati su mobile (`display:contents` + `order`)
- `laboratorio.html`: atlante 2 colonne su mobile, accordion globo sempre espanso

## 🎨 Revisione UI (lista 20 modifiche utente)
- Catalogo: Sphea/Kaley/Everby in cima (sia linee sia "Sfoglia per brand")
- Pagine brand (sphea/kaley/everby/erboristica): **titolo testo → immagine logo** (`immagini/brand-*/logo.png`)
- Erboristica: banner linee con Skincare Innovation in cima; menu "Scopri per categoria" stile catalogo; effetto hover solo sul pulsante "Scopri"
- Contatti: orari telefono **8:00–17:00**; font consenso GDPR / "Aggiungi file" / pulsante invia uniformati (display + colore titoletti ink .55)
- Footer: rimossa voce "Area stampa"
- Sphea: CTA "Scopri il siero" oro tenue + linea animata; fix zigzag mobile
- (dettaglio completo nel git log)

## ⚠️ CORREZIONE nota i18n (SUPERA la vecchia nota in "CSS Architecture")
`applyLang()` in `app.js` ora controlla se il valore `data-it`/`data-en` contiene `<`:
- se contiene markup → usa `innerHTML` (HTML preservato)
- altrimenti → `textContent`
Quindi gli elementi con `data-it`/`data-en` **POSSONO** contenere `<a>`, `<strong>` ecc.

---

# 📅 SESSIONE 12 maggio 2026 — SEO + Infrastruttura + Mobile

## Aggiunto / creato
- [x] `index.html` come home (rinominato da `azienda.html`)
- [x] `404.html` branded
- [x] `cookie-policy.html` completa con GA4 + FB Pixel + Tag Manager
- [x] `sitemap.xml` (12 URL)
- [x] `robots.txt`
- [x] `.htaccess` Apache completo (HTTPS, security, gzip, cache)
- [x] `PROGRESS.md` aggiornato con mappa "cosa cambiare → dove"
- [x] `immagini/og/` cartella + README istruzioni foto Open Graph
- [x] Schema.org JSON-LD: Organization + LocalBusiness + Manufacturer + WebSite + WebPage sulla home
- [x] BreadcrumbList schema su 13 pagine interne
- [x] Hamburger menu mobile (drawer fullscreen) in `app.js`
- [x] Cookie banner GDPR self-hosted (3 categorie: tecnici / analytics / marketing)
- [x] Link Privacy / Cookie Policy / "Preferenze cookie" nel footer
- [x] Form contatti: honeypot anti-spam + checkbox GDPR + submit pronto per Brevo (con fallback mailto)
- [x] Frase partnership Acqua di Parma / La Perla in `terzisti.html`

## Modificato
- [x] Eliminate `brand.html`, `home.html`, vecchio `index.html` (obsolete)
- [x] Meta description + Open Graph + Twitter Cards su tutte le 15 pagine reali
- [x] Footer aggiornato: **capitale sociale € 52.000** + social URL veri (IG/FB/LinkedIn)
- [x] Rimossi GDO e certificazioni Bioagricert/COSMOS da `terzisti.html`
- [x] Fix mobile: footer 1-col sotto 560px, loghi brand più piccoli su `linee.html`, schede attivi Everby stackano

## Cleanup
- [x] Encoding rotto fixato in ~9 file (45 occorrenze: `â€"` → `—`, `Ã ` → `à`, ecc.)
- [x] 84 link interni verificati: 0 rotti

---

# 📋 ROADMAP COMPLETA — DA CHIEDERE, DA DECIDERE, OPZIONALI

## 1. COSA CHIEDERE — info necessarie da fonti esterne

### Da papà / tecnico Siteground
| # | Cosa serve | A chi | Perché |
|---|-----------|-------|--------|
| 1 | **API key Brevo** + URL endpoint backend per inviare email | Tecnico | Senza, il form contatti apre il client email locale (mailto) — non sempre funziona su mobile |
| 2 | **Indirizzo email destinatario** dei messaggi del form | Papà | Dove arrivano oggi le richieste? Vogliono cambiare? |
| 3 | **Indirizzi email separati** per categorie B2B | Papà | Rivenditori → un'email? Stampa → un'altra? Conto terzi → un'altra? |
| 4 | **Lista URL del vecchio sito** indicizzati su Google | Papà → Search Console | Per i redirect 301 (se non li fai, perdi la SEO) |
| 5 | **Credenziali Iubenda** (URL script) | Papà → account Iubenda | Per sostituire il banner cookie attuale |
| 6 | **Facebook Pixel ID** | Papà → Business Manager Meta | Solo se vogliono fare campagne Meta Ads. Il codice è già pronto |

### Da papà / legale
| # | Cosa | Perché |
|---|------|--------|
| 7 | **Conferma DPO** (Data Protection Officer) | Va indicato in privacy se ne hanno uno |
| 8 | **Testo ufficiale Privacy Policy** da Iubenda o consulente | Per sostituire la versione attuale (presa dal sito vecchio) |
| 9 | ~~Claim cosmetici~~ | ✅ Confermato |
| 10 | ~~Partnership Acqua di Parma / La Perla~~ | ✅ Confermato, inserito in `terzisti.html` |

### Da Athena's (foto + contenuti)
| # | Cosa | Quantità |
|---|------|----------|
| 11 | **11 foto Open Graph** (1200×630 px) per anteprime social | 1 per tipo di pagina |
| 12 | **Foto reali contenuto pagine** | 77 placeholder distribuiti su 16 pagine |
| 13 | **Foto del team / persone designate** in `contatti.html` | 3-4 (Commerciale IT, Export EU, ecc.) |
| 14 | **Logo Athena's PNG** ad alta risoluzione | 1 (600×200 px ca, sfondo trasparente) per schema.org |

---

## 2. COSA DECIDERE — scelte strategiche prima di implementare

| Decisione | Opzioni | Impatto |
|-----------|---------|---------|
| **Newsletter footer**: oggi è un placeholder che fa ✓ ma non iscrive niente | A) Collegare a lista Brevo B) Disabilitare finché non c'è strategia C) "Iscriviti per news prodotti" | Influenza la strategia marketing |
| **Lingue extra oltre IT/EN** | FR + DE per export EU? | Raddoppia il lavoro traduzione |
| **WhatsApp / live chat** | Pulsante "chatta con noi" su WhatsApp Business per B2B? | Conversion B2B +30-40% |
| **Mappa Google** in contatti | Embed interattivo (richiede consenso cookie) o screenshot statico? | Statico è veloce, embed è professionale |
| **Pagina "Lavora con noi"** | Volete ricevere CV via sito? | Va creata + gestita privacy CV |
| **Press kit scaricabile** | PDF con foto, logo, testi pronti per giornalisti | Utile area stampa |
| **Hosting finale** | Restare su Siteground o migrare (Netlify/Vercel)? | Migrazione = sito più veloce ma tecnico attuale non lo gestirebbe |

---

## 3. COSA SI PUÒ AGGIUNGERE — opzionali raccomandati

### Implementati ✅
- ✅ **B — Self-host Google Fonts** (privacy + velocità)
- ✅ **D — Eventi GA4 personalizzati** (7 eventi tracciati)
- ✅ **H — Performance ottimizzazioni** (preload, defer, lazy loading)

### Da fare quando ha senso

#### A — Google Tag Manager (GTM)
**Cosa**: Pannello visuale per gestire tutti i tag (GA, FB Pixel, LinkedIn Ads, ecc.) senza toccare il codice.
**Pro**: Autonomia marketing, 90+ tag pre-configurati, versioning, anteprima.
**Contro**: Curva apprendimento, ~30-50 KB peso extra.
**Quando sì**: se faranno più campagne pubblicitarie o hanno un marketing manager interno.
**Tempo**: 30-60 min.

#### C — Schema Product (rich snippets prodotti)
**Cosa**: Aggiunge dati strutturati ai prodotti → Google mostra stelle/prezzo/disponibilità nei risultati.
**Pro**: CTR +20-40%, ranking migliore, base per Google Shopping.
**Contro**: Servono dati prezzo/rating, manutenzione, Sphea oggi non è su erboristica.com.
**Quando sì**: quando i dati prodotto sono completi.
**Tempo**: 2-4 ore.

#### E — Sitemap immagini
**Cosa**: File XML che lista le foto del sito → Google le indicizza in Google Images.
**Pro**: Visibilità in tab "Immagini" di Google, traffico aggiuntivo.
**Contro**: Va popolata dopo le foto reali, serve alt text descrittivi.
**Quando sì**: dopo aver caricato le foto reali.
**Tempo**: 30 min.

#### F — Breadcrumb visivi
**Cosa**: Percorso "Home › Linee › Sphea" sopra al contenuto pagina.
**Pro**: UX migliore, riduce bounce, SEO.
**Contro**: 30-40 px extra ingombro verticale, ridondante con topbar.
**Quando sì**: opzionale (struttura sito già piatta).
**Tempo**: 1-2 ore.

#### G — Accessibilità WCAG 2.1 AA
**Cosa**: Sito utilizzabile da non-vedenti (screen reader), ipovedenti, daltonici, disabilità motorie.
**Pro**: Etico, SEO +, UX universale, reputazione.
**Contro**: 4-6 ore audit + fix, testing con screen reader, possibili compromessi design.
**Quando sì**: prima del go-live, raccomandato per brand etici come Athena's.
**Tempo**: 4-6 ore.

#### I — Search interno
**Cosa**: Barra ricerca che indicizza prodotti/pagine, dropdown con suggerimenti live.
**Pro**: UX B2B esperti, conversion, analytics su ricerche.
**Contro**: Serve servizio esterno (Algolia gratis fino a 10k searches/mese).
**Quando sì**: se catalogo cresce, utenti B2B esperti.
**Tempo**: 2-3 ore.

#### J — Dark mode automatico
**Cosa**: Sito si adatta automaticamente al tema scuro del device.
**Pro**: Percezione modernità, accessibilità.
**Contro**: 4-6 ore, dilutisce identità brand cream/gold, pochi lo usano davvero.
**Quando sì**: **NO** — la palette cream è caratterizzante di Athena's.
**Tempo**: 4-6 ore.

---

# 🚧 IN ATTESA (per andare online)

## Bloccante

| # | Cosa | Chi fornisce | Dove va inserito |
|---|------|--------------|------------------|
| 1 | **API key Brevo** + endpoint email destinatario | Tecnico Siteground | `contatti.html` riga ~695 → variabile `BREVO_ENDPOINT` |
| 2 | ~~Tracking ID Google Analytics~~ | ~~Account aziendale~~ | ✅ **Installato G-11CJ431D6Y** (12 maggio) |
| 3 | **Lista URL vecchio sito** | Search Console (papà ha accesso) | `.htaccess` → blocco redirect 301 |
| 4 | **Credenziali Iubenda** | Account aziendale Iubenda | Sostituirà banner cookie attuale |
| 5 | **11 foto Open Graph** (1200×630 JPG) | Da preparare | `immagini/og/` |

## Conferme ricevute (papà / utente)
- ✅ Claim cosmetici (es. "antietà") — confermati ok da utilizzare
- ✅ Partnership Acqua di Parma / La Perla — confermata comunicabile (paragrafo in `terzisti.html`)

## Non bloccante (può andare live senza)

| # | Cosa | Note |
|---|------|------|
| 1 | 77 foto reali pagine | Placeholder `<!-- SOSTITUIRE -->` distribuiti |
| 2 | Facebook Pixel ID | Per campagne Meta Ads future. Codice già pronto in `app.js` (riga ~215), basta decommentare `FB_PIXEL_ID` |
| 3 | Foto persone designate `contatti.html` | Commerciale IT, Export EU, ecc. |
| 4 | Mappa Google in contatti | Embed iframe o screenshot |
| 5 | Schema Product per Sphea | Quando sarà online su erboristica.com |

---

# 📊 GOOGLE ANALYTICS 4 — INSTALLATO

- **Measurement ID**: `G-11CJ431D6Y`
- **File**: `assets/app.js` (costante `GA_MEASUREMENT_ID` riga ~206)
- **Comportamento**:
  - GA **non** si carica al primo accesso (rispetto GDPR)
  - Si attiva **solo dopo** "Accetta tutti" o spunta "Analitici" nel banner
  - Si auto-attiva al refresh successivo se l'utente ha già accettato
  - Si riattiva subito anche se l'utente cambia preferenze in corsa
  - IP utente anonimizzato (`anonymize_ip: true`)
- **CSP aggiornata**: `.htaccess` autorizza `googletagmanager.com` + `google-analytics.com` + `connect.facebook.net`
- **Verifica nei dati**: andare su https://analytics.google.com → Rapporti in tempo reale dopo aver visitato il sito (i dati appaiono entro ~30 sec)

## Eventi GA4 personalizzati tracciati (`gaEvent()` in app.js)

Tutti gli eventi si attivano **solo se** l'utente ha accettato i cookie analitici.

| Evento GA4 | Quando si attiva | Parametri inviati |
|-----------|------------------|-------------------|
| `click_acquista` | Click su qualsiasi link a `erboristica.com` (CTA "Acquista") | `link_url`, `link_text`, `product_name`, `page` |
| `form_submit` | Invio form contatti | `form_id: 'contact'`, `category` (tab selezionato) |
| `click_contact` | Click su email/telefono nel sito | `type: 'email'/'phone'`, `value` |
| `click_social` | Click sui social del footer | `network: 'instagram'/'facebook'/'linkedin'`, `url` |
| `cookie_banner` | Click su un bottone del banner cookie | `action: 'accept'/'reject'/'prefs'/'save'` |
| `scroll_depth` | Scroll che attraversa 25%, 50%, 75%, 100% della pagina | `percent`, `page` |
| `lang_change` | Switch IT ↔ EN | `lang: 'it'/'en'` |
| `tab_switch_form` | Switch tra i tab del form contatti (Privato, Rivenditore, Internazionale, Conto Terzi, Stampa) | `tab_label`, `tab_value` |
| `funnel_step` | Visualizzazione di una pagina nel funnel di conversione | `step_num`, `step_name`, `brand`, opz. `line_id`, `product_id` |

### Funnel mappato (step automatici per page_view)
- **Step 1** (home): `/` o `/index.html`
- **Step 2** (overview brand/catalogo): `/linee.html`, `/catalogo.html`
- **Step 3** (brand hub o line detail): `/linee/erboristica.html`, `/linee/everby.html`, `/linee/kaley.html`, `/linee/sphea.html`, `/linee/linea.html?id=...`
- **Step 4** (product detail): `/linee/prodotto-sphea.html?id=...` — **TODO**: aggiungere step 4 per prodotti Everby/Kaley/Erboristica quando avranno pagine dedicate single-product
- **Step 5** (purchase intent): `click_acquista` event sopra

### Funnel events da aggiungere quando sezioni dedicate esisteranno
- [ ] Pagine singolo prodotto Everby → step 4 con `brand: 'everby'`
- [ ] Pagine singolo prodotto Kaley → step 4 con `brand: 'kaley'`
- [ ] Pagine singolo prodotto L'Erboristica → step 4 con `brand: 'erboristica'`
- [ ] `pdf_download` event quando esisteranno PDF (listini, press kit)
- [ ] `video_play/pause/complete` event quando esisteranno video promozionali
- [ ] `view_product_card` (Intersection Observer) quando le foto prodotti saranno reali

**Come vedere i dati in GA**: Configura → Eventi (custom events) — appaiono entro 24-48h.
**In tempo reale**: Rapporti → Tempo reale → vedi gli eventi che arrivano live.

---

# ⚡ PERFORMANCE — OTTIMIZZAZIONI APPLICATE

## Self-hosted Google Fonts ✅
- **36 file `.woff2`** in `assets/fonts/` (Fraunces, Cormorant Garamond, Inter) — pesi 200-700, latin + latin-ext
- **`assets/fonts.css`** con tutte le `@font-face` declarations + `font-display: swap`
- **Zero richieste a Google** da nessuna pagina (verificato: 0 chiamate a `googleapis.com`/`gstatic.com`)
- **Vantaggio privacy**: niente trasferimento dati a USA via font CDN, niente consenso cookie per i font
- **Vantaggio performance**: ~200-300ms più veloce, font cachati per 1 anno (vedi `.htaccess`)

## Preload font critical
- `<link rel="preload" href="...fraunces-200-normal-latin.woff2" as="font" crossorigin>` su tutte le 20 pagine
- Carica il font usato nei grandi titoli hero in parallelo all'HTML, senza attendere il CSS

## Defer JavaScript non-critical
- `data.js` e `lenis.min.js` ora hanno attributo `defer` → vengono caricati in parallelo all'HTML ma eseguiti dopo il rendering
- `app.js` rimane non-defer perché alcune pagine lo chiamano inline (`initAthenas(...)`)

## Lazy loading universale
- Tutte le `<img>` senza `loading=` esplicito → aggiunto `loading="lazy" decoding="async"`
- Le immagini sotto il fold caricano solo quando l'utente scrolla → caricamento iniziale più veloce
- **Foto hero (prima `<img>` di ogni pagina)**: invece settata su `loading="eager" fetchpriority="high"` per caricarsi subito (riguarda 7 pagine)
- **Fix SideNav (puntini laterali)**: al primo click su un puntino della SideNav, tutte le immagini `lazy` vengono convertite in `eager` istantaneamente → nessun ritardo quando l'utente salta tra sezioni distanti

## Risultato atteso su PageSpeed
- LCP < 2.5s (Largest Contentful Paint)
- CLS < 0.1 (Cumulative Layout Shift)
- Lighthouse Mobile: dovrebbe essere >85/100 (era ~60-70 prima)

## Test
- https://pagespeed.web.dev/ → inserisci URL del sito quando online
- DevTools → Lighthouse tab → Run audit Mobile + Desktop

---

# 🔧 COMANDI UTILI

## Aprire il sito in locale per testare
```bash
cd "C:/Users/jagio/Desktop/erboristica-site"
python -m http.server 8088
# poi vai su http://localhost:8088
```

## Resettare il banner cookie (per testarlo)
Apri Console del browser (F12) e scrivi:
```js
localStorage.removeItem('athenas.cookie-consent');
location.reload();
```

## Verificare la SEO di una pagina
- Schema.org: https://validator.schema.org/
- Google Rich Results: https://search.google.com/test/rich-results
- Anteprima Facebook: https://developers.facebook.com/tools/debug/
- Anteprima LinkedIn: https://www.linkedin.com/post-inspector/

## Accedere a Google Analytics
1. https://analytics.google.com → login Google aziendale
2. Menu Properties → seleziona Athena's
3. Admin (ingranaggio in basso a sinistra) → Property details → **Measurement ID** `G-XXXXXXXXXX`

---

---

# 📚 STORIA DELLE SESSIONI PRECEDENTI

### Completato in questa sessione (sessione UI topbar/footer/linee — Maggio 2026)
- [x] Topbar logo: font Cormorant Garamond (serif), weight 300, uppercase, letter-spacing 0.22em — niente mix-blend-mode
- [x] Rimosso punto dal topbar logo (`.topbar .dot { display:none }`)
- [x] Nav "Brand" → "Linee" in topbar (app.js, data.js)
- [x] `brand.html` rinominato → `linee.html`; cartella `brand/` → `linee/`; `brand.html` mantenuto come redirect
- [x] H1 linee.html: "Quattro linee, una sola casa"
- [x] Lead paragraph linee.html aggiornato con "Ogni linea soddisfa..."
- [x] `azienda.html` topbar: sempre `.solid` (crema) fin dall'inizio
- [x] Topbar hide-on-scroll-down / show-on-scroll-up globale (con threshold 60px)
- [x] Logo spostato a sinistra (grid `auto 1fr`, logo in `.topbar__left`)
- [x] `laboratorio.html` + `sostenibilita.html`: topbar con `.topbar--light` (testo bianco su hero scuro)
- [x] l'Erboristica: "L'" → "l'" in tutto il sito
- [x] `datastore.js`: path `/brand/` → `/linee/`
- [x] linee.html panels: rimossi numeri, nome brand come titolo grande top-left, scroll sync fixato
- [x] `.ep-panel__body` con `position: absolute; bottom: fixed` per spaziatura consistente
- [x] Footer: dati reali (tel, fax, email, indirizzo, P.IVA, REA)
- [x] Footer links: Cormorant Garamond weight 300
- [x] Footer watermark ATHENA'S: font-size = altezza footer * 0.9, letter-spacing per coprire larghezza

### Pending — ATHENA'S watermark
- [ ] Footer watermark: "va abbastanza bene la dimensione ma non è completo il nome" — lettera-spacing calc non mostra il nome completo. Verificare che `overflow:hidden` su `.footer` non clippi e che `big.scrollWidth` sia misurato correttamente dopo font-size

### Completato in questa sessione (sessione sidenav/lenis/azienda — Maggio 2026)
- [x] Lenis smooth scroll v1.1.13 integrato su tutti i 20 file HTML (`assets/vendor/lenis.min.js`, `initLenis()` in app.js, duration 1.05)
- [x] Lenis CSS corretto in tokens.css: `height:auto` + `scroll-behavior:auto !important` (rimosso `overflow:clip` che rompeva lo scroll)
- [x] `azienda.html`: rimossa carousel `.ve-stories`, aggiunta sezione `.az-bands` con 3 photo band parallax full-bleed (— 02 Territorio)
- [x] `azienda.html`: sezione "In numeri" → "Curiosità" con 4 nuove card editoriali (1969, 80%, 100%, 6)
- [x] `azienda.html`: sezione Pilastri sbloccata + rinominata "Le quattro partnership che ci tengono in piedi." — 4 portal-card (Università Ferrara, Bioagricert, OPIMM, Cooperativa argan)
- [x] `laboratorio.html`: filtri globo — archi oro presenti su tutti i filtri; tag pin nascosti in "tutti", visibili per filtro brand o hover
- [x] `laboratorio.html`: testo "Il processo che non scende a compromessi" non più tagliato (padding-bottom + line-height)
- [x] `laboratorio.html`: scroll reveal più graduale (`cubic-bezier(.16,1,.3,1)`, `translateY(30px)`), bidirezionale (riappare a salire)
- [x] SideNav verticale sticky: `initSideNav()` in app.js, CSS in tokens.css — dot dorati a destra, tooltip label a sinistra su hover, tracking scroll attivo, skip pagine corte/contatti/linee

### Completato in questa sessione (sessione globo laboratorio — Maggio 2026)
- [x] `privacy.html` creato — pagina GDPR completa, hero editorial con watermark Privacy
- [x] Footer: rimossi link Cookie e Credits, lasciato solo Privacy
- [x] Footer: tagline brand "Artigiani della cosmetica naturale dal 1969..." (font-size 17px)
- [x] Footer: newsletter description font-size 16px
- [x] `prodotto.html` topbar: forzata `.solid` come azienda.html
- [x] `laboratorio.html` globo interattivo con cobe v2.0.1:
  - Upgrade da cobe 0.6.3 → 2.0.1 (CSS Anchor Positioning + arcs)
  - 6 marker ingredienti (Argan, Monoï, Mandorle, Karité, Luminescine, Biopolimeri)
  - HQ Athena's Pianoro (44.35, 11.33) come marker dorato speciale
  - Archi che convergono da ogni ingrediente a Pianoro (arcColor oro)
  - Label con `position-anchor: --cobe-{id}` + `var(--cobe-visible-{id})`
  - Side configurabile per pin (top/bottom/left/right) per evitare sovrapposizioni
  - Drag con velocity tracking + inerzia + bounds theta ±0.4

### Completato in sessioni precedenti
- [x] `linee/everby.html` — rimosso blocco duplicato tendina routine, aggiornati 5 attivi brevettati in `ev-intro__actives` (Pumpcoll®, Argireline® Amplified, MAXI-LIP®, Capixyl®, Ectoin® natural) con dati dal documento "Ingredienti Brevettati"
- [x] `brand/sphea.html` — aggiornate tutte e 8 le righe accordion attivi con descrizioni corrette da documento. Testo meccanismo diviso in 2 paragrafi, font più grande (`clamp(15px,1.35vw,19px)`), stats grid grandi in gold, linea dorata separatrice. CSS: rimosse classi sp-num/sp-badge.
- [x] `brand/prodotto-sphea.html` — ACTIVES_LIB aggiornato: Ectoin (bitop AG, Halomonas elongata), Uplevity E-Lift (Tetrapeptide-1, microcorrente), Argireline Amplified (Hexapeptide-8, 2a gen), Actigym (Bacillus sp. Bermuda, NON Laminaria), Nocturshape (Fuente de Piedra, NON pepe nero)
- [x] `brand/prodotto-everby.html` — ACTIVES_LIB: aggiunte entries capixyl, pumpcoll, argireline-amplified, maxi-lip. ING_KEY_MAP aggiornato.
- [x] `brand/everby.html` — card prodotti: `<strong>` SOLO per ingredienti brevettati con ® (Pumpcoll®, Argireline Amplified®, MAXI-LIP®, Capixyl®, Luminescine®, Ectoin® natural). CSS ev-card__actives: base 9px uppercase, strong = Fraunces italic 14px rosa `#c878a0`, bordo rosa separatore sopra.
- [x] `brand.html` — dissolvenza scroll: rimosso translateY, `opacity .75s ease-in-out`, RAF throttle
- [x] `brand.html` — rimossi tutti i punti finali da h1, h2, tag, paragrafi (mantenuti i punti interni divisori di frase)
- [x] `assets/tokens.css` — topbar logo: `font-weight 400→300`, `.topbar .dot { display:none }` (punto rimosso solo dalla topbar, resta nel footer)

### Da fare — prossimi task

#### Pulizia pre-consegna tecnico (3 giu — segnalato, da fare dopo)
- [ ] Rimuovere i file di backup `*-OLD.*` creati durante le sostituzioni foto (es. `immagini/contatti/hero-OLD?`, `immagini/argan/hero-OLD.jpg`, `immagini/kaley/lifestyle-01-OLD.jpg`, `immagini/azienda/hero-laghetto-OLD.jpg`, `immagini/brand-erboristica/logo-OLD.png`, `immagini/purysens/.../hero-OLD.webp`, ecc.)
- [ ] Escludere dal deploy le cartelle sorgente pesanti (~2.3 GB): `immagini/_GALLERIA`, `immagini/higgsfield`, `immagini/_inbox`, e altre `_backup*` / `_orphan` / `_concept` / `_reambient`
- [ ] Verificare/eliminare le foto prodotto `.png` enormi non servite (il sito usa le `.webp`): es. `immagini/uomo/*/det-01.png` (6.7MB), `immagini/pearls/*/hero.png`, `immagini/mineral-infusions/*/hero.png`, `immagini/kaley/_ecommerce/*.png`

- [ ] Pagina `linee/erboristica.html` — da creare (analoga a everby.html e sphea.html)
- [ ] Pagina `linee/kaley.html` — da creare
- [ ] Pagine linee prodotto `catalogo/argan.html` ecc.
- [ ] Inserire foto/video reali (tutti i `<!-- SOSTITUIRE -->`)
- [ ] Valutare redesign `index.html` / `home.html`

---

## Decisioni Architetturali Prese

### SideNav
- `initSideNav(activeKey)` in app.js — si attiva automaticamente su pagine con ≥4 sezioni labelate
- Cerca `<section>` top-level (non nested); estrae label con priorità: `.sec-label .eyebrow` → `.lab-phase__n` → `[class*="eyebrow"]` → `h1/h2` (innerText, prima riga, max 28 chars)
- `clean()`: normalizza whitespace, strip prefix non-lettera, split su `·` e `/` per prendere solo la parte principale
- Tracking attivo: `scrollY + innerHeight * 0.5` come threshold, last section con top ≤ threshold = active
- Click dot: `window.lenis.scrollTo(el, {offset:-80})` oppure `scrollIntoView`
- Pagine escluse: contatti, index, linee, brand, privacy, catalogo, prodotto*, linea.html
- `data-page-mood` su body: `dark` per lab e sphea, `light` per resto — controlla colore base dot (gold su dark, ink su light)
- CSS: right:24px, top:50%, nascosto ≤960px

### Lenis smooth scroll
- v1.1.13 in `assets/vendor/lenis.min.js` (locale, zero CDN)
- CSS corretto: `html.lenis, html.lenis body { height: auto }` — NON usare `overflow: clip` (rompe window.scrollTo)
- duration: 1.05, wheelMultiplier: 1.1, smoothTouch: false
- Guard: skip ≤860px e `prefers-reduced-motion`
- `window.lenis` esposto globalmente per uso in sidenav e altri moduli

### Topbar behavior
- `.topbar--hidden { transform: translateY(-100%) }` — hide on scroll down (> 60px)
- `.topbar--light` — testo bianco (per hero scuri: laboratorio, sostenibilita)
- `.solid` — sfondo crema opaco (si attiva su scroll up, forzato su azienda e linee)
- Logo sempre sinistra, nav sempre destra

### Footer ATHENA'S watermark
- JS: `font-size = el.offsetHeight * 0.9`, poi `letter-spacing = (el.offsetWidth - big.scrollWidth) / chars`
- Problema aperto: il nome non appare completo — possibile che `scrollWidth` post-layout non sia misurato bene

### Rinomina brand → linee
- `brand.html` → `linee.html` (con redirect file brand.html per compatibilità)
- Cartella `brand/` → `linee/` (i file interni rimangono `linee/sphea.html` ecc.)
- `data.js`: chiave `nav_brands` → valore `'Linee'` / `'Lines'`
- `datastore.js`: path check `/linee/` (era `/brand/`)



### Ingredienti Brevettati — coerenza cross-page
Il documento "Ingredienti Brevettati® — Everby Beauty + Sphea by Athena's" è la **fonte unica di verità** per tutti i dati sugli attivi. Le stesse descrizioni, meccanismi e claim devono apparire uguali in:
- Pagina brand (tendine/sezioni intro)
- Pagina prodotto (ACTIVES_LIB in JS)

**Argireline® Amplified** è l'unico ingrediente condiviso tra Everby (Pump & Plump) e Sphea (Eyelift Perfector) — i dati devono essere identici in entrambe le pagine.

**Correzioni critiche applicate** (errori precedenti):
- Actigym® NON è "alga bruna Laminaria Digitata" → è EPS da Bacillus sp. acque profonde Bermuda (BIOINTEC)
- Nocturshape® NON è "pepe nero Piper Nigrum" → è EPS da microrganismo planctonico Laguna Fuente de Piedra (Malaga)
- Uplevity® in sphea NON è il vecchio dipeptide → è il nuovo E-Lift Tetrapeptide-1 (WO2018071640A1, microcorrente)
- Argireline® in sphea era Hexapeptide-3 → corretto in Hexapeptide-8

### CSS Architecture
- `assets/tokens.css` — tutti i token globali + stili topbar/footer iniettati da app.js
- `assets/app.js` — inietta topbar + footer via `initAthenas(pageKey)`, gestisce i18n con `data-it`/`data-en`
- **i18n (aggiornato)**: `applyLang()` usa `innerHTML` se il valore contiene `<`, altrimenti `textContent`. Gli elementi `data-it`/`data-en` **possono** contenere markup HTML (`<a>`, `<strong>`).

### Sphea accordion (sphea.html)
Struttura finale delle tendine:
1. `<p class="sp-active__mechanism">` — prosa originale (prima parte)
2. `<p class="sp-active__mechanism">` — seconda parte (stile più piccolo/sfumato via CSS `+` selector)
3. `<div class="sp-active__divider">` — linea oro separatrice
4. `<div class="sp-active__stats">` — griglia 4 colonne con numeri grandi in gold (Fraunces)

`max-height` del body espandibile: 900px (era 280px — aumentato per contenere il layout ricco).

### Everby card attivi (everby.html)
- CSS `.ev-card__actives`: 9px uppercase sans leggero, bordo rosa `rgba(200,120,160,.14)` sopra
- CSS `.ev-card__actives strong`: Fraunces italic 14px, `#c878a0` (rosa Everby), weight 300
- Regola: `<strong>` SOLO per ingredienti con ® brevettato. Gli altri in plain text.
- Cards senza brevettati: usano `data-it`/`data-en` (i18n funzionante)
- Cards con brevettati: NO `data-it`/`data-en` (markup HTML preservato)

### Brand page scroll (brand.html)
- Transizione panel: `opacity .75s ease-in-out` (rimosso translateY per dissolvenza pura)
- Throttle scroll: `requestAnimationFrame` per evitare flickering

---

## File Principali

| File | Descrizione |
|------|-------------|
| `assets/tokens.css` | Token globali + stili topbar/footer |
| `assets/app.js` | Logica condivisa: topbar, footer, scroll reveal, i18n |
| `assets/data.js` | Dati prodotti |
| `brand.html` | Portfolio brand con sticky scroll editorial |
| `brand/everby.html` | Pagina brand Everby (K-beauty Gen Z) |
| `brand/sphea.html` | Pagina brand Sphea (alta gamma, biopolimeri) |
| `brand/prodotto-everby.html` | Scheda prodotto Everby con accordion attivi |
| `brand/prodotto-sphea.html` | Scheda prodotto Sphea con accordion attivi |

---

## Bug Risolti

| Bug | Fix |
|-----|-----|
| Duplicato tendina routine in everby.html | Rimosso blocco orfano linee 1028-1157 (era rimasto da operazione move precedente) |
| Actigym descritto come "alga bruna Laminaria" | Corretto in EPS Bacillus sp. Bermuda (BIOINTEC) |
| Nocturshape descritto come "pepe nero Piper Nigrum" | Corretto in EPS Fuente de Piedra planctonico |
| Uplevity descritto come dipeptide COL1A1/COL3A1 | Corretto in Tetrapeptide-1 / microcorrente / MBNL1 |
| Argireline denominato Hexapeptide-3 | Corretto in Hexapeptide-8 |
| `data-it`/`data-en` su elementi con `<strong>` in everby cards | Rimossi da cards con brevettati, mantenuti su plain text cards |
| Punto nel logo topbar | `.topbar .dot { display:none }` in tokens.css |
| Logo topbar in grassetto | `font-weight: 400 → 300` in tokens.css |
