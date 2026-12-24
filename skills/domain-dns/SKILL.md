---
name: domain-dns
description: Connects a domain from any registrar (GoDaddy, Namecheap, Cloudflare, Squarespace Domains, Porkbun and others) to any host (Vercel, Netlify, GitHub Pages, Shopify, Webflow, a VPS) by setting the right DNS records, including A, AAAA, CNAME, ALIAS or CNAME flattening at the apex, MX, TXT and CAA, or by changing nameservers, then checks propagation with dig and gets HTTPS working. Use when a user asks to point a domain to a website, connect a custom domain, fix a domain that does not load, set up www redirects, troubleshoot DNS propagation, or fix SSL certificate errors on a custom domain.
---

# Domain DNS

Points a domain at a host without breaking email, and gets HTTPS working.

## When to use

- Connecting a custom domain to a new host.
- Fixing "site not found", certificate errors or www vs non-www issues.

## When not to use

- Email sending authentication in depth (SPF, DKIM, DMARC policy design); handle separately, but do not delete existing email records here.

## Before you start

- Find where DNS is actually hosted (may differ from the registrar): `dig NS example.com +short`.
- Get the exact records the host asks for from the host's dashboard or docs. Do not guess IP addresses or targets; they differ by host and change.
- Export or screenshot the current DNS zone before changing anything. This is the rollback.
- Ask whether the domain has email (MX records) or other services (verification TXT records, subdomains) that must keep working.

## Two ways to connect

1. **Records only (usually safer):** keep DNS where it is and add the host's records.
2. **Nameserver change:** move DNS hosting to the new provider. Before switching, recreate every existing record there (especially MX, TXT, and subdomains). If DNSSEC is on, follow the providers' docs: remove or update the DS record at the registrar before or during the move, or the domain can stop resolving.

## Workflow

1. **Lower TTL** on records you will change (for example to 300 seconds) and wait out the old TTL if timing matters.
2. **Apex (example.com).** Use what the host specifies: A (and AAAA) records to given IPs, or an ALIAS, ANAME or flattened CNAME record if the DNS provider supports it. A plain CNAME at the apex is not allowed by the DNS standard when other records (like MX) exist there.
3. **www.** Usually a CNAME to the host's target. Decide which is primary (apex or www) and set the host to redirect the other.
4. **Subdomains** (app., blog., shop.): CNAME to the service's target.
5. **Verification records:** add TXT records the host requests, exactly as given. Some DNS dashboards append the domain automatically to the name field; enter `_vercel` not `_vercel.example.com` if so. Check by querying.
6. **Remove conflicts:** old A, AAAA or CNAME records for the same name (including registrar parking records) cause mixed results.
7. **Check:**
   ```
   dig +short example.com A
   dig +short www.example.com CNAME
   dig +short example.com MX
   dig @1.1.1.1 +short example.com A      # public resolver
   dig @<authoritative-ns> example.com A   # source of truth
   dig +trace example.com
   ```
   If the authoritative answer is right, remaining differences are caching, which clears as the TTL expires.
8. **HTTPS.** Most hosts issue a certificate (often Let's Encrypt) once DNS points to them; trigger or refresh it in the host's domain settings. If issuance fails, check for a CAA record that does not allow the host's certificate authority, and for proxies in front.
9. **Proxied DNS (for example Cloudflare's orange cloud):** traffic goes through the proxy, so the host may not see its own IPs. Follow the host's docs; some ask for DNS-only during verification. With Cloudflare proxy on, use SSL mode Full (strict) when the origin has a valid certificate, to avoid redirect loops.
10. **Test in a browser** in a private window: apex, www, http to https redirect, and a deep link.

## Checks / Common mistakes

- Editing records at the registrar when nameservers point elsewhere; changes have no effect.
- Deleting MX or TXT records during a nameserver move and breaking email.
- Duplicate A records from the old host.
- Trailing dots: some panels need the target with a trailing dot, some forbid it.
- Propagation is usually minutes to hours, bounded by TTLs; a "48 hours" wait is rarely needed if authoritative answers are correct.
- Expired domain or registrar lock issues: check the registrar status.

## Output

Before and after DNS records (table: type, name, value, TTL), dig results showing the authoritative answer, HTTPS status, and the rollback zone export.
