# Search Configs for Job Scraper

These are **CLI query configurations** for the `linkedin-search` CLI
(`.agents/skills/linkedin-search/cli`), which is the primary and only active source for `/scrape`.
Each config is a set of flags passed to the `search` subcommand. See `SKILL.md` for the field mapping
and workflow.

<!-- 2026-07-14 (AIV-987): rewired from natural-language site: queries to the linkedin-search CLI.
The old WebSearch/WebFetch path over weworkremotely.com / remoteok.com / wellfound.com / Google's
site:linkedin.com index returned 0 usable jobs (every LinkedIn hit was stale/expired). Those boards
are removed from active sourcing. The CLI hits LinkedIn's live jobs-guest endpoints directly, which
AIV-985 validated returns fresh, genuinely remote/Italian listings. -->

## Source

- **Primary (only active source):** LinkedIn public job board, via the `linkedin-search` CLI. €0, zero runtime deps.
- **Removed from active sourcing:** `weworkremotely.com`, `remoteok.com`, `wellfound.com` (the old remote-board `site:` queries). Kept out because the natural-language path was the Fase-3 0/20 failure.
- **Fallback (not wired):** BrightData LinkedIn Jobs Scraper API — see `SKILL.md` → "Fallback". Planning only; no code, no key, no spend.

## Default target (configurable)

Applied to every query unless the user overrides it. Validated in AIV-985 (43/43 sampled results genuinely Italian, zero non-Italy leaks, all within the date window):

| Flag | Default | Meaning |
|------|---------|---------|
| `--location` | `"Italy"` | Geography (server-side + re-checkable on the `location` field, place-aware) |
| `--remote`   | `remote` | Workplace type → `f_WT=2`. This is what enforces remote-ness — it is NOT visible in `location` |
| `--jobage`   | `14`     | Posted within the last 14 days |
| `--format`   | `json`   | Machine-readable output |

To retarget (e.g. a different market), change `--location` / `--remote` / `--jobage` per run. Remote-first candidate: on-site a few days/month is acceptable, relocation is a deal-breaker — keep `--remote remote`.

## Flag reference (`search`)

- `--location "<place>"` — **required**. LinkedIn place string, e.g. `"Italy"`, `"Milan, Italy"`, `"Remote"`.
- `--query "<keywords>"` — keyword search (the category term below).
- `--jobage <days>` — `1` / `7` / `14` / `30`; omit for no date filter.
- `--remote <remote|hybrid|onsite>` — workplace type filter.
- `--limit <n>` — cap results per call.
- `--page <n>` — pagination (10 results/page).
- `--format json` — always use JSON for parsing.

## Query Categories

Run each category as its own `search` call, varying only `--query`. By default run Priority 1–3; run
all four on `/scrape broad`. Prefix each with the default target flags.

### Priority 1: Agentic AI / GenAI Engineer  (strongest, most-desired direction)

```
--query "Agentic AI"
--query "GenAI engineer"
```

### Priority 2: Domain Expertise (RAG, MCP, Multi-Agent)

```
--query "RAG LLM engineer"
--query "MCP"
--query "LangGraph"
```

### Priority 3: Platform Engineering / AI Consulting  (adjacent pivots)

```
--query "Platform Engineer LLM"
--query "AI Consultant"
```

### Priority 4: Broader Technical  (wider net; run on "broad")

```
--query "Python Backend"
--query "Backend developer"
```

## Example invocations

```
# Priority 1, default target:
bun run .agents/skills/linkedin-search/cli/src/cli.ts search --location "Italy" --remote remote --jobage 14 --query "Agentic AI" --format json

# Focused run: /scrape python backend
bun run .agents/skills/linkedin-search/cli/src/cli.ts search --location "Italy" --remote remote --jobage 14 --query "python backend" --format json

# Detail on a high-match job:
bun run .agents/skills/linkedin-search/cli/src/cli.ts detail "https://it.linkedin.com/jobs/view/...-4438202431" --format json
```

## Adapting Queries

`/scrape [focus_area]` → prioritize the matching category above and add a custom `--query "<focus_area>"`
using the default target flags. `/scrape broad` → run all four priority categories.

## Location & Date semantics

- **Location** is enforced server-side by `--location` and is re-checkable on each card's `location`
  field — but be **place-aware**: legitimate Italian metros come back as e.g. "Greater Milan
  Metropolitan Area" with no literal "Italy", so don't drop cards on a naive `contains("Italy")` test.
- **Remote-ness** is enforced only by `--remote remote` (`f_WT=2`); it never appears in `location`.
  Trust the flag; re-confirm from the `description` via `detail` if a specific listing looks off.
- **Date**: `--jobage 14` keeps results within the last 14 days. If a card's `date` is `null`, present
  it but flag "date unknown".
