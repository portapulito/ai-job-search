# AIV-977 — Free path already in the repo: does it return fresh, verifiable jobs?

**Ticket:** [AIV-977](https://linear.app/aivolve/issue/AIV-977) (research, AFK) · **Map:** [AIV-974 — Data-sourcing annunci per ai-job-search](https://linear.app/aivolve/issue/AIV-974)
**Tested:** 2026-07-14 · fork `portapulito/ai-job-search` @ `/Users/ciu/ai-job-search` · `bun 1.3.14`

## Verdict

**A zero-cost path IS viable — for the LinkedIn niche, decisively.** The Fase 3 "0 confirmed / 20"
result ([AIV-673](https://linear.app/aivolve/issue/AIV-673)) was a **tooling failure, not a data-availability
failure**: it used the skill's natural-language `WebSearch`/`WebFetch` path, which hits LinkedIn's
authenticated pages (403 / anti-scraping / stale cache). The repo already ships a **`linkedin-search` bun CLI**
that goes straight to LinkedIn's public **`jobs-guest`** endpoints with browser-like headers — and it was
apparently never exercised in Fase 3. Run directly, it returns **fresh, on-target, and verifiable** listings.

This is the **baseline** to beat: BrightData ([AIV-975](https://linear.app/aivolve/issue/AIV-975)), official
APIs ([AIV-976](https://linear.app/aivolve/issue/AIV-976)), and headless browser
([AIV-978](https://linear.app/aivolve/issue/AIV-978)) must justify their cost against a €0 path that already
covers LinkedIn well.

## What the free path actually is

`linkedin-search` CLI — no auth, no API key, zero runtime deps (just `bun`):
- **Search:** `GET .../jobs-guest/jobs/api/seeMoreJobPostings/search` → HTML job cards, regex-parsed.
- **Detail:** `GET .../jobs-guest/jobs/api/jobPosting/<id>` → full description, seniority, employment type, apply link.
- Browser `User-Agent` + `X-Requested-With: XMLHttpRequest`; exponential backoff on 429/5xx.
- Flags: `--query`, `--location`, `--jobage {1,7,14,30}`, `--remote {remote,hybrid,onsite}`, `--page`, `--limit`, `--format`.

The repo also ships Danish-portal CLIs (`jobbank/jobdanmark/jobindex/jobnet-search`) — leftovers from the
MadsLorentzen origin, irrelevant to the IT/remote target.

## Evidence — LinkedIn CLI on the target (AI/GenAI/Backend + Python, remote/Italia)

**Search "AI Engineer", location Italy, remote, last 14d** — 10/10 real Italian listings, fresh (up to today):

| Title | Company | Location | Date |
|---|---|---|---|
| Artificial Intelligence Engineer | VLC2 s.r.l. | Greater Milan | 2026-07-13 |
| Artificial Intelligence Engineer | Humans.tech | Italy | 2026-07-10 |
| Graduate AI software engineer | Bending Spoons | Italy | 2026-07-11 |
| Junior AI Engineer | ISA Digital Consulting | Italy | 2026-07-13 |
| Data Scientist - Remote | YO IT Consulting | Milan | 2026-07-12 |

**Search "Python Backend", Italy, 30d** — real companies: Octopus Energy, Qualcomm (Turin), Edison, Kalpa,
Leaf Space, CRAON, LEVELS — fresh dates.

**Detail fetch (the Fase 3 failure mode) — WORKS, returns open, verifiable postings:**
- `4440041942` (VLC2, AI Engineer, Milan) → full IT job spec: Python/LLM/LangChain/RAG, Full Remote, **RAL max €36.000**.
- `4436800670` (CRAON, Python developer) → Django/Flask/FastAPI, Milan hybrid, **RAL €28–38k**, P.IVA ok.
- `4345841651` (Orbis, "Agentic AI Engineer – Full remote – Europe") — **from last week's `seen_jobs.json` (first_seen 2026-07-06)** → **still resolves**, full detail, not expired. Direct HTTP probe on the guest detail endpoint: **HTTP 200**.

So both the "does search return anything" and the "is the posting still open / verifiable" questions pass.

## Free RSS/JSON feeds — all respond, none blocked (contrast with Fase 3 403s)

| Source | Auth | Volume | Geo / relevance for our target | Verdict |
|---|---|---|---|---|
| **We Work Remotely** (RSS) | none | ~25 latest programming | global remote, real tech cos (CoinMarketCap, Lemon.io); **no server-side keyword/geo filter** | supplementary |
| **Remotive** (`/api/remote-jobs`) | none | 38 for `search=AI` | loose search (returned "Account Payable Assistant"); USA/LatAm skew, no Italy filter | weak |
| **RemoteOK** (`/api`) | none | 100 | fresh, but **heavily polluted** with data-entry / VA spam; no geo | weak |
| **Arbeitnow** (`/api/job-board-api`) | none | 100 | **DACH-centric** (Berlin/GmbH), German; some AI roles, has tags | niche |

None returned 403/blocks — they work — but all are **global/US/DACH-centric**, weak on Italy and on the
Agentic-AI/GenAI niche, and require **client-side filtering**. Useful as a secondary top-up, not a primary source.

## Freshness / dedup notes

- LinkedIn cards carry `datetime` → reliable dates; `seen_jobs.json` (URL-keyed) dedup already fits the CLI's URL output.
- Feed dates are reliable; the risk is **relevance noise**, not staleness. Any feed source needs a client-side title/tag/location filter.
- Existing `seen_jobs.json`: 20 entries (10 LinkedIn, 6 WeWorkRemotely, 3 Wellfound) — the earlier run *did* capture URLs; only verification failed.

## Implications for the decision ([AIV-979](https://linear.app/aivolve/issue/AIV-979))

- **"Potenziare" is viable at €0** for the primary channel (LinkedIn) by switching the scraper from the
  WebFetch NL path to the **`linkedin-search` CLI** — likely the single highest-leverage change.
- Free feeds (WWR primary) can top up remote-global coverage with client-side filtering.
- LinkedIn ToS caveat: the skill is flagged **personal-use / low-volume**; fine for one candidate, a
  factor to weigh vs. paid/compliant sources.
- **Open gap the free path does NOT cover:** the paid tickets should be judged on what €0 *misses* —
  breadth beyond LinkedIn, higher volume without ToS risk, and structured/compliant access.
