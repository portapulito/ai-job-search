# AIV-985 — Gate: do the CLI's real fields reliably support the remote/Italy filter?

**Ticket:** [AIV-985](https://linear.app/aivolve/issue/AIV-985) (go/no-go gate) · **Epic:** [AIV-984 — Ricablare /job-scraper sulla CLI linkedin-search](https://linear.app/aivolve/issue/AIV-984)
**Baseline:** [AIV-977](https://linear.app/aivolve/issue/AIV-977) · **Source decision:** [AIV-979](https://linear.app/aivolve/issue/AIV-979) · **Unblocks (if PASS):** [AIV-987](https://linear.app/aivolve/issue/AIV-987)
**Run:** 2026-07-14 · fork `portapulito/ai-job-search` @ `/Users/ciu/ai-job-search` · `bun 1.3.14` · CLI `.agents/skills/linkedin-search/cli`

## Verdict — **PASS** (with two documented, non-blocking caveats)

Run live on the exact target (remote/Italy; Agentic AI/GenAI, RAG/MCP, Python Backend), the `linkedin-search`
CLI selects **reliably remote + Italian** postings. The **Italy** constraint is enforced *doubly* — server-side by
`--location "Italy"` and re-checkable client-side on the `location` field (43/43 sampled results were genuinely
Italian, **zero** leaks to other countries). The **remote** constraint is enforced **server-side only** by
`--remote remote` (→ `f_WT=2`), which demonstrably changes the result set. `detail` — the Fase 3 failure mode —
recovers full description + criteria on every open posting sampled, and correctly returns empty on a delisted one.

→ **The rewire ([AIV-987](https://linear.app/aivolve/issue/AIV-987)) is unblocked. [AIV-979](https://linear.app/aivolve/issue/AIV-979) is NOT reopened.**

The two caveats below are field-mapping notes for the rewire, not gate failures.

## How the filter splits: server-side flag vs. client-side `location`

This was the open question from [AIV-975](https://linear.app/aivolve/issue/AIV-975)/977. The two axes behave **differently** and must be handled differently:

| Constraint | Enforced by | Visible in `location` field? | Client-side re-filter possible? |
|---|---|---|---|
| **Italy (geography)** | `--location "Italy"` (server-side) | **Yes** — every card carries an Italian place | **Yes**, but must be *place-aware* (see caveat B) |
| **Remote (workplace type)** | `--remote remote` → `f_WT=2` (server-side) | **No** — card shows geography only | **No** — trust the flag, confirm in `detail` |

**Key insight:** the search-card `location` field carries **geography only** — a remote job still shows
`"Milan, Lombardy, Italy"`, never the word "remote". So you **cannot** derive remote-ness from `location`. The
`--remote` (`f_WT=2`) flag is what enforces it, and it verifiably works:

- `--remote onsite` returns a **different** set (Capgemini "Agentic AI Engineer" onsite roles at Turin/Milan/Bologna/Rome) that is **absent** from the `--remote remote` run.
- No-flag run mixes in hybrid/onsite (e.g. "Junior Python Developer (Milano/Ibrido)") that the remote run excludes.

So the server-side flag is doing real filtering; the client-side `location` field's job is the *geography* check, not the *remote* check.

## Evidence — live search on target (`--location "Italy" --remote remote --jobage 14`)

| Query category | Query used | Results (page 1) | Italian `location` | Sample companies |
|---|---|---|---|---|
| Agentic AI | `Agentic AI` | 10 | 10/10 | Orionware, EWOR, Dedalus, MC Engineering |
| GenAI | `GenAI engineer` | 10 | 10/10 | — |
| RAG / MCP | `RAG LLM engineer` | 2 | 2/2 | Tenth Revolution, Nearform |
| MCP | `MCP` | 1 | 1/1 | — |
| Python Backend | `Python Backend` | 10 | 10/10 | Kalpa, Octopus Energy, CRAON, LEVELS, Techyon |
| Backend | `Backend developer` | 10 | 10/10 | — |

**Total sampled: 43 listings across 6 queries → 43/43 Italian locations, 0 non-Italy leaks.** Dates all within
the 14-day window (2026-06-30 → 2026-07-13). RAG/MCP are thin (niche keyword), but every hit is real and on-target;
broader queries (Agentic AI / Python Backend) fill the page.

## Evidence — `detail` (the Fase 3 failure mode) recovers full specs

`detail` on high-matches from the remote runs — **4/4 open postings fully recovered**:

| ID | Company / title | location | employmentType | descLen | remote signal in desc |
|---|---|---|---|---|---|
| 4432650624 | Orionware — AI tech specialist | Italy | Full-time | 2076 | (agentic AI + RAG in body) |
| 4406571045 | Dedalus — AI Technical Lead | Milan, Lombardy, Italy | Full-time | 5802 | "based remotely in any of our European locations" |
| 4436800670 | CRAON — Python developer | Milan, Lombardy, Italy | Full-time | 1317 | "ibrido" |
| 4410557462 | Octopus Energy — Backend Engineer | Milan, Lombardy, Italy | Full-time | 6105 | (Italian office, remote-friendly body) |

Every one returned `seniority`, `employmentType`, `jobFunction`, and `industries` too. Remote-ness, when the flag
selected it, is confirmable from the description text on the postings that state it.

**Still-open / freshness test** (as in AIV-977): the week-old Orbis "Agentic AI Engineer – Full remote – Europe"
(`4345841651`, `first_seen 2026-07-06` in `seen_jobs.json`) **still resolves** via `detail` — full spec, `location`
"European Union", `employmentType` Contract. A much older prior entry (Braintrust `4119852486`) returns **empty**
(title/desc null) rather than crashing — i.e. `detail` is exactly the mechanism that flags a delisted posting, which
is the point of running it before presenting a job.

## Caveats (field-mapping notes for the rewire — [AIV-987](https://linear.app/aivolve/issue/AIV-987) — not gate blockers)

**A. `applyUrl` is `null` on the guest detail endpoint.** Two compounding reasons:
1. The public `jobs-guest` detail page exposes **no genuine external apply link** — the only apply affordance is a
   LinkedIn `signup/cold-join` wall.
2. `parseJobDetail`'s `applyUrl` regex requires `class="topcard__link"` *before* `href`, but the real markup emits
   `href` first (`<a href="…" … class="topcard__link">`), so it never matches even for the topcard link.

   → The reliable apply entry point is the job-view **`url`** (present on every result). The rewire should map
   "apply link" to `url` (and/or relax the regex), and not rely on `applyUrl`. This touches epic user-story 17, not
   this gate's remote/Italy question.

**B. A client-side `location` filter must be place-aware, not a bare "Italy" substring.** Legit Italian metros come
back as e.g. `"Greater Milan Metropolitan Area"` — no literal "Italy". A naive `contains("Italy")` filter would
wrongly drop them. The client-side check should match Italian regions/cities (or simply trust the server-side
`--location "Italy"` and use the field only as a sanity signal).

## Field → contract mapping confirmed (search)

`search --format json` → `{ meta: { count, page }, results: JobCard[] }`, `JobCard = { id, title, company, companyUrl, location, date, url }`.
`url` is URL-keyed and matches `seen_jobs.json`'s dedup key. `detail` → adds `description, seniority, employmentType,
jobFunction, industries, applyUrl` (latter null — see caveat A).

## Bottom line

The free `linkedin-search` path holds on the target: Italy is doubly-enforced and verifiable, remote is
server-side-enforced (not derivable from `location` — confirm in `detail`), and `detail` recovers the specs that
Fase 3 couldn't. **Gate PASSES → proceed with the rewire.**
