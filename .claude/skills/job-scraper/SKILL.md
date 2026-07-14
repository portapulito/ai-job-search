---
name: job-scraper
description: >
  Finds fresh, real LinkedIn job postings matching your profile via the linkedin-search CLI
  (remote/Italy by default). Deduplicates across runs. Triggers on: job scrape, find jobs,
  search jobs, new jobs, job search, scrape jobs, /scrape
allowed-tools: Read, Write, Edit, Bash(bun run .agents/skills/linkedin-search/cli/src/cli.ts *), AskUserQuestion
---

# Job Scraper

---

## How It Works

This skill sources jobs from **LinkedIn's public job board via the `linkedin-search` CLI**
(`.agents/skills/linkedin-search/cli`). The CLI is the **primary and only active source** — it
returns real, fresh, verifiable listings, replacing the old natural-language `WebSearch`/`WebFetch`
path (which returned 0 usable jobs because Google's index of LinkedIn job IDs skews stale).

The flow: run `search` to get the candidate list, deduplicate against previously seen jobs and the
application tracker, do a quick fit assessment, then run `detail` on the high-match jobs to recover
the full description / criteria / apply link, and present everything in a fit-sorted table.

**Cost & dependencies:** €0, zero additional runtime dependencies — the CLI runs with just `bun`.

## ⚠️ Personal use only (LinkedIn ToS)

The CLI hits LinkedIn's public job pages; automated access is against LinkedIn's Terms of Service, so
**keep volume low and don't use it commercially or for bulk data collection.** A `/scrape` run is a
handful of `search` calls plus a `detail` call per high-match job — well within personal-use volume.

## Invocation

The user triggers this skill by saying things like:
- "Find new jobs"
- "Scrape for jobs"
- "Any new positions?"
- "/scrape"

Optional arguments:
- A focus area, e.g. "/scrape python backend" or "/scrape rag" — prioritizes the matching category and adds a custom `--query`.
- "broad" to run all search categories, e.g. "/scrape broad".

---

## Running the CLI

Invoke the CLI with `Bash` from the repo root (all output is JSON on stdout):

```
bun run .agents/skills/linkedin-search/cli/src/cli.ts search --location "<place>" --remote <remote|hybrid|onsite> --jobage <days> --query "<keywords>" --format json
bun run .agents/skills/linkedin-search/cli/src/cli.ts detail "<job_url_or_id>" --format json
```

- `search` returns `{ "meta": { "count", "page" }, "results": JobCard[] }`.
- `detail` returns a single `JobDetail` object.
- A **zero-result** query returns valid JSON with `"results": []` and exit code 0 — just move on to the next query.
- A genuine **error** prints `{ "error": "...", "code": "..." }` to stderr with a non-zero exit code (e.g. `NO_LOCATION`, `BAD_CMD`, or a network/parse failure). Surface it — do NOT silently treat it as "no results", and never invent a listing to paper over it.

See `search-queries.md` (this directory) for the exact query configs, the default target, and the flag reference.

---

## Field mapping (CLI output → presentation & storage)

**`search` → `JobCard`** — fields you get per result:

| CLI field (`JobCard`) | Table column | `seen_jobs.json` field | Notes |
|-----------------------|--------------|------------------------|-------|
| `url`                 | URL (link)   | **object key** (dedup) | Canonical LinkedIn job-view URL; the dedup key |
| `title`               | Title        | `title`                | |
| `company`             | Company      | `company`              | may be `null` → show/store `"(unknown)"` |
| `location`            | Location     | `location`             | **geography only** — a remote job still shows e.g. "Milan, Italy". Do NOT infer remote-ness from this; remote is enforced by the `--remote remote` (`f_WT=2`) query flag |
| `date`                | Date         | `date`                 | ISO posting date; may be `null` → show "date unknown" |
| —                     | Fit          | `fit`                  | **computed by this skill** (Step 3), not from the CLI |
| —                     | —            | `first_seen`, `status` | bookkeeping (this skill) |

The CLI also returns `id` (the stable numeric job identifier) and `companyUrl`. Dedup keys on `url` per the schema above; `id` is the durable identifier and can be passed to `detail` in place of the URL.

**`detail` → `JobDetail`** (high-match only) — extends `JobCard` with `description`, `seniority`,
`employmentType`, `jobFunction`, `industries`, `applyUrl`.

- The CLI output has **no salary/RAL field and no remote flag**. Parse RAL from `description` if the posting states it; otherwise report "not stated". Remote-ness is guaranteed by the query filter, re-confirm in `description` if in doubt.
- **`applyUrl` is `null` on the public guest endpoint** (it exposes no genuine external apply link). Use the job-view **`url`** as the apply link.
- A **delisted/expired** posting resolves to a `JobDetail` with `title`/`description` `null` — treat as closed, mark `status: "skipped"`, and don't present it.

---

## Execution Steps

### Step 0: Load State

1. Read `job_scraper/seen_jobs.json` (create if missing — start with `{"seen": {}}`)
2. Read `job_search_tracker.csv` to extract already-applied companies+roles (columns `company`, `role`)
3. Read `search-queries.md` (this directory) for the CLI query configs and the default target

### Step 1: Search (CLI `search`)

Run the CLI `search` command for the query configs in `search-queries.md`. By default run the top 3
priority categories; if the user said "broad", run all categories. If the user gave a focus area,
prioritize the matching category and add a custom `--query`.

- Use the default target flags unless the user overrides them: `--location "Italy" --remote remote --jobage 14` (the target validated in AIV-985 — see `search-queries.md` for the config and rationale).
- Run each category as its own `search` call (vary `--query`); collect all `JobCard`s.

### Step 2: Deduplicate

For each `JobCard`:
- **Skip if `url` already exists as a key in `seen_jobs.json`** (URL-keyed dedup).
- **Skip if `company` + `title` already appears in `job_search_tracker.csv`** (match `company` against the `company` column and `title` against the `role` column, case-insensitively).

Deduplicate the surviving cards against each other by `url` too (the same job can surface under multiple queries).

A skipped card is **not discarded silently** — it is still written to `seen_jobs.json` with `status: "skipped"` in Step 5 (so it won't resurface next run); it just isn't presented.

### Step 3: Quick Fit Assessment

For each surviving (new) job, do a rapid fit check (NOT the full evaluation from the
job-application-assistant — just a quick signal based on `title` + `company`):

- **High match**: role directly involves core skills (Agentic AI / GenAI, RAG, MCP, multi-agent, Python/FastAPI backend)
- **Medium match**: role is adjacent to that experience
- **Low match**: role requires significant skills you lack

### Step 4: Fetch detail on high-match jobs (CLI `detail`)

For each **high-match** job, run `detail "<url>"` to recover `description`, `seniority`,
`employmentType`, `jobFunction`, `industries`. If the detail comes back with `title`/`description`
`null`, the posting is delisted/expired — drop it from the presented list and mark it `skipped`.

(Keep `detail` calls limited to high-match jobs — respects the personal-use / low-volume caveat.)

### Step 5: Store (seen_jobs.json)

Add **every fetched job** (new and skipped) to `seen_jobs.json`, keyed by `url`:

```json
{
  "seen": {
    "https://it.linkedin.com/jobs/view/...-4438202431": {
      "title": "...",
      "company": "...",
      "location": "...",
      "url": "https://it.linkedin.com/jobs/view/...-4438202431",
      "date": "YYYY-MM-DD",
      "first_seen": "YYYY-MM-DD",
      "fit": "high|medium|low",
      "status": "new|skipped|evaluated"
    }
  }
}
```

- `status`: `new` (presented this run), `skipped` (deduped, delisted, or filtered out), `evaluated` (later handed to `/apply`).
- **Never fabricate a listing.** Only store and present jobs actually returned by the CLI.

### Step 6: Present Results

Present the new jobs in a table sorted by fit (high first):

```
## New Job Matches - YYYY-MM-DD

Found X new positions (Y high, Z medium, W low match).

| # | Fit | Title | Company | Location | Date | URL |
|---|-----|-------|---------|----------|------|-----|
| 1 | High | ... | ... | ... | ... | [Link](...) |

### High-Match Highlights
For each high-match job (using the `detail` data), add 2-3 bullet points:
- Why it matches your profile (cite seniority / job function / description signals)
- Key requirements to check
- Any red flags (e.g. RAL not stated, seniority mismatch)
- **Apply:** the job-view URL
```

After presenting, ask:
> "Want me to evaluate any of these in detail? Just give me the number(s)."

If the user picks a number, invoke the **job-application-assistant** skill workflow (fit evaluation
first, then CV + cover letter if approved), and set that job's `status` to `evaluated` in `seen_jobs.json`.

### Step 7: Update Tracker (Optional)

If the user decides to apply to any job, add a row to `job_search_tracker.csv`.

---

## Important Rules

1. **Never fabricate job postings.** Only present jobs actually returned by the `linkedin-search` CLI.
2. **The CLI is the only active source.** Do not fall back to `WebSearch`/`WebFetch` for sourcing.
3. **Respect deduplication.** Always check `seen_jobs.json` (URL key) AND `job_search_tracker.csv` (company+role) before presenting.
4. **Focus on the configured target.** Default is remote/Italy; remote-ness is enforced by `--remote remote`, geography by `--location`. Skip jobs that require relocation or full-time on-site.
5. **Only open positions.** A `detail` with `null` title/description means delisted — skip it.
6. **Keep volume low.** One `search` call per query (a handful per run) and `detail` only on high-match jobs (LinkedIn ToS, personal use only).

---

## Fallback (escape hatch — not wired)

If LinkedIn's public endpoints degrade or the target coverage proves too thin, **BrightData's LinkedIn
Jobs Scraper API** is the documented fallback (see `docs/research/brightdata-scraping-annunci.md`): a
free tier of 5,000 records/month, on-demand discovery by keyword + location. It is **planning only —
no code, no API key, no spend committed here**; adopting it would require a provisioning ticket. Until
then, this skill stays on the €0 CLI path.
