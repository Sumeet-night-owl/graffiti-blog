---
id: BLOG-0001
title: The blog is a static Astro site of Markdown files, served under mygraffiti.ai/blog/
status: accepted
date: 2026-11-02
area: content
linear:
repos: [blog]
supersedes:
superseded_by:
---
## Context
Graffiti needed a blog on its own domain that writers can add to without engineering help, and that costs nothing to run.

## Decision
1. A standalone Astro site with static output: no adapter, no server-side rendering, no CMS, no database. Posts are Markdown files in this repo.
2. It is served at `https://mygraffiti.ai/blog/`: `astro.config.mjs` sets `site: 'https://mygraffiti.ai'`, `base: '/blog'` and `trailingSlash: 'always'`.
3. Every internal URL is built with the base-aware helpers in `src/lib/urls.ts` (`withBase`, `postPath`, `tagPath`). Root-relative paths such as `/tags/` are never hard-coded. CSS references files by relative path so Astro rewrites them under `/blog/_astro/`.
4. Links to the main site use the absolute URLs in `src/consts.ts` (`MAIN_SITE_URL`, `PRIVACY_URL`, `TERMS_URL`).
5. `scripts/check-links.mjs` scans the built `dist/` for any internal link outside `/blog/` and fails the build checks.

## Alternatives considered
Not recorded at the time.

## Consequences
- The blog shares the domain with the web app, so the server must route `/blog/` to the blog's files (BLOG-0004).
- Changing `site`, `base` or `trailingSlash` breaks every published URL, the RSS feed and the sitemap.
- No comments, search or personalization without adding a service.

## Assumptions
- The web app never claims a route under `/blog/`.

## Revisit when
- The blog needs dynamic features, or moves to its own subdomain.

## References
- `astro.config.mjs`, `src/lib/urls.ts`, `src/consts.ts`, `scripts/check-links.mjs`, `README.md` ("URLs")
- commit: fa267d3

## Revisions
