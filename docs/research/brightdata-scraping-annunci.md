# BrightData per il data-sourcing annunci — valutazione

**Ticket**: [AIV-975 — Valutare BrightData per lo scraping annunci](https://linear.app/aivolve/issue/AIV-975)
**Mappa**: [AIV-974 — Data-sourcing annunci per ai-job-search](https://linear.app/aivolve/issue/AIV-974)
**Data**: 2026-07-14
**Fonti**: pagine ufficiali BrightData (prodotti + pricing) + guide di terze parti verificate a mid-2026. Link in fondo.

---

## TL;DR — raccomandazione

**Fit: SÌ**, ma non con il prodotto che il nome "BrightData" evoca di solito (dataset a pagamento / big data). Il prodotto giusto per il nostro caso è la **LinkedIn Jobs Scraper API** (uno degli "scraper dedicati" di BrightData), che:

- risolve **esattamente** il buco della Fase 3 (annunci stale / 403 anti-scraping): scoperta annunci *on-demand* per keyword + location, con rendering server-side gestito da loro, e ritorno **fresco e strutturato**;
- ha un **free tier di 5.000 record/mese senza carta di credito** — e il nostro target è una nicchia strettissima (remote/Italia, Agentic AI/GenAI/Backend + Python Backend), realisticamente **decine** di annunci utili/mese. **Rientriamo nel gratuito.**

Oltre il free tier: **$0.75 / 1.000 record**. Ordine di grandezza concreto: anche ipotizzando 5–10K record grezzi scaricati/mese (molto più di quanto serva), siamo a **~€0–7/mese**. Il vincolo costo della mappa è di fatto un non-problema con questo prodotto.

**Da NON scegliere** per il nostro caso: il **dataset LinkedIn Jobs pre-costruito** ($250 minimo d'ordine, 63,5M record, refresh mensile — forma sbagliata, batch/storico) e la **Jobs Data API / data feed** (tier da 100K/500K/1M record — overkill ed economicamente fuori scala per una nicchia).

Questo chiude la domanda "BrightData è praticabile e a che costo?" con un **sì netto e quasi gratuito**. Il confronto con le altre fonti (API ufficiali → AIV-976, path gratuito già nel repo → AIV-977, browser headless → AIV-978) resta al ticket di decisione [AIV-979](https://linear.app/aivolve/issue/AIV-979).

---

## Prodotti BrightData rilevanti per gli annunci

BrightData offre più prodotti che toccano il nostro caso. In ordine di fit decrescente:

### 1. LinkedIn Jobs Scraper API ✅ (raccomandato)
Scraper dedicato agli annunci LinkedIn, **on-demand**.

- **Come si usa**: "Discover new jobs by keyword" oppure "discover jobs by company URL". Tre modalità: API (trigger REST → `snapshot_id` → recupero risultati), no-code dal control panel, o managed.
- **Campi restituiti**: URL, job posting id, job title, company name, company id, job location, job summary, job seniority level, apply link, posted date, «and more».
- **Freschezza**: raccoglie al momento della richiesta → annunci **aperti/attuali**, non cache stale (il difetto della Fase 3).
- **Costo**: **5.000 record/mese gratis, senza carta**; poi **$0.75 / 1.000 record**.
- **Target/remote/Italia**: la pagina prodotto non documenta esplicitamente i filtri remote/paese, ma il discovery è per keyword + location e il modello dati LinkedIn ha `job_location` e `workplace type` → il filtro remote/Italia si fa a valle sui campi, oppure via query di location. **Da confermare in fase di integrazione** con la doc API / sample.

### 2. Jobs Data API (data feed multi-fonte)
Aggregatore filtrabile su **200M+ annunci** da LinkedIn (50M+), Indeed, Glassdoor e altri.

- **Filtri ricchi**: 100+ campi con operatori (job title *includes*, location multipla, `posted_date >=` per la freschezza, employment type, seniority, skills, salary), logica AND/OR.
- **Delivery**: filtro asincrono → snapshot entro ~5 min → `snapshot_id`; consegna via API response, Webhook, S3, Snowflake, Azure o download. Formati JSON/CSV/Parquet. Aggiornato quotidianamente dalle fonti.
- **Costo**: pay-per-record a tier grandi (100K / 500K / 1M / 5M / 20M+). **Overkill** per la nostra nicchia: paghiamo volumi enormi per estrarre poche decine di annunci utili.
- **Quando avrebbe senso**: solo se decidessimo di aggregare **più job board** (non solo LinkedIn) in un colpo. Non è il nostro caso oggi.

### 3. Dataset LinkedIn Jobs pre-costruito ❌
Snapshot storico di **63,5M+ record**, già pulito/deduplicato.

- **Costo**: **minimo d'ordine $250**, ~$0.0025/record; sconti per refresh (biannual 25%, quarterly 50%, monthly 80%). Formati JSON/NDJSON/CSV/Parquet, sample su richiesta.
- **Perché no**: forma sbagliata (batch/storico worldwide), $250 minimo per dati in gran parte inutili alla nostra nicchia. Il subset "by industries and countries" non scende al livello di freschezza/ruolo che ci serve.

### 4. Web Unlocker (infrastruttura, fallback)
Sblocca **qualunque URL** aggirando anti-bot (risolverebbe i 403 su We Work Remotely / Wellfound della Fase 3), ma **ritorna HTML grezzo**: il parsing dei campi annuncio resta a noi.

- **Costo**: PAYG da **$1.5/1.000 richieste riuscite** (paghi solo i successi), fino a $1/1K su piani impegnati ($1.999/mese).
- **Ruolo**: non job-strutturato. Utile solo come *plumbing* dietro uno scraper nostro, se volessimo scrivere noi il parsing.

### 5. SERP API (infrastruttura, fallback)
Risultati Google come dati strutturati (~$1.5/1.000 query). Sostituirebbe WebSearch, ma punta comunque a pagine annuncio che poi vanno fetchate/parsate. Non job-strutturato.

---

## Copertura vs. target

- **Fonte principale (LinkedIn)**: 50M+ annunci nella scraper API; è dove stanno i ruoli AI/GenAI/Backend. Buona copertura teorica del nostro target.
- **Campi**: sufficienti per il funnel `/apply` — titolo, azienda, location, link candidatura, data, summary/descrizione, seniority. ✔
- **Freschezza**: on-demand → annunci realmente aperti (il punto dolente della Fase 3 è risolto alla radice).
- **Remote/Italia**: filtrabile a valle sui campi location/workplace; da validare con un sample reale in integrazione.

## Costi — ordine di grandezza concreto

| Scenario (mensile) | Prodotto | Costo |
|---|---|---|
| Nicchia reale (decine di annunci utili) | Scraper API, entro 5K record grezzi | **€0 (free tier)** |
| Uso generoso (~10K record grezzi) | Scraper API oltre free tier | **~$7.5/mese** |
| Dataset pre-costruito una tantum | LinkedIn Jobs dataset | **$250 minimo** ❌ |
| Aggregazione multi-board | Jobs Data API | tier 100K+ record ❌ |

**Free trial/credito**: sì — scraper API con 5.000 record/mese gratuiti e nessuna carta richiesta.

## Terms / legalità

- BrightData dichiara raccolta "ethically sourced" e conformità GDPR/CCPA; si assume il rischio anti-bot lato loro (è il loro core business).
- Resta la **ToS dei singoli job board** (LinkedIn vieta lo scraping automatizzato nei propri termini): il rischio ToS non sparisce, ma si sposta su BrightData come intermediario. Per uso personale/basso volume (il nostro caso) è il compromesso tipico. Da tenere presente per un eventuale uso su scala/commerciale.
- Nota contrasto con lo skill `linkedin-search` già nel repo, che avverte esplicitamente "Personal use only" sugli endpoint pubblici LinkedIn.

## Integrazione nel fork (stile `.agents/skills/*/cli`)

Fit **buono** con il pattern del repo:

- Gli scraper esistenti (`linkedin-search`, `jobbank-search`, …) sono CLI `bun`/TypeScript zero-dependency che colpiscono endpoint pubblici. Una `brightdata-jobs-search` seguirebbe lo stesso pattern: CLI `bun` che chiama la REST API BrightData (trigger → poll `snapshot_id` → normalizza i campi allo stesso schema degli altri scraper), con la **API key in una env var** (`BRIGHTDATA_API_KEY`).
- Differenza chiave rispetto agli scraper attuali: **serve una API key** (quindi un ticket di provisioning quando/se BrightData viene scelto) e il flusso è **asincrono** (trigger + snapshot), non una singola GET.
- Il resto del funnel (`/job-scraper` → dedup su `seen_jobs.json` → fit → `/apply`) resta invariato: cambia solo la sorgente dietro lo skill.

---

## Fonti

- [LinkedIn Jobs Scraper API](https://brightdata.com/products/web-scraper/linkedin/jobs)
- [Jobs Data API](https://brightdata.com/products/data-feeds/jobs-data-api)
- [LinkedIn Jobs Dataset](https://brightdata.com/products/datasets/linkedin/jobs)
- [Dataset Marketplace Pricing](https://brightdata.com/pricing/datasets)
- [Web Unlocker Pricing](https://brightdata.com/pricing/web-unlocker) · [SERP API Pricing](https://brightdata.com/pricing/serp)
- [Top Job Posting Data Providers 2026 (blog BrightData)](https://brightdata.com/blog/web-data/best-job-posting-data-providers)
- Pricing di terze parti verificati (mid-2026): use-apify.com, costbench.com
