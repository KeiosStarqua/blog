# Agents

## Project Overview

Personal blog for `blog.taquangkhoi.com`, built with **Astro 6** as a fully static site deployed to **Cloudflare Pages**. Content is authored in Markdown/MDX, typed with Zod schemas via Astro's Content Collections API. No database, no server-side API routes.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Astro 6.3.7 |
| Language | TypeScript (strict) + JavaScript |
| Content | Markdown (.md) / MDX (.mdx) |
| Package manager | pnpm |
| Deployment | Cloudflare Pages via Wrangler CLI |
| Image processing | `sharp` (via `astro:assets`) |
| Node requirement | >= 22.12.0 |

---

## Commands

| Command | What it does |
|---|---|
| `pnpm dev` | Local dev server |
| `pnpm build` | Static build to `dist/` |
| `pnpm preview` | Preview built output locally |
| `pnpm astro` | Direct Astro CLI access |

**Deploy:**
```
pnpm build && pnpx wrangler pages deploy dist
```

---

## Project Structure

```
src/
  assets/          # Images and self-hosted fonts (Atkinson)
  components/      # Reusable Astro components
  content/blog/    # Blog post .md/.mdx files — one file = one post
  layouts/
    BlogPost.astro # Shared post layout
  pages/
    index.astro    # Home
    about.astro    # About
    blog/
      index.astro       # Blog listing
      [...slug].astro   # Dynamic post route
    rss.xml.js          # RSS feed endpoint
  styles/global.css     # Global CSS (vanilla, BearBlog-inspired)
  consts.ts             # SITE_TITLE, SITE_DESCRIPTION
  content.config.ts     # Content collection Zod schema
public/
  legacy/          # Legacy static files
wrangler.jsonc     # Cloudflare Pages config (project: taquangkhoi-blog)
```

---

## Content Conventions

Blog posts live in `src/content/blog/`. The filename becomes the URL slug (`/blog/{filename-without-ext}/`).

**Required frontmatter** (enforced by Zod schema in `content.config.ts`):
```yaml
---
title: "Post Title"
description: "Short description"
pubDate: "2024-01-15"
# Optional:
updatedDate: "2024-02-01"
heroImage: "./path-to-image.jpg"
---
```

- `pubDate` is coerced from string to `Date`
- `heroImage` is processed by `astro:assets` — always use a relative path to an image in `src/`
- Posts are sorted by `pubDate` descending on the listing page

---

## Coding Conventions

- **Components:** `.astro` files with typed `interface Props` in the frontmatter fence
- **Styling:** Scoped `<style>` tags in `.astro` files; global tokens in `global.css` via CSS custom properties (`--accent`, `--gray`, `--black`, `--box-shadow`)
- **No CSS framework** — plain CSS only
- **No linter config** — no ESLint, Biome, or Prettier configured
- **Images:** Always go through `astro:assets` (`<Image />` component); never use raw `<img>` tags for local assets
- **Content loading:** Use `getCollection('blog')` from `astro:content`, never raw file imports for posts
- **TypeScript strict mode** — `strictNullChecks: true`, extends `astro/tsconfigs/strict`
- **bun/bunx** is not used here — this project uses `pnpm`

---

## Key Files

| File | Purpose |
|---|---|
| `src/consts.ts` | `SITE_TITLE` and `SITE_DESCRIPTION` globals |
| `src/content.config.ts` | Zod schema for blog collection |
| `astro.config.mjs` | Astro config — integrations (mdx, sitemap), font setup |
| `wrangler.jsonc` | Cloudflare Pages deployment config |
| `CNAME` | Custom domain: `blog.taquangkhoi.com` |

> **Note:** `astro.config.mjs` still has `site: 'https://example.com'` — update to `https://blog.taquangkhoi.com` if sitemap/canonical URLs need to be correct.

---

## No Test Infrastructure

There is no testing framework, no test files, and no test script. If adding tests, configure a framework first and add a `test` script to `package.json`.

---

## Commit Convention

Always use the `atomic-commits` skill to commit changes. Run `atomic-commits` as a skill when committing changes.
