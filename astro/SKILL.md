---
name: astro
description: Builds and maintains Astro websites, including project setup, file-based routing and dynamic routes with getStaticPaths, layouts, content collections with schemas, Markdown and MDX, islands with client directives for React, Vue, Svelte or other UI frameworks, the astro:assets Image component, static and on-demand rendering with adapters, and deployment. Use when a user asks to create an Astro site or blog, add a content collection, fix hydration or client:load issues, optimize images in Astro, switch to server rendering, or deploy Astro to Vercel, Netlify, Cloudflare or a Node server.
---

# Astro

Builds fast content sites with Astro: static by default, interactive only where needed.

## When to use

- Blogs, docs, marketing and portfolio sites, content-heavy sites with some interactive parts.
- Moving a site from another static generator to Astro.

## When not to use

- Highly interactive apps where most of the page is client state; a client-side framework may fit better.

## Before you start

- Check the Astro version in `package.json`. APIs changed across majors (for example, content collections config moved to `src/content.config.ts` with loaders in Astro 5; older projects use `src/content/config.ts`). Read the matching docs and upgrade guide at docs.astro.build before editing.
- Node version: check Astro's docs for the supported range.
- Ask where it will be hosted and whether any page needs server rendering.

## Workflow

1. **Create:** `npm create astro@latest`. Run with `npm run dev`, build with `npm run build` (output in `dist/`), preview with `npm run preview`. Type-check with `npx astro check`.
2. **Routing.** Files in `src/pages/` become routes: `about.astro` is `/about`. Dynamic routes in static mode export `getStaticPaths`:
   ```astro
   ---
   import { getCollection, render } from 'astro:content';
   export async function getStaticPaths() {
     const posts = await getCollection('blog');
     return posts.map((post) => ({ params: { slug: post.id }, props: { post } }));
   }
   const { post } = Astro.props;
   const { Content } = await render(post);
   ---
   <h1>{post.data.title}</h1>
   <Content />
   ```
   (Astro 5 style. Older versions use `post.slug` and `post.render()`.)
3. **Content collections** (Astro 5), in `src/content.config.ts`:
   ```ts
   import { defineCollection, z } from 'astro:content';
   import { glob } from 'astro/loaders';
   const blog = defineCollection({
     loader: glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' }),
     schema: z.object({
       title: z.string(),
       pubDate: z.coerce.date(),
       draft: z.boolean().default(false),
     }),
   });
   export const collections = { blog };
   ```
   Schema errors fail the build, which catches bad frontmatter early.
4. **Layouts** are components in `src/layouts/` with a `<slot />`; set `<html lang>`, meta tags and canonical URLs there.
5. **Islands.** Add a framework with `npx astro add react` (or `vue`, `svelte`, `solid`, `preact`). Components render as static HTML unless given a directive:
   - `client:load` hydrate immediately; `client:idle` when the browser is idle; `client:visible` when scrolled into view; `client:media="(max-width: 768px)"`; `client:only="react"` skips server rendering.
   Use the lightest directive that works.
6. **Images.** `import { Image } from 'astro:assets'` with local images imported from `src/` for automatic sizing and formats. Remote images need their domains allowed in `astro.config.mjs` (`image.domains` or `image.remotePatterns`). Always set `alt`.
7. **Rendering mode.** Static is default. For on-demand pages, add an adapter (`npx astro add node`, `vercel`, `netlify` or `cloudflare`) and set `export const prerender = false` on those pages, or set `output: 'server'` in config. Check the docs for your version's options.
8. **Env variables.** Only variables prefixed `PUBLIC_` are exposed to client code. Newer versions offer typed env via `astro:env`; see the docs.
9. **SEO basics.** Add `site` in `astro.config.mjs`, then `npx astro add sitemap`. Add RSS with `@astrojs/rss` for blogs.
10. **Deploy.** Static: upload `dist/` or connect the repo to the host with build command `npm run build` and output `dist`. Server: follow the adapter's deploy guide.

## Checks / Common mistakes

- A component with no `client:` directive has no interactivity; event handlers do nothing.
- `window` or `document` in component frontmatter runs on the server and fails; move it into client code.
- Mixing old and new content collection APIs after an upgrade.
- Forgetting `site` breaks canonical URLs and sitemaps.
- Run `npm run build` and `npx astro check` before handing back; dev mode hides some errors.

## Output

Changed files with paths, commands to run, build output status, and deploy notes for the chosen host.
