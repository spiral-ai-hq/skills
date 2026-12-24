---
name: ahrefs-seo-research
description: Runs keyword, backlink and competitor research from live Ahrefs data (Ahrefs API v3 or the Ahrefs MCP server), with every number traced to the report and date it came from. Use when the user asks for "keyword gap", "content gap vs competitors", "who is outranking us", "new and lost backlinks", "Ahrefs research" or "competitor SEO analysis".
---

# Ahrefs SEO research

Use this when the user wants competitor, keyword-gap or backlink research and has Ahrefs access (API key or a connected Ahrefs MCP server).

## Inputs (ask once, in one message)

- Target domain and the mode to analyse it in: whole domain, a subdomain, or a path prefix.
- Up to three competitor domains. If the user has none, offer to pull them from `site-explorer/organic-competitors` and let them pick.
- Country (ISO 3166-1 alpha-2, e.g. `us`, `gb`, `de`) and the goal (traffic growth, a product category, link building).
- Brand terms for the target and each competitor (used to split brand from non-brand).

## Step 0: confirm the connection and the budget

1. Check what is connected. With an Ahrefs MCP server, list its tools and read each tool's input schema before the first call; do not write parameters from memory. With the REST API, the key must be in an environment variable (for example `AHREFS_API_KEY`); never ask the user to paste a key into chat. Requests go to `https://api.ahrefs.com/v3/...` with `Authorization: Bearer $AHREFS_API_KEY`.
2. Read the remaining quota: `GET /v3/subscription-info/limits-and-usage`. Report units left.
3. Estimate units for the plan before pulling anything. Ahrefs bills API units per row and per field returned, with a minimum charge per request; read the current cost rules on the "API units" page of the Ahrefs API docs and apply them to your plan (requests × limit × fields). Tell the user the estimate. If it exceeds about 10% of remaining units, or the user set a cap, stop and ask before going on.
4. Request only the fields you need (`select=`) and small `limit` values (start at 100 to 500 rows per domain). Filter server-side with `where=` (for example positions ≤ 20, volume ≥ 50) rather than pulling everything.

## Step 1: organic keywords and top pages per domain

For the target and each competitor:

- `GET /v3/site-explorer/organic-keywords` with `target`, `mode`, `country`, `date` (today, `YYYY-MM-DD`), `select=keyword,volume,keyword_difficulty,best_position,best_position_url,sum_traffic`, `order_by=sum_traffic:desc`.
- `GET /v3/site-explorer/top-pages` with `select=url,sum_traffic,keywords,top_keyword`.

Field names change between API versions: take them from the tool schema or the endpoint's docs page; if a requested field is rejected, read the error and fix the name, never guess a value.

Split each list into brand (contains any brand term, case-insensitive, also misspellings the user gives) and non-brand. All gap work uses non-brand only.

## Step 2: keyword gap

A keyword is a gap when **two or more competitors rank in the top 10** for it **and the target does not rank in the top 10** (or not at all). For each gap keyword record: keyword, volume, KD, each competitor's position and ranking URL, the target's position if any.

Rank gaps by volume × (number of competitors ranking) and drop terms that do not fit the user's goal; say how many you dropped and why. Group by topic (shared head term or the competitor URL they rank with) so the user sees content opportunities, not a word list.

## Step 3: new and lost referring domains (last 90 days)

- Use `site-explorer/refdomains` (or `all-backlinks`) with the `history` parameter set to a window starting 90 days before today, selecting first-seen, last-seen and lost-status fields as named in the schema.
- New: first seen inside the window. Lost: last seen inside the window and marked lost.
- For each lost link, check whether the linking page still exists: fetch it (HTTP HEAD or GET, follow redirects) and record the status code. A lost link on a page that still returns 200 is a recoverable link (the link was removed or changed): flag it first. Lost because the page 404s or redirects elsewhere is lower priority.
- Add the domain rating of each referring domain so the user can sort by value.

## Rules

- Never estimate a missing metric. If volume, KD, traffic or DR is absent, write `unknown` and name the report that would give it (for example "Keywords Explorer › Overview for country=us").
- Every number in the output carries its source: endpoint or report name and the `date` used.
- Ahrefs traffic and volume are modelled estimates; say so once in the output. Where the user has Google Search Console, prefer its clicks for their own site.
- Do not run backlink outreach or contact anyone; produce lists only.

## Output

```
# Ahrefs research: <target> vs <competitors> · <country> · data date <YYYY-MM-DD>
API units used: <n> (estimate was <n>)

## Keyword gap (non-brand, top 10)
| Topic | Keyword | Volume | KD | Comp A pos/URL | Comp B pos/URL | Comp C pos/URL | Target pos | Source |

## Links: new and lost referring domains (last 90 days)
| Referring domain | DR | Status (new/lost) | Date | Linking page | Page status now | Target URL | Source |

## Five actions (ranked)
1. <action> — why: <numbers> — source: <report, date>
...

Unknowns: <metric — report that would give it>
```
