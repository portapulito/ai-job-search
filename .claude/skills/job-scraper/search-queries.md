# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Search Sites

<!-- SETUP NOTE: this user is based in Italy and remote-first, not Denmark. The
Danish portals (jobindex.dk, karriere.dk, jobfinder.dk, akademikernes.dk) that
ship as this framework's default are not relevant and have been dropped.
Revisit if the user names specific Italian/EU portals they want added
(e.g. Indeed.it, InfoJobs.it). -->

<!-- 2026-07-06: two full scrape runs (all 4 priority categories, 11 listings
verified via WebFetch) found 0 open positions via `site:linkedin.com/jobs` -
every single one was closed, a dead link, or redirected to an unrelated
"expired_jd_redirect" page. Google's index of LinkedIn job IDs skews heavily
stale. Demoted LinkedIn to secondary; remote-focused boards below tend to
show live posting dates and are less polluted by stale cached listings. -->

Primary (remote-focused boards, check these first):
- **weworkremotely.com** - long-running remote job board, categorized by role
- **remoteok.com** - remote tech jobs, listings show live posting dates
- **wellfound.com** (formerly AngelList Talent) - startup-focused; many GenAI/agentic AI startups post directly here

Secondary:
- **linkedin.com/jobs** - only fall back to this if the primary boards return too few hits. Always fetch-and-verify before presenting - see note above.

Tertiary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies (none identified yet)

## Query Categories

Queries are grouped by priority. Run the primary-board queries first; only add the LinkedIn query if those come up short. Each query targets remote roles since the candidate is remote-first, open to on-site a few days/month but not relocation.

### Priority 1: Agentic AI / GenAI Engineer

These match the strongest and most desired career direction.

```
site:weworkremotely.com "AI Engineer" OR "GenAI" OR agentic
site:remoteok.com "Agentic AI" OR "GenAI Developer"
site:wellfound.com "Agentic AI Engineer" OR "GenAI Developer"
site:linkedin.com/jobs "Agentic AI Engineer" remote
```

### Priority 2: Domain Expertise (RAG, MCP, Multi-Agent)

These match domain expertise.

```
site:weworkremotely.com "RAG" OR "LangGraph" OR "multi-agent"
site:remoteok.com "RAG" OR "LangChain" OR "Model Context Protocol"
site:wellfound.com "RAG" OR "LangGraph"
site:linkedin.com/jobs "Google ADK" OR "LangChain" remote
```

### Priority 3: Platform Engineering / AI Consulting

Adjacent roles to pivot into.

```
site:weworkremotely.com "Platform Engineer" LLM
site:remoteok.com "AI Consultant" OR "Platform Engineer" LLM
site:wellfound.com "Platform Engineer" AI
```

### Priority 4: Broader Technical

Wider net for general technical roles.

```
site:weworkremotely.com "Python Developer" FastAPI
site:remoteok.com "Backend Engineer" Python
site:wellfound.com "Backend Engineer" AI
```

## Location Filter

The candidate is remote-first. Define acceptable areas:
- Fully remote (any location): PASS
- Remote with on-site presence required only a few days per month: PASS
- Remote with frequent on-site (weekly+) or full relocation required: FLAG (discuss with user)
- No remote option (full-time on-site only): FAIL (deal-breaker)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
