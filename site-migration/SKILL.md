---
name: site-migration
description: Plans and runs a website move between platforms or hosts, such as WordPress, Squarespace, Wix, Webflow, Shopify or a static site generator, keeping design, content and URLs intact, with a full URL inventory, content export, a 301 redirect map, SEO metadata carryover, DNS cutover and post-launch checks in Google Search Console. Use when a user asks to migrate or replatform a site, move from WordPress to another CMS, keep search rankings during a redesign, build a redirect map, or check a migration for broken links.
---

# Site Migration

Moves a site to a new platform without losing pages, links or search traffic.

## When to use

- Changing CMS or site builder, or moving to a static site.
- Restructuring URLs during a redesign.
- Changing domains (with extra steps below).

## When not to use

- A simple hosting move with the same files and URLs; that is mostly a DNS change.

## Before you start

- Access to: the old platform admin, the new platform, DNS for the domain, Google Search Console and analytics.
- Export options differ by platform and change over time. Check each platform's current export docs. For example, WordPress has Tools > Export (WXR XML) and the REST API (`/wp-json/wp/v2/posts`); hosted builders may export only some content types or none.
- Agree on the launch window and who can roll back.
- Customer or member data (forms, orders, accounts) is personal data: move it only with the platform's own tools, keep exports local, and delete temporary copies afterward.

## Workflow

1. **Inventory every URL.** Combine:
   - The XML sitemap(s).
   - A crawl of the live site (for example Screaming Frog, or `wget --spider -r -nd -o crawl.log https://example.com`).
   - Top landing pages from analytics and Search Console (Pages report), and pages with backlinks.
   Save as a spreadsheet: URL, status, title, meta description, canonical, H1, traffic, backlinks.
2. **Export content** with the old platform's tools. Download images and files. Record per page: title, meta description, Open Graph tags, structured data, alt text, publish dates, authors.
3. **Map URLs.** Add a "new URL" column. Keep the same paths when the new platform allows. Every old URL maps to the closest equivalent page, not the home page. Note platform-forced patterns (for example required prefixes for blog posts or products).
4. **Build the new site** on a staging URL blocked from indexing (password or `noindex`). Match templates and design; carry over metadata and alt text.
5. **Implement redirects** as 301s on the new platform, using its redirect manager or config, for example:
   - Netlify `_redirects`: `/old-path  /new-path  301`
   - Vercel `vercel.json`: `"redirects": [{ "source": "/old", "destination": "/new", "permanent": true }]` (check Vercel docs for status code details)
   - nginx: `location = /old { return 301 /new; }`
   - Apache `.htaccess`: `Redirect 301 /old /new`
   Avoid chains (A to B to C) and loops.
6. **Pre-launch checks on staging:** internal links point to new URLs, forms work, analytics and consent tags installed, favicons, 404 page, `robots.txt` and sitemap ready (without the staging block).
7. **Cut over.** Lower DNS TTL a day or more ahead. Switch DNS or connect the domain. Keep the old site available until checks pass.
8. **Post-launch checks:**
   - Run every old URL from the inventory: each must return 301 then 200 on the right page. `curl -sIL https://example.com/old | grep -E "^HTTP|^location"` per URL, or a list crawl.
   - Remove the staging `noindex`; confirm with View Source.
   - Submit the new sitemap in Search Console; for a domain change, also use Search Console's Change of Address tool.
   - Watch Search Console coverage and 404 reports, and analytics traffic, for several weeks.

## Checks / Common mistakes

- Forgetting images, PDFs and other files that have their own URLs and backlinks.
- Trailing slash and case differences creating duplicate or broken URLs.
- Leaving `noindex` on after launch.
- Redirecting everything to the home page, which search engines may treat as soft 404s.
- Losing email by changing nameservers without copying MX and TXT records.
- Some traffic dip after a move can happen; large or lasting drops need investigation.

## Output

The URL inventory and redirect map (spreadsheet), the redirect config, a launch checklist with owners, and a post-launch report: URLs tested, failures fixed, open issues.
