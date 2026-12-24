---
name: hreflang-map
description: Builds and validates a complete hreflang map for a multi-language or multi-country site, checking return links, self-references, ISO 639-1 and ISO 3166-1 codes, x-default and target status, then generates the XML sitemap or head tags. Use when the user asks to "fix hreflang", "set up hreflang", "international SEO", "audit our language versions" or "generate an hreflang sitemap".
---

# Hreflang map

Use this when a site serves the same pages in several languages or countries and needs a correct, complete set of hreflang annotations.

## Inputs

- Every locale URL. Sources, best first: CMS export with a shared page ID per translation; XML sitemaps per locale; a crawl export (Screaming Frog "hreflang" tab or any crawler with status, canonical and meta robots columns).
- How locales map to URLs (e.g. `/en-gb/`, `de.example.com`, `example.fr`).
- The site's stack (CMS, CDN, whether non-HTML files such as PDFs need hreflang).
- Which locale is the fallback for unmatched users (for x-default), if any.

If there is no shared page ID, ask how translations are matched; only fall back to matching on path after the locale prefix, and list every group matched that way for the user to confirm.

## Step 1: build equivalence groups

One group = one page in all its language/region versions. Record per URL: group ID, hreflang value, URL, HTTP status, final URL after redirects, canonical, meta robots / X-Robots-Tag.

Fetch status and headers without following redirects first (`curl -sI -o /dev/null -w '%{http_code} %{redirect_url}\n' URL`), then read the canonical and robots meta from the HTML. Rate-limit to about 2 requests per second unless the user owns the server and says otherwise.

## Step 2: validate each group

Code rules (Google Search Central, "Tell Google about localized versions of your page"):

- Language: ISO 639-1 two-letter code, required (`en`, `de`, `pt`).
- Optional script: ISO 15924 (`zh-Hant`, `zh-Hans`, `sr-Latn`).
- Optional region: ISO 3166-1 alpha-2, after the language (`en-GB`, `fr-CA`). UN M.49 area codes such as `es-419` are not supported by Google: list country codes instead. Region alone (`gb`) is invalid. Common errors: `en-UK` (must be `en-GB`), `jp` (language is `ja`), `en_US` (underscore), `eu` as a region.
- `x-default`: at most one per group, optional but recommended; it points to the fallback/selector page.

Annotation rules:

1. **Self-reference**: every URL lists itself.
2. **Return links**: if A lists B, B must list A with the same hreflang values. Missing return link = the pair is ignored.
3. **One URL per hreflang value** per group; no duplicate values pointing to different URLs.
4. **Targets must be canonical, indexable, 200**: flag targets that redirect (3xx), return 4xx/5xx, carry noindex, or have a canonical pointing to another URL.
5. **Absolute URLs** with protocol.
6. **Consistent URL form**: trailing slash, protocol and host exactly as the canonical.

## Step 3: choose one delivery method

- **HTML `<link rel="alternate" hreflang>` in `<head>`**: fine for under about 10 locales and when templates are easy to change.
- **HTTP `Link:` header**: needed for non-HTML files (PDF).
- **XML sitemap with `xhtml:link`**: best for many locales or when templates are hard to change.

Use one method. If the site already mixes methods, recommend removing the others to avoid conflicting signals.

## Step 4: generate

Sitemap form (every URL in the group repeats the full set, including itself):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"
        xmlns:xhtml="http://www.w3.org/1999/xhtml">
  <url>
    <loc>https://example.com/en-gb/pricing/</loc>
    <xhtml:link rel="alternate" hreflang="en-GB" href="https://example.com/en-gb/pricing/"/>
    <xhtml:link rel="alternate" hreflang="de-DE" href="https://example.com/de-de/preise/"/>
    <xhtml:link rel="alternate" hreflang="x-default" href="https://example.com/pricing/"/>
  </url>
</urlset>
```

Head form: `<link rel="alternate" hreflang="de-DE" href="https://example.com/de-de/preise/" />`, one line per version, same set on every page in the group.

Exclude from the generated map any URL that failed rule 4, and list it in the errors. Keep each sitemap file under 50,000 URLs and 50 MB uncompressed (sitemaps.org protocol). Validate the XML parses (`python3 -c "import xml.etree.ElementTree as E;E.parse('hreflang.xml')"`).

## Output

```
# Hreflang audit: <site> · <n> groups · <n> URLs · <n> locales

## Errors by severity
| Severity | Rule | Group | URL | hreflang | Problem | Fix |
Severity: Critical = invalid code, missing return link, target non-200/noindex/canonicalised elsewhere;
High = missing self-reference, duplicate value, more than one x-default; Medium = no x-default, relative URL, URL-form mismatch.

## Groups missing a locale
| Group | Present locales | Missing locales |

## Generated map
File: hreflang-sitemap.xml (or head-tags per template) · Method: <chosen> · Why: <one line>
```
