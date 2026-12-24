---
name: scraping-compliance
description: Checks whether and how a website may be scraped before any crawling starts. Reads robots.txt under RFC 9309, reviews the terms of use, looks for an official API or data export, sets polite rate limits and a clear user agent, and flags personal data rules (GDPR, CCPA and similar) and login or paywall issues. Use when someone asks to scrape a site, crawl pages, collect data from a website, build a web scraper, or asks whether scraping a site is allowed.
---

# Scraping Compliance Check

Runs a pre-scrape check and sets rules for a polite crawler. This is a practical checklist, not legal advice.

## When to use / When not to use

- Use before writing or running any scraper or crawler, and when a scrape gets blocked.
- Not a substitute for a lawyer. Commercial scraping, scraping personal data, getting around blocks, or a site that forbids scraping in its terms all need review by a qualified lawyer in the relevant country.

## Before you start

Ask:
- The site, the exact pages or data wanted, and how often.
- The purpose (personal research, internal analysis, a product, resale) and the country the user and the site are in.
- Whether the data includes people: names, emails, photos, profiles, reviews with usernames.
- Whether a login, paid account or API key is involved.

## Workflow

1. **Look for an official route first.** Check for a public API, data downloads, RSS feeds, sitemaps or a data licensing page. If one exists, use it and follow its terms and rate limits.
2. **Read robots.txt.** Fetch `https://<host>/robots.txt` for each host (subdomains have their own file).
   - Find the group matching your user agent, else `User-agent: *`.
   - Apply `Disallow` and `Allow`; the most specific (longest) matching rule wins.
   - `Crawl-delay` is not part of RFC 9309; honor it anyway as a courtesy.
   - Note any `Sitemap:` lines.
   - If robots.txt returns 4xx, treat as no restrictions per RFC 9309; if 5xx or unreachable, treat as full disallow until it loads.
   - Python: `urllib.robotparser.RobotFileParser` handles the basics; check its edge cases against the RFC for long or unusual files.
3. **Read the terms of use.** Search for scraping, crawling, robots, automated access, data mining, and commercial use. Quote the relevant clauses back to the user. If the terms forbid it, stop and say so; the user needs legal review before going on.
4. **Check access controls.** Do not scrape behind logins, paywalls or CAPTCHAs, and do not bypass IP blocks, rate limits or bot detection. These raise legal risk in many countries and breach most terms.
5. **Check personal data.** If the data identifies people:
   - Laws such as the EU and UK GDPR and California's CCPA can apply even to public data. A lawful basis, purpose limits, minimization and retention limits are needed.
   - Collect only the fields needed. Skip sensitive categories.
   - Store results locally and securely; never paste scraped personal data into third-party tools or chats.
   - Recommend a privacy review before any personal data scrape.
6. **Check copyright and database rights.** Facts are treated differently from articles, images and reviews. Republishing scraped content can infringe copyright, and the EU has a separate database right. Flag for legal review if the user plans to republish.
7. **Set crawl rules.**
   - User agent naming the bot and a contact URL or email, for example `ExampleResearchBot/1.0 (+https://example.com/bot)`.
   - One request at a time per host, with a delay (a few seconds is a common default; use `Crawl-delay` if larger).
   - Back off on 429 and 503; honor `Retry-After`.
   - Stop on repeated 403s; do not rotate IPs or user agents to evade.
   - Cache pages and use conditional requests (`If-Modified-Since`, `ETag`) on repeat runs.
   - Run at off-peak hours for small sites.
8. **Record the decision.** Write down the robots.txt snapshot date, the terms clauses read, the purpose, the data fields and the crawl settings.

## Checks / Common mistakes

- Treating robots.txt as the only rule; terms and law also apply.
- Assuming public means free to use.
- Ignoring subdomains and their own robots.txt.
- Parallel requests that look like an attack to a small site.
- Keeping personal data longer than the purpose needs.
- Calling the result legal clearance. It is a risk check.

## Output

- A short report: official alternatives found, robots.txt rules for the target paths, terms of use clauses quoted, personal data and copyright flags, a go / stop / needs legal review call, and the crawl settings to use.
- A clear statement that this is not legal advice and which points need a lawyer.
