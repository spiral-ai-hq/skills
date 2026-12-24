---
name: deploy-anywhere
description: Deploys a web app to a host such as Vercel, Netlify, Cloudflare Pages or Workers, Render, Railway, Fly.io, a container platform or a plain VPS, by working out the build command and output, static versus server needs, build-time versus runtime environment variables, ports and health checks, database migrations, custom domains and a tested rollback path. Use when a user asks how to deploy or host a Next.js, React, Vite, Node, Python or full-stack app, fix a failing deploy, set environment variables in production, roll back a bad release, or move an app to another host.
---

# Deploy Anywhere

Gets a web app running on a host the user chooses, with settings that match how the app is built, and a way back if a release goes wrong.

## When to use

- First deployment of an app, or moving hosts.
- A build that works locally but fails on the host.
- Setting up environment variables, domains and rollbacks.

## When not to use

- Large multi-service infrastructure, Kubernetes design or compliance-driven hosting; those need dedicated planning.

## Before you start

- Read the project: `package.json` scripts and framework, `Dockerfile`, `requirements.txt` or `pyproject.toml`, existing host config (`vercel.json`, `netlify.toml`, `wrangler.toml`, `fly.toml`, `render.yaml`).
- Ask which host and which account. Plans, limits and pricing differ; point the user to the host's pricing page rather than quoting.
- CLI commands and flags change; confirm with the host's current CLI docs before running.
- Get secrets from the user through the host's dashboard or CLI, never in chat logs or committed files.

## Workflow

1. **Classify the app.**
   - Static output (Vite, Astro static, plain HTML): build command plus output folder (`dist`, `build`, `out`). Any static host works.
   - Framework with server features (Next.js with SSR or API routes, Remix, SvelteKit, Nuxt): needs a host or adapter that supports it.
   - Long-running server (Express, FastAPI, Django) or background workers: needs a server or container host (Render, Railway, Fly.io, a VPS).
2. **Confirm the build locally** with a clean install: `npm ci && npm run build` (or the project's equivalent). Fix errors here first.
3. **Environment variables.**
   - List every variable the code reads.
   - Build-time vs runtime: client-exposed variables (`NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`) are baked into the bundle at build. Changing them needs a rebuild.
   - Set them per environment (preview vs production) in the host dashboard or CLI, for example `vercel env add NAME production`, `netlify env:set NAME value`, `fly secrets set NAME=value`, `npx wrangler secret put NAME`.
4. **Server settings.** Listen on the port the host provides (often `process.env.PORT`) and on `0.0.0.0`, not `localhost`. Add a health check route if the host supports one. Set the Node or Python version explicitly (`engines` in `package.json`, `.nvmrc`, or the host's setting).
5. **Database migrations.** Run them as a release step before new code takes traffic, and make them backward compatible so a rollback still works.
6. **Deploy.** Examples:
   - Vercel: `vercel` (preview), `vercel --prod`.
   - Netlify: `netlify deploy` (draft), `netlify deploy --prod`.
   - Cloudflare Pages: `npx wrangler pages deploy dist`.
   - Fly.io: `fly launch` once, then `fly deploy`.
   - Git-connected hosts (Render, Railway, others): push to the connected branch.
   Prefer a preview deploy first, then promote.
7. **Domain.** Add the custom domain in the host, set the DNS records it lists, wait for HTTPS.
8. **Verify.** Load key pages, run the main flow, check server logs for errors, check that the right environment variables are in use (without printing secrets).
9. **Rollback path.** Know it before you need it:
   - Vercel: promote a previous deployment or `vercel rollback`.
   - Netlify: publish a previous deploy from the Deploys list.
   - Cloudflare Workers: `npx wrangler rollback`.
   - Fly.io: `fly releases` to find a previous image, then deploy that image.
   - Git-based: revert the commit and redeploy.
   Write down the exact steps for the chosen host.

## Checks / Common mistakes

- Case-sensitive file paths that work on macOS fail on Linux builds.
- Missing env vars at build time produce a site that builds but calls `undefined` URLs.
- Committed `.env` files; remove and rotate any exposed secrets.
- Serverless function timeouts and size limits; check the host's limits docs.
- SPA routes returning 404 on refresh; add the host's rewrite to `index.html`.

## Output

Host settings (build command, output directory, runtime version), the env var list (names only), deploy commands used, live URL, verification results, and written rollback steps.
