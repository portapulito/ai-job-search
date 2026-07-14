# AIV-978 — Headless-browser scraping for `ai-job-search`: feasibility, cost, effort

**Status:** Research complete · **Date:** 2026-07-14 · **Feeds:** go/no-go decision AIV-979
**Author:** research agent · **Scope:** one of four candidate approaches (see Recommendation for the sibling options)

> **Question.** Can a real headless browser (self-hosted Playwright/Puppeteer, or a managed
> headless-browser / scraping service) fetch and *verify* job listings for the `/job-scraper`
> skill — fixing the concrete failure where WebSearch + WebFetch confirmed **0 of 20** listings
> (LinkedIn index stale/dead; We Work Remotely and Wellfound returned **HTTP 403**; RemoteOK empty)?

---

## TL;DR

A headless browser **would materially help two of the three failure modes but not the third**, and it
comes at a real cost in install weight, maintenance, and — if you want reliability — money.

- **We Work Remotely:** likely fixable, and possibly *without* a full browser. WWR is Cloudflare-fronted
  but light: from a residential IP it returns **HTTP 200** to a plain `curl` with a browser User-Agent
  (verified below). The WebFetch 403 you saw is best explained by **datacenter-IP reputation**, not JS
  rendering. WWR also publishes an official API and its ToS **explicitly forbids scraping**.
- **Wellfound:** hard. Cloudflare + (reported) DataDome. It returns **HTTP 403 even to a real browser
  User-Agent from a residential IP** (verified below), so it demands genuine JS-challenge execution and
  clean IPs. A headless browser is *necessary but not sufficient* here.
- **LinkedIn:** a browser does **not** fix your root problem. Your failure was **staleness of Google's
  index**, not rendering. Public logged-out job pages are increasingly auth-walled, and LinkedIn's ToS
  and litigation posture are the most hostile of the three. Your existing `jobs-guest` CLI is a better
  bet than a browser here.

**Verdict: partially viable, and not worth building self-hosted.** For a low-volume personal tool the
honest options are (a) keep the free `fetch` CLIs + add WWR's official API/RSS, or (b) rent a managed
scraping browser only for the genuinely hard target (Wellfound), at roughly **€5–30/month**. Self-hosting
stealth Playwright is a **~4–8 dev-day build plus recurring multi-day maintenance every few months** —
disproportionate for one user checking a few hundred listings a month.

---

## 0. What I actually verified (live, 2026-07-14)

I sent real HTTP requests from this machine (a **residential IP**) with a desktop-Chrome User-Agent:

| Target | Status | `server` header | Notes |
|---|---|---|---|
| `weworkremotely.com/remote-jobs` | **200** | `cloudflare` | Cloudflare in front but served the page; Heroku origin (`nel: heroku-nel`). |
| `wellfound.com/jobs` and `/role/r/software-engineer` | **403** | `cloudflare` | Blocked outright even with a browser UA from a residential IP. |
| `www.linkedin.com/jobs` | **200** | `cloudflare` | Sets `__cf_bm` bot-management cookie; Cloudflare-fronted. |

**The single most important finding:** the WWR/Wellfound difference is not "JS vs no-JS." WWR served me
a 200 with no JS at all; Wellfound refused me *with* a perfect browser UA. So for WWR the likely fix is a
**clean IP**, and for Wellfound the fix is a **full JS-challenge-solving browser on a clean IP**. WebFetch
runs from Anthropic datacenter IPs, which is why it got 403s that my residential `curl` did not.

Everything below builds on primary sources cited inline.

---

## 1. Does a headless browser bypass the blocks?

### The 2026 detection landscape (what defeats headless browsers today)

Anti-bot vendors moved years ago from IP/User-Agent filtering to layered, low-level fingerprinting.
Independent 2026 write-ups describe the stack consistently:

- **TLS / JA3 / JA4 fingerprinting.** Cloudflare checks that your TLS handshake signature matches the
  browser your User-Agent claims; an unpatched Linux Playwright build spoofing Chrome is flagged instantly
  ([nerdbot, Apr 2026](https://nerdbot.com/2026/04/28/bypass-cloudflare-turnstile-in-2026-headless-browser-scaling-and-deep-dive-into-native-chromium-patching/); [AlterLab, 2026](https://alterlab.io/blog/playwright-bot-detection-what-actually-works-in-2026)).
- **IP reputation / datacenter blocks.** All major clouds (AWS, GCP, DigitalOcean, Hetzner, OVH) are
  pre-flagged regardless of fingerprint — the reason your datacenter-origin WebFetch failed where my
  residential `curl` passed ([nerdbot, Apr 2026](https://nerdbot.com/2026/04/28/bypass-cloudflare-turnstile-in-2026-headless-browser-scaling-and-deep-dive-into-native-chromium-patching/)).
- **Browser fingerprinting** (`navigator.webdriver`, canvas/WebGL, headless-shell tells) and **behavioral
  ML** (mouse/scroll cadence) ([AlterLab, 2026](https://alterlab.io/blog/playwright-bot-detection-what-actually-works-in-2026)).
- **Active challenges:** Cloudflare **Turnstile**, hCaptcha/reCAPTCHA, and DataDome interstitials.

Tooling reality in 2026:

- **`playwright-extra` + `puppeteer-extra-plugin-stealth`** — the plugin your team would reach for first —
  **has had no meaningful update since March 2023** and is considered ineffective against current
  Cloudflare/Akamai/DataDome; it only defeats basic/outdated detection
  ([scrapewise, 2026](https://scrapewise.ai/blogs/playwright-stealth-2026); [AlterLab, 2026](https://alterlab.io/blog/playwright-bot-detection-what-actually-works-in-2026)).
- **Patchright** and **Camoufox** patch the browser at the C++/binary level (before the page context),
  and are reported to pass standard headless-detection tests where JS-injection stealth fails
  ([nerdbot, Apr 2026](https://nerdbot.com/2026/04/28/bypass-cloudflare-turnstile-in-2026-headless-browser-scaling-and-deep-dive-into-native-chromium-patching/); [dev.to, 2026](https://dev.to/arsonxdev/i-tried-every-headless-browser-to-solve-cloudflare-turnstile-only-one-worked-1j20)).
- Even the best combination is probabilistic: one vendor's internal May-2026 testing reports **~95–97%
  pass on standard Cloudflare but only ~75–78% on Cloudflare Enterprise**, and only when combining a
  patched browser **+ residential IP + human-paced input** ([scrapewise, 2026](https://scrapewise.ai/blogs/playwright-stealth-2026)).
  Treat these as vendor-marketing figures, but the *shape* — "loads the page ≠ reliably at volume" — is
  consistent across sources.

**Key distinction for the decision:** "the browser renders the page once" is easy; "it does so reliably,
at volume, without eventually being blocked" is the hard, decaying part.

### Per-site assessment for your three targets

**We Work Remotely — Cloudflare, light.** `server: cloudflare` confirmed, but it served a 200 to a plain
residential request (§0). A headless browser would work; more importantly it may be **unnecessary** —
the block was almost certainly IP reputation. WWR also exposes an **official API** with published terms
([WWR API Terms & Guidelines](https://weworkremotely.com/api-terms-and-guidelines)) and historically an
RSS feed, either of which is a cleaner, ToS-compatible path than a browser.

**Wellfound — Cloudflare + (reported) DataDome, hard.** Confirmed 403 to a real browser UA from a
residential IP (§0). Scrapfly reports Wellfound "is notorious for blocking all web scrapers" using
"Cloudflare + DataDome" ([Scrapfly, 2026](https://scrapfly.io/blog/posts/how-to-scrape-wellfound-aka-angellist) — secondary source, flag as such). This is the one target that genuinely
*requires* a JS-challenge-solving browser, and realistically also residential proxies. A vanilla
self-hosted Playwright on a datacenter IP will not reliably clear it.

**LinkedIn — Cloudflare-fronted, auth-walled, litigious; and a browser doesn't fix your bug.** Your Fase-3
failure on LinkedIn was **stale Google index entries** (expired posts, 404s, `expired_jd_redirect`), not a
render failure. A headless browser hitting the same stale URLs returns the same expired pages. What *does*
help — hitting `linkedin.com/jobs-guest/...` live — is exactly what your existing zero-dependency CLI
already does (`.agents/skills/linkedin-search/cli`). LinkedIn increasingly auth-walls public job detail and
its User Agreement flatly prohibits scraping (§5). A browser adds cost and legal exposure without solving
staleness.

---

## 2. Runtime & integration fit

Your established pattern (verified in-repo): a small, **zero-runtime-dependency** TypeScript CLI that a
skill shells out to via `Bash(bun run …)`. `.agents/skills/linkedin-search/cli/package.json` has
`"dependencies": {}`; `src/helpers.ts` uses plain `fetch` against LinkedIn's public `jobs-guest` endpoints.
A forker needs only `bun`. A headless browser breaks several of those properties:

- **It is not zero-dependency.** You add `playwright`/`puppeteer` (npm) **plus a ~150 MB Chromium binary**
  downloaded out-of-band via `npx playwright install`. Playwright's own docs put Chromium at **~146–153 MB**
  and all three engines at **~400 MB**; `--only-shell` trims it somewhat
  ([Playwright: Browsers](https://playwright.dev/docs/browsers)). On Linux you also need `install-deps`
  system libraries (fonts, nss, etc.) ([Playwright: Browsers](https://playwright.dev/docs/browsers)).
  This is a heavy burden on **forkers** and on **CI**, versus today's `bun`-only clone.
- **Bun support is partial.** Playwright is built for Node and relies on Node subprocess/IPC. Multiple
  reports say **browser launch fails or is flaky under the native Bun runtime**
  ([oven-sh/bun #23826](https://github.com/oven-sh/bun/issues/23826); [BrowserStack, 2026](https://www.browserstack.com/guide/bun-playwright)),
  and `bun build --compile` doesn't bundle Playwright ([oven-sh/bun #27530](https://github.com/oven-sh/bun/issues/27530)).
  It *can* be made to work with config, but the safe path is **Node**, i.e. departing from your `bun run`
  convention (or shelling `bun` → `node`).
- **Cold start / latency.** Each fetch launches or attaches to Chromium and waits on network + any JS
  challenge — seconds per fetch, versus tens of milliseconds for a `fetch()`. Fine at your volume, but it
  changes the skill's cost model.
- **Local CLI vs long-running service.** For a few hundred fetches/month you do **not** need a separate
  service — a per-invocation `node cli.ts` that launches a browser, does its work, and exits is adequate
  (this is how self-hosted scrapers usually run). Persistent contexts/queues only matter at volume.

**Net:** it *can* be shaped as a skill-invoked CLI, but it stops being a lightweight `bun`-only tool and
becomes a Node + Chromium install. That is the central integration tax.

---

## 3. Robustness & maintenance

- **Anti-bot arms race (the big one).** Stealth patches decay as detectors update; the dead-since-2023
  `playwright-extra` is the cautionary tale (§1). Expect to periodically swap/upgrade the stealth layer
  (Patchright/Camoufox/rebrowser/nodriver) as Cloudflare/DataDome ship changes. Qualitatively, plan for
  **breakage on the hard target (Wellfound) every few months**, sometimes without warning.
- **Selector/layout fragility.** Any DOM-parsing verifier breaks when a site restyles its job cards.
  Lower-risk on WWR (shallow, stable markup), higher on SPA-heavy Wellfound.
- **CAPTCHA/Turnstile.** Self-hosted, you either integrate a paid solver or accept periodic hard failures.
- **Proxy/IP management.** To beat IP reputation you need residential/mobile proxies (rented), plus
  rotation and rate-limit discipline — an ongoing operational chore, not a one-time build.

For a single personal user this is a poor effort/benefit ratio: the maintenance never ends, and each
break blocks the exact task (verification) the tool exists to do.

---

## 4. Cost

### 4a. Self-hosted Playwright — "free" license, real effort

License is free; engineering is not. Rough estimate for a maintainable stealth verifier integrated into a
skill:

- Build: browser CLI + stealth layer + per-site verify logic + proxy wiring + JSON output contract →
  **~4–8 dev-days**.
- Maintenance: **~1–3 dev-days every 2–4 months** on the hard target as stealth/detection drifts, plus
  recurring residential-proxy spend if you want Wellfound to work at all.

(These are engineering estimates, not measurements — flagged as such.)

### 4b. Managed headless / scraping-browser services (2026 pricing, from vendor pricing pages)

| Service | Free tier | Entry paid tier | Unit cost | CAPTCHA + residential proxy + stealth bundled? |
|---|---|---|---|---|
| **Browserbase** | Free: 1 browser-hr, 3 concurrent | **$20/mo** Developer: 100 browser-hrs, 1 GB proxy | then **$0.12/browser-hr**, **$12/GB** proxy | Auto-CAPTCHA yes; proxies/stealth "basic" (advanced on Scale) ([pricing](https://www.browserbase.com/pricing)) |
| **Bright Data Browser API** (Scraping Browser) | Free trial, no CC; deposit match to $500 | PAYG **$8/GB**, no commitment | $8→$5/GB by volume ($499/mo=71 GB @ $7) | **Yes** — auto CAPTCHA, 400M+ residential IPs, fingerprinting all included ([pricing](https://brightdata.com/products/scraping-browser)) |
| **Zyte API** | **$5 credit, 30 days** | PAYG; monthly commit tiers $100/$200/$500 | **browser-rendered ≈ $1.01–16.08 / 1,000 reqs**; HTTP ≈ $0.13–1.27 / 1,000. Billed only on success | **Yes** — ban handling, residential proxies, JS rendering in one call ([pricing docs](https://docs.zyte.com/zyte-api/pricing.html)) |
| **ScrapingBee** | 1,000 free credits (no CC) | **$49/mo** Freelance (250k credits) | ~$0.0001/credit; **JS rendering / premium proxies only from Business $249/mo** per the pricing page as fetched — *verify, this may conflate JS-render with stealth/residential* | Residential/premium proxy from Business tier ([pricing](https://www.scrapingbee.com/pricing/)) |
| **Apify** | **$5/mo** free credits, no CC | **$29/mo** Starter | pay-as-you-go platform credits; **residential proxy $8/GB** (→ $7 at Business) | Via marketplace actors (e.g. community WWR/Wellfound scrapers); proxies billed per GB ([pricing](https://apify.com/pricing)) |

### 4c. Rough €/month for *your* case (a few hundred fetches/month, ~300)

A browser page load is ~2–5 MB; a verification fetch takes ~10–30 s of browser time.

- **Bright Data Browser API** — the cleanest fit for the hard target: ~300 loads ≈ 0.6–1.5 GB @ $8/GB PAYG
  ≈ **$5–12** (~**€5–11**), and it bundles CAPTCHA + residential proxy + stealth, i.e. it actually clears
  Wellfound. Watch for any monthly minimum.
- **Zyte API** — ~300 browser-rendered requests ≈ **$0.30–4.80** on PAYG, billed only on success; the $5
  trial nearly covers a month. Best "cheap and honest" option, but a plan commitment starts at $100/mo if
  you outgrow PAYG.
- **Browserbase** — 300 fetches × ~20 s ≈ ~1.7 browser-hrs → just over the free hour, so **$20/mo**
  Developer covers it; proxy bandwidth extra.
- **ScrapingBee** — poor low-volume fit: reliable JS+residential appears to require **$249/mo** Business
  per the page as fetched (flag for verification).
- **Apify** — the **$5 free tier** could run a community WWR/Wellfound actor for a few hundred items/month
  at ~zero cost; residential-proxy add-on at $8/GB if the actor needs it.

*(USD→EUR conversion approximate; treat euro figures as ±. All numbers pulled 2026-07-14 from the vendor
pages cited — pricing pages change, re-check before committing.)*

---

## 5. Legality / ToS

### Terms of Service (all three prohibit automated access)

- **LinkedIn User Agreement §8.2** prohibits, verbatim: *"Develop, support or use software, devices,
  scripts, robots or any other means or processes (such as crawlers, browser plugins and add-ons or any
  other technology) to scrape or copy the Services,"* using *"bots or other unauthorized automated
  methods,"* and *"bypass or circumvent any access controls or use limits"*
  ([LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement)). This is the most explicit and
  aggressively enforced of the three.
- **We Work Remotely** — per its API terms, permitted data use is via the **API only**; *scraping, copying,
  saving or storing* their data outside the API is prohibited, as is circumventing rate limits
  ([WWR API Terms & Guidelines](https://weworkremotely.com/api-terms-and-guidelines)). Upside: there *is* a
  sanctioned API path.
- **Wellfound** — Terms at [wellfound.com/terms](https://wellfound.com/terms) restrict republishing content
  through third parties incl. scraping; I could not extract the exact bot clause verbatim (page not fully
  retrievable), so treat the precise wording as unverified — but the direction is prohibition, backed by
  hard technical enforcement (§1).

### 2026 legal posture on scraping *public* job data

- **hiQ Labs v. LinkedIn** is the anchor. The Ninth Circuit (reaffirmed **Apr 2022**) held that scraping
  **publicly accessible** pages that need no login does **not** violate the **CFAA** ("without
  authorization")
  ([9th Cir. opinion PDF](https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/18/17-16783.pdf);
  [Wikipedia summary](https://en.wikipedia.org/wiki/HiQ_Labs_v._LinkedIn)).
  **But** in **Nov 2022** the district court found hiQ **breached LinkedIn's User Agreement**; the parties
  settled with a **$500,000 judgment and permanent injunction** against hiQ
  ([Morgan Lewis, Dec 2022](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2022/12/linkedin-v-hiq-landmark-data-scraping-suit-provides-guidance-to-data-scrapers-and-web-operators)).
  **Takeaway: scraping public data is not a *computer-crime* problem, but it *is* a breach-of-contract
  problem** once you're bound by (and violate) a site's ToS.
- **Meta v. Bright Data** sharpened the contract angle. On **Jan 23, 2024**, Judge Chen (N.D. Cal.) granted
  summary judgment for Bright Data: Meta's terms *"do not bar logged-off scraping of public data,"* and a
  perpetual-survival scraping ban was unenforceable
  ([Fenwick/FBM analysis](https://www.fbm.com/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/);
  [Quinn Emanuel client alert PDF](https://www.quinnemanuel.com/media/n23fedyh/client-alert_-meta-v-bright-data-significant-decision-for-web-scraping-industry.pdf)).
  **Takeaway: the ToS generally binds you only while logged in.** Logged-out public scraping is on far
  firmer footing than authenticated scraping — which is exactly why LinkedIn's auth-walling matters, and
  why creating fake accounts (as hiQ did) is the bright line that loses cases.
- **EU / GDPR angle (Italy-based user).** US precedent above doesn't control the EU. Under GDPR, scraped job
  postings that are purely company/role data are low-risk, but any **personal data** (recruiter names,
  contacts) triggers GDPR duties even when "publicly available"; EU DPAs have fined scrapers (e.g.
  Clearview) for indiscriminate collection. For a **personal, non-commercial, low-volume** job hunt the
  practical exposure is minimal, but "public" ≠ "free of GDPR." (General principle; not a specific 2026
  ruling — flagged.)

### The repo's own posture (keep it)

`.agents/skills/linkedin-search/SKILL.md` already states: *"automated access is against LinkedIn's Terms of
Service, so keep volume low and don't use it commercially or for bulk data collection."* Any browser-based
addition should carry the **same personal-use-only, low-volume** caveat, and should prefer **logged-out**
access and **official APIs** (WWR) wherever available — both the ToS reality and the case law point the
same way.

---

## Recommendation

**Feasibility verdict: partially viable, and not worth self-hosting for this use case.**

- A headless browser **reliably helps Wellfound** (the one genuinely browser-gated target) and **helps WWR**
  — but for WWR a clean IP or its **official API/RSS** is a lighter, ToS-compatible fix, and for **LinkedIn a
  browser fixes nothing** (your bug was Google-index staleness; your existing `jobs-guest` CLI already does
  the right thing). So a browser addresses **at most 1–2 of 3** targets, and mostly the one you care least
  about legally.
- **Self-hosted** stealth Playwright costs **~4–8 dev-days to build + recurring multi-day maintenance every
  few months + residential-proxy spend**, breaks the repo's zero-dependency `bun`-only pattern (Node +
  ~150 MB Chromium + system libs; Bun launch is flaky), and enters a never-ending arms race. **Disproportionate**
  for one user verifying a few hundred listings/month.
- If you want the browser capability anyway, **rent it, don't build it:** Bright Data Browser API (~**€5–11/mo**
  PAYG, bundles CAPTCHA+residential+stealth, actually clears Wellfound) or Zyte API (**~€1–5/mo** PAYG, billed
  on success only) fit the low volume far better than ScrapingBee's $249 JS tier.

### Side-by-side framing for AIV-979

| Option | Fixes the 0/20? | Effort to adopt | Recurring cost | ToS/legal | Fits repo pattern |
|---|---|---|---|---|---|
| **This: headless browser (self-hosted)** | Wellfound yes; WWR yes (overkill); LinkedIn **no** | **4–8 dev-days + heavy maint.** | proxy spend + dev time | ToS-hostile; decays; personal-use caveat needed | **Breaks** zero-dep `bun` pattern (Node+Chromium) |
| **This: headless browser (managed)** | same coverage, more reliable | ~1 dev-day to wire a CLI to an API | **~€5–30/mo** | same ToS posture; vendor absorbs stealth | Fits (thin `fetch`-to-API CLI, no Chromium) |
| **(a) Bright Data ready-made datasets** | depends on dataset freshness/coverage | low (buy + parse) | per-record/subscription (compare separately) | vendor-side; strongest logged-out precedent | Fits (parse a download) |
| **(b) Official job-board APIs** (e.g. WWR API) | for supported boards, **cleanly yes** | low–medium | often free / low | **ToS-compliant** — the sanctioned path | Fits perfectly (`fetch` CLI) |
| **(c) Free in-repo path** (existing `bun` CLIs + RSS) | LinkedIn `jobs-guest` yes; add WWR RSS | **lowest** | **€0** | personal-use caveat already stated | **Is** the current pattern |

**Recommended next step for AIV-979:** treat headless browser as a *last resort for Wellfound only*, and
first pursue **(b) WWR official API/RSS + (c) the existing `jobs-guest` LinkedIn CLI**, which together cover
most of the gap at zero cost and zero new dependencies. If Wellfound coverage proves essential, wire a
**managed** scraping-browser (Bright Data or Zyte) behind a thin `fetch` CLI (~1 dev-day, ~€5–30/mo) rather
than self-hosting Playwright.

---

## Sources

- [Playwright — Browsers (install size, deps)](https://playwright.dev/docs/browsers) — official: Chromium ~146–153 MB, all engines ~400 MB, `install-deps`, `--only-shell`.
- [oven-sh/bun #23826 — Chromium launch fails with native Bun](https://github.com/oven-sh/bun/issues/23826) — primary: Playwright browser launch flaky under Bun runtime.
- [oven-sh/bun #27530 — bun build --compile doesn't bundle Playwright](https://github.com/oven-sh/bun/issues/27530) — primary: bundling limitation.
- [BrowserStack — Bun for Playwright (2026)](https://www.browserstack.com/guide/bun-playwright) — Bun+Playwright works only with config; Node is the safe path.
- [nerdbot — Bypass Cloudflare Turnstile 2026 / native Chromium patching](https://nerdbot.com/2026/04/28/bypass-cloudflare-turnstile-in-2026-headless-browser-scaling-and-deep-dive-into-native-chromium-patching/) — JA4, datacenter-IP flagging, binary-level patching.
- [AlterLab — Playwright bot detection: what works 2026](https://alterlab.io/blog/playwright-bot-detection-what-actually-works-in-2026) — detection stack + playwright-extra decay.
- [scrapewise — Playwright stealth 2026 vs Cloudflare/Akamai](https://scrapewise.ai/blogs/playwright-stealth-2026) — pass-rate figures (vendor-sourced, treat with caution).
- [dev.to — headless browsers vs Turnstile](https://dev.to/arsonxdev/i-tried-every-headless-browser-to-solve-cloudflare-turnstile-only-one-worked-1j20) — Patchright/Camoufox comparison.
- [Scrapfly — scraping Wellfound/AngelList](https://scrapfly.io/blog/posts/how-to-scrape-wellfound-aka-angellist) — secondary: Wellfound uses Cloudflare + DataDome.
- [Browserbase pricing](https://www.browserbase.com/pricing) — Free/$20/$99 tiers, browser-hr & proxy overage.
- [Bright Data Scraping Browser / Browser API pricing](https://brightdata.com/products/scraping-browser) — $8/GB PAYG, CAPTCHA+residential+stealth bundled.
- [Zyte API pricing docs](https://docs.zyte.com/zyte-api/pricing.html) — browser-render $1–16/1k, $5 trial, billed on success.
- [ScrapingBee pricing](https://www.scrapingbee.com/pricing/) — $49 entry; JS/residential from $249 Business (verify).
- [Apify pricing](https://apify.com/pricing) — $5 free, $29 Starter, residential proxy $8/GB.
- [LinkedIn User Agreement §8.2](https://www.linkedin.com/legal/user-agreement) — verbatim scraping/bot/circumvention prohibitions.
- [WWR API Terms & Guidelines](https://weworkremotely.com/api-terms-and-guidelines) — API-only data use; scraping prohibited.
- [Wellfound Terms](https://wellfound.com/terms) — anti-republishing/scraping (exact clause not fully retrievable — flagged).
- [hiQ v. LinkedIn — 9th Cir. opinion PDF (2022)](https://cdn.ca9.uscourts.gov/datastore/opinions/2022/04/18/17-16783.pdf) — CFAA does not bar public scraping.
- [Morgan Lewis — hiQ wrap-up (Dec 2022)](https://www.morganlewis.com/blogs/sourcingatmorganlewis/2022/12/linkedin-v-hiq-landmark-data-scraping-suit-provides-guidance-to-data-scrapers-and-web-operators) — breach-of-contract loss, $500k judgment, injunction.
- [Meta v. Bright Data analysis — Farella Braun + Martel](https://www.fbm.com/publications/major-decision-affects-law-of-scraping-and-online-data-collection-meta-platforms-v-bright-data/) — logged-out public scraping not barred by ToS (Jan 2024).
- [Quinn Emanuel — Meta v. Bright Data client alert PDF](https://www.quinnemanuel.com/media/n23fedyh/client-alert_-meta-v-bright-data-significant-decision-for-web-scraping-industry.pdf) — survival-clause unenforceability, logged-in vs logged-out line.
- In-repo primary: `/Users/ciu/ai-job-search/.agents/skills/linkedin-search/SKILL.md`, `.../cli/package.json` (zero deps), `.../cli/src/helpers.ts` (plain `fetch` on `jobs-guest`) — establish the pattern a browser solution must fit.
- Live HTTP probes (2026-07-14, residential IP, Chrome UA): WWR 200, Wellfound 403, LinkedIn 200 — see §0.
