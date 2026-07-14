# AIV-976 — Official Job-Board APIs vs. Scraping for the `ai-job-search` Funnel

**Question.** For the `ai-job-search` job-application funnel, can OFFICIAL job-board APIs replace or augment fragile web scraping? This document evaluates 11 candidates against a target profile, on five dimensions each, citing primary sources (developer docs, pricing/terms pages, live API responses).

**Target profile** (used ONLY to judge coverage/volume — the ingestion mechanism must stay configurable):
- **Location:** remote / Italy
- **Roles:** Agentic AI / GenAI / Backend engineering, plus "Python Backend expert"

**Access date:** 2026-07-14. Pricing and terms drift; every fact below is as observed on this date.

**Scope note:** This is planning/research only. No integration code. USAJobs is included as a *pattern reference only* (US-gov, not for our target).

---

## Comparison table

| Candidate | API status | Coverage on target (AI/GenAI/Backend + Python, remote/Italy) | Commercial terms | Fields OK for fit + apply? | Cost |
|---|---|---|---|---|---|
| **Adzuna** | Public; free tier (personal/non-commercial). Commercial = 14-day trial then written consent / paid | Strong. 16 countries **incl. Italy (`it`)**; aggregator, high volume; keyword + location + category filters | Attribution ("Jobs by Adzuna" + link) required; commercial ongoing use needs written consent or paid plan | Partial — title, company, `redirect_url`, `created`, salary, location, category. **Description is a truncated snippet only** | Free tier: 25/min, 250/day, 2500/mo. Commercial paid ≈ £2,860+/mo (see caveat) |
| **Indeed** (Publisher / Job Sync) | **Publisher Search API deprecated/gone**; Job Sync + Sponsored APIs are **partner-only, posting-side only** | N/A for search — no public inventory query remains | Partner agreement + approval; posting only | No search fields for consumers | N/A (partner sales-led) |
| **Arbeitnow** | Public, free, open (no key) | **Germany-centric.** Has `remote` flag + tech tags but no Italy focus | "Free public API… please do not abuse. Linking back appreciated." Permissive | Yes — title, company, url, **full description**, remote, tags, location, created_at | Free |
| **Remotive** | Public free API; separate paid private API | 100% remote (matches "remote"), curated, moderate volume; software-dev category | Attribution **required** (link + mention); no reposting to other boards; no lead-gen. Commercial allowed w/ conditions | Yes — title, company, url, publication_date, **full HTML description**, category, location, salary | Free public; private/paid price not published |
| **RemoteOK** | Public JSON API, free, no key | 100% remote, tech-heavy (much Python/backend/AI); US-skewed but many worldwide-remote; ~100 latest per call | Attribution **required** (dofollow link + mention Remote OK) or access suspended | Yes — position, company, url, `apply_url`, date, **full HTML description**, tags, salary, location | Free |
| **We Work Remotely** (RSS) | Public RSS feeds (main + per-category), free | 100% remote; strong **Back-End / Full-Stack** categories, Python/cloud; moderate volume | No formal API ToS — standard RSS; commercial license is a grey area | Yes — title, link, pubDate, **full description**, region, country, category, type | Free |
| **Wellfound** (ex-AngelList) | **No public API.** Legacy AngelList API dead; internal GraphQL behind anti-bot | Good AI/startup roles but **not accessible officially** | N/A (partner B2B only, not self-serve) | N/A via official API | N/A |
| **Jooble** | Public REST API; free key via self-serve form | **Broad global aggregator incl. Italy**; large aggregated volume; keyword + location search | ToS on api/about; commercial partnerships exist; numeric limits not published | Partial — title, location, **snippet only**, salary, source, type, `link` (to source board), company, updated | Free key |
| **The Muse** | Public API v2; free, optional key | Curated employer partners; global but US-heavy, **thin Italy**; Software Engineer category | Must link back; no redistribution/sublicense; registration beyond testing. Commercial display OK, redistribution restricted | Yes — title, company, publication_date, **full contents**, levels, categories, locations, `landing_page` | Free (500/hr anon, 3600/hr registered) |
| **USAJobs** *(pattern only)* | Public, free API key by email, no approval | **US federal jobs ONLY** — not our target | Open gov data | Excellent — title, `PositionURI`, `ApplyURI`, org, date, full description, location | Free |
| **LinkedIn** | **Closed / partner-only**; posting APIs only, not job search; not accepting new partners | N/A — no public jobs-search API | Signed partner agreement, data restrictions | No search access | N/A |

---

## Per-candidate detail

### 1. Adzuna
1. **Public API?** Yes. Free tier for personal/research use; commercial use "permitted subject to a 14 day trial period… may not be used… to deliver any ongoing work or research… without written consent." Program: [developer.adzuna.com](https://developer.adzuna.com/) ; terms: [developer.adzuna.com/docs/terms_of_service](https://developer.adzuna.com/docs/terms_of_service).
2. **Coverage & volume.** 16 markets **including Italy (`it`)**, plus gb/us/de/fr/nl/ca/au/in/br/pl/za/ru/sg/mx/at ([supported countries](https://developer.adzuna.com/overview)). It is an aggregator, so volume is high and the `what`/`where`/`category` filters map well to "Python backend / AI, Italy or remote." Good target coverage.
3. **Terms.** Attribution required when displaying ads ("Jobs by Adzuna" 116×23px + hyperlink). The **14-day commercial trial** clause is the real constraint: an ongoing automated pipeline for a commercial org needs written consent or a paid plan ([ToS](https://developer.adzuna.com/docs/terms_of_service)). No explicit clause banning an /apply pipeline, but ongoing commercial data use is gated.
4. **Fields.** `title`, `company.display_name`, `redirect_url` (usable apply/landing link, redirects via Adzuna to source), `created`, `salary_min/max`, `location`, `contract_type`, `category`, `id`, lat/long. **Caveat: `description` is a snippet only** — "we currently only provide a snipped of the job description" ([search docs](https://developer.adzuna.com/docs/search)). Truncated description weakens deep fit-scoring.
5. **Cost.** Free-tier limits: **25 hits/min, 250/day, 1,000/week, 2,500/month** ([ToS](https://developer.adzuna.com/docs/terms_of_service)). Commercial pricing seen at ≈ **£2,860/mo (Website API)** and **£4,950/mo (Labour Market Intelligence API)** — but this figure is from a UK G-Cloud pricing document, **not** the developer portal, so treat as indicative, not confirmed-primary.

### 2. Indeed (Publisher program / Job Sync)
1. **Public API?** The **Publisher Job Search API is deprecated / gone**: `developer.indeed.com/docs/publisher-jobs/get-job` now 301-redirects to `partners.indeed.com` (observed 2026-07-14). The remaining APIs are partner-only: [Job Sync API guide](https://docs.indeed.com/job-sync-api/job-sync-api-guide) and the Sponsored Jobs API.
2. **Coverage & volume.** Not applicable for our funnel — there is no public endpoint to query Indeed's inventory.
3. **Terms.** [Job Sync API](https://docs.indeed.com/job-sync-api/job-sync-api-guide) is for employers/ATS to **create and manage their own postings** (create, upsert, expire, screener questions) via OAuth after becoming an approved partner. It explicitly does **not** let a third party read Indeed's broader inventory.
4. **Fields.** No consumer search fields.
5. **Cost.** Partner, sales-led; not self-serve. **Verdict: unusable for the search side of our funnel.**

### 3. Arbeitnow
1. **Public API?** Yes — free, open, no key. Endpoint `GET https://www.arbeitnow.com/api/job-board-api?page=N` (verified live; 100 jobs/page, updated hourly, ordered by `created_at`). Docs: [arbeitnow.com/blog/job-board-api](https://www.arbeitnow.com/blog/job-board-api).
2. **Coverage & volume.** **Germany-centric** ("Find Jobs in Germany", English-speaking roles in Germany). Has a `remote` boolean and tech tags, but no Italy focus and no remote-first curation. Region-skewed → weak for our target.
3. **Terms.** From the live `meta.terms`: *"This is a free public API for jobs, please do not abuse. I would appreciate linking back to the site. By using the API, you agree to the terms of service present on Arbeitnow.com."* Permissive; attribution requested not mandated.
4. **Fields.** `slug`, `company_name`, `title`, **full HTML `description`**, `remote`, `url`, `tags`, `job_types`, `location`, `created_at` (unix). Sufficient for fit + apply (link present).
5. **Cost.** Free.

### 4. Remotive
1. **Public API?** Yes — free public endpoint `GET https://remotive.com/api/remote-jobs`; a separate **paid private API** exists for commercial use. Docs redirect to [github.com/remotive-io/remote-jobs-api](https://github.com/remotive-io/remote-jobs-api).
2. **Coverage & volume.** 100% remote (matches the "remote" half of the target), curated, moderate volume; has a software-development category. No Italy-specific slice — location is `candidate_required_location` (worldwide/regions).
3. **Terms.** Attribution **required**: "link back to the URL found on Remotive AND mention Remotive as a source" or access is terminated. **Prohibits** resubmitting Remotive jobs to third-party boards (LinkedIn, Google Jobs, Jooble) and collecting signups/emails from listings. Commercial use allowed under these conditions. Jobs are shown with a 24h delay.
4. **Fields.** `id`, `url`, `title`, `company_name`, `company_logo`, `category`, `job_type`, `publication_date`, `candidate_required_location`, `salary`, **full HTML `description`**. Good for fit + apply.
5. **Cost.** Free public API; rate guidance: do not exceed **2 requests/min** (blocked), and Remotive recommends **≤4 calls/day** since data changes slowly. Private/paid API price **not published**.

### 5. RemoteOK
1. **Public API?** Yes — free JSON API, no key: `https://remoteok.com/api` (verified live; `WebFetch` gets 403 but a normal User-Agent via curl works). First array element is a legal notice; the rest are jobs.
2. **Coverage & volume.** 100% remote, **tech-heavy with strong Python/backend/AI presence**; skews US but many "worldwide remote." The feed returns ~100 latest jobs per call (moderate rolling volume).
3. **Terms.** From the live `legal` field: *"Please link back (with follow… without nofollow) to the URL on Remote OK and mention Remote OK as a source… If you do not we'll have to suspend API access."* Attribution **required**; logo use needs permission. No explicit ban on an /apply pipeline.
4. **Fields.** `position` (title), `company`, `url`, `apply_url`, `date`/`epoch`, **full HTML `description`**, `tags`, `salary_min/max`, `location`. Good for fit + apply — has a dedicated `apply_url`.
5. **Cost.** Free. No published numeric rate limit; be gentle.

### 6. We Work Remotely (RSS)
1. **Public API?** No JSON API, but public **RSS feeds**: main `https://weworkremotely.com/remote-jobs.rss` plus per-category feeds (e.g. Back-End Programming). `ttl` = 60 min. (verified live via WebFetch).
2. **Coverage & volume.** 100% remote; **strong programming categories** (Back-End, Front-End, Full-Stack) with Python/JS/cloud roles — good fit for the remote/backend slice. Region frequently "Anywhere in the World." Moderate volume; listings expire after ~30 days.
3. **Terms.** RSS is publicly served; there is **no formal API ToS / commercial license** published. Automated commercial consumption is a grey area — lower legal certainty than a documented API.
4. **Fields.** Per item: `title` (job + company), `link` (listing/apply URL), `pubDate`, **full HTML `description`**, `region`, `country`, `category`, `type`, `state`. Sufficient for fit + apply.
5. **Cost.** Free.

### 7. Wellfound (formerly AngelList Talent)
1. **Public API?** **No public API.** Legacy AngelList endpoints (`angel.co/api/2/jobs`) are dead/404; the web app's internal GraphQL is reachable only with a valid session + DataDome anti-bot cookies and returns 401/403 out of context. Partner B2B (Wellfound Reach) is not self-serve. ([apitracker.io/a/wellfound](https://apitracker.io/a/wellfound), [scrapfly.io Wellfound guide](https://scrapfly.io/blog/posts/how-to-scrape-wellfound-aka-angellist)).
2. **Coverage & volume.** Rich AI/startup/tech inventory (150K+ jobs) but **inaccessible via any official API**.
3. **Terms.** No self-serve developer terms; scraping fights active anti-bot.
4. **Fields.** N/A officially.
5. **Cost.** N/A. **Verdict: closed for our purposes.**

### 8. Jooble
1. **Public API?** Yes — REST API, `POST https://jooble.org/api/{key}`. Free API key via a self-serve registration form. Landing: [jooble.org/api/about](https://jooble.org/api/about) ; docs: [help.jooble.org REST API documentation](https://help.jooble.org/en/support/solutions/articles/60001448238-rest-api-documentation).
2. **Coverage & volume.** **Broad global aggregator** (crawls many boards) and **covers Italy** (localized `it.jooble.org`). Keyword + `location` + radius search fits "Python backend / AI, Italy or remote." Highest breadth of the free options for the Italy target.
3. **Terms.** ToS referenced on the api/about page; commercial partnership track exists. **Numeric rate limits and full ToS text are not published** — a gap to confirm before commercial reliance.
4. **Fields.** Response = `totalCount` + jobs with `title`, `location`, **`snippet` (description snippet only)**, `salary`, `source` (origin board), `type`, `link`, `company`, `updated`, `id`. The `link` points to the source board (an extra hop for /apply), and the description is a snippet.
5. **Cost.** Free key (self-serve).

### 9. The Muse
1. **Public API?** Yes — API v2, `GET https://www.themuse.com/api/public/jobs`. Free; API key optional and raises limits. Docs: [themuse.com/developers/api/v2](https://www.themuse.com/developers/api/v2) ; terms: [themuse.com/developers/api/v2/terms](https://www.themuse.com/developers/api/v2/terms).
2. **Coverage & volume.** Curated set of employer partners; global but **US-heavy with thin Italy coverage**; has a Software Engineer category and level/location filters. Moderate volume, curated → not high-throughput for Italy.
3. **Terms.** Must link back to themuse.com; **no sublicensing/redistribution** of API data; no reverse-engineering; no scraping of the site (API use is the sanctioned path); registration required beyond testing. Commercial *display* is OK but redistribution is restricted.
4. **Fields.** `name` (title), `company`, `publication_date`, **full `contents` (description)**, `levels`, `categories`, `locations`, `refs.landing_page` (apply/landing URL). Good for fit + apply.
5. **Cost.** Free: **500 requests/hour** unregistered, **3,600/hour** registered.

### 10. USAJobs — PATTERN REFERENCE ONLY (not for our target)
1. **Public API?** Yes — `https://data.usajobs.gov/api/search`; **free API key by email registration, no approval**, User-Agent header required. [developer.usajobs.gov/api-reference](https://developer.usajobs.gov/api-reference/).
2. **Coverage & volume.** **US federal government jobs only** — not relevant to remote/Italy. Included purely as a model of a clean, free, well-documented government API.
3. **Terms.** Open government data; rate-limited per User-Agent (exact numeric limit could not be confirmed — page timed out on 2026-07-14; [rate-limiting guide](https://developer.usajobs.gov/guides/rate-limiting)). ~10,000 result cap per query.
4. **Fields.** Exemplary: `PositionTitle`, `PositionURI`, `ApplyURI[]`, `OrganizationName`, `PublicationStartDate`, full description in `UserArea`, `PositionLocation`. This is the "gold standard" field set for a fit + /apply flow.
5. **Cost.** Free.

### 11. LinkedIn (official API)
1. **Public API?** **Closed / partner-only, and posting-side only.** LinkedIn offers **no public jobs-search API**. The Job Posting API lets approved ATS/distributors *post* jobs on behalf of customers — it is not a search/query interface — and LinkedIn "is currently not accepting new partnerships" (directs applicants to Apply Connect). Confirmed from LinkedIn's own docs: [Job Posting API Overview (Microsoft Learn / LinkedIn Talent)](https://learn.microsoft.com/en-us/linkedin/talent/job-postings/api/overview) and [developer.linkedin.com Talent product](https://developer.linkedin.com/product-catalog/talent).
2. **Coverage & volume.** N/A — no inventory query for third parties.
3. **Terms.** Signed partner agreement with data restrictions; approval required; distribution partners cannot get open-ended access to LinkedIn's search index.
4. **Fields.** No search fields exposed.
5. **Cost.** N/A. **Verdict: confirmed closed/partner-only for jobs; unusable for our funnel.**

---

## SHORTLIST — most promising for OUR target

1. **Jooble** — *Why:* the only free, self-serve API with **broad global aggregation that explicitly covers Italy**, so it best matches "remote / Italy + Python/AI/backend" for volume. *Cost/terms:* **free** self-serve key; ToS on api/about, commercial partnership track exists. *Watch-outs:* description is a **snippet only**, `link` points to the source board (extra hop to apply), and numeric rate limits / full ToS are not published — confirm before commercial scale.

2. **Remotive** (with **RemoteOK** as a close sibling) — *Why:* best clean coverage of the **remote tech slice** (Python/backend/AI) with **full HTML descriptions and direct apply links**, ideal for fit-scoring and /apply. *Cost/terms:* **free**; attribution required (link + mention); Remotive caps calls (~≤4/day recommended, hard block >2/min) and bans reposting to other boards; RemoteOK requires a dofollow backlink. Both are remote-only with no Italy-specific filter and moderate volume.

3. **Adzuna** — *Why:* real **Italy market** support with structured fields (salary, category, `redirect_url`) and high aggregated volume; strong for the Italy half of the target. *Cost/terms:* **free** tier (250/day, 2,500/mo) for non-commercial; **commercial ongoing use needs written consent or a paid plan** (indicatively ~£2,860+/mo). *Watch-outs:* description is **truncated**, and the commercial-licensing gate is the main blocker for a production pipeline.

### Weak / unsuitable for our target
- **Indeed** — public Publisher search API **deprecated**; remaining APIs are **partner-only and posting-side only**. No inventory query.
- **LinkedIn** — **closed/partner-only**, posting not search; not accepting new partners.
- **Wellfound** — **no public API**; internal GraphQL behind anti-bot; legacy AngelList API dead.
- **Arbeitnow** — **Germany-centric**; useful only if we later target DE.
- **The Muse** — **curated, US-heavy, thin Italy**, and redistribution is restricted; low throughput for our target.
- **We Work Remotely** — good remote/backend content but **RSS-only with no formal commercial license** (legal grey area).
- **USAJobs** — **US-federal only**; included as a design pattern, not a source for us.

---

## Closing note — framing vs. scraping alternatives

For the later decision, weigh this official-API shortlist against **(a) BrightData scraping** and **(b) a free in-repo scraping path**:

- **What official APIs GAIN:** legality and stability. Jooble/Remotive/RemoteOK/Adzuna give documented endpoints, stable JSON schemas, and explicit (if attribution-bound) permission — no anti-bot cat-and-mouse, no ToS-violation exposure, predictable maintenance. Costs are low and mostly known (three of the four have a free tier).
- **What they GIVE UP:** coverage breadth and depth. Collectively the shortlist reaches a fraction of the market that scraping LinkedIn/Indeed/Wellfound would — precisely the highest-volume boards are **closed** (LinkedIn, Indeed public search) or **anti-bot-walled** (Wellfound). Several APIs also return **truncated descriptions** (Adzuna, Jooble snippets), which limits fit-scoring, and the free remote boards are **remote-only with no Italy filter** and modest volume.
- **Practical framing:** the official APIs are the **legal, stable backbone** for the Italy + remote target (Jooble for breadth/Italy, Adzuna for structured Italy data, Remotive/RemoteOK for full-description remote tech). **BrightData scraping** becomes the argument specifically for the closed high-value boards (LinkedIn, Indeed, Wellfound) where no API exists — trading legal/operational risk for coverage. A **free in-repo scraper** is the lowest-cost but highest-fragility path, best reserved for boards with no API and light anti-bot (e.g. WeWorkRemotely-style RSS/HTML), and would need its own ToS review per site.

---

## Facts NOT fully verifiable from primary sources (flag for follow-up)
- **Adzuna commercial pricing** (£2,860 / £4,950 per month): from a UK G-Cloud pricing PDF / secondary sources, **not** the developer portal — confirm with Adzuna sales.
- **Jooble** numeric rate limits and full ToS text: not published on primary pages; only the endpoint/fields and free-key flow were confirmed.
- **USAJobs** exact numeric rate limit: rate-limiting doc page timed out on 2026-07-14; confirmed free/no-approval and per-User-Agent limiting only.
- **Remotive** private/paid API pricing: not published.
