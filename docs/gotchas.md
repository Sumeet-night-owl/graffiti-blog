# Gotchas

Rules that are easy to break and expensive to get wrong. Read this before changing code. One line each, with a link to the ADR or bug record that explains it. Keep the list under ~15 lines.

- Never hard-code a root-relative path (`/tags/`, `/favicon.svg`); use `src/lib/urls.ts` helpers, or relative URLs in CSS. ([BLOG-0001](decisions/BLOG-0001-static-astro-site-under-blog-path.md))
- Don't change `site`, `base` or `trailingSlash` in `astro.config.mjs`: every published URL depends on them. ([BLOG-0001](decisions/BLOG-0001-static-astro-site-under-blog-path.md))
- Never rename a published post's folder: it's the URL, and there are no redirects. ([BLOG-0002](decisions/BLOG-0002-folder-is-the-slug-and-build-time-content-rules.md))
- Never loosen the schema or check scripts to make a post pass. ([BLOG-0002](decisions/BLOG-0002-folder-is-the-slug-and-build-time-content-rules.md))
- `draft: true` hides a post from the site, not from GitHub: this repo is public. ([BLOG-0003](decisions/BLOG-0003-drafts-are-hidden-not-private.md))
- Merging to `main` deploys to production; keep `main` green. ([BLOG-0004](decisions/BLOG-0004-merge-to-main-deploys.md))
- Keep deploy secrets out of the build job, and keep the deploy's build-output guards: `rsync --delete` removes live files. ([BLOG-0004](decisions/BLOG-0004-merge-to-main-deploys.md))
- Never commit server hostnames, users or setup notes; `deploy/` stays local. ([BLOG-0004](decisions/BLOG-0004-merge-to-main-deploys.md))
- Every text color must pass 4.5:1 contrast in every state; the main site's `#0275de` fails as text. ([BLOG-0005](decisions/BLOG-0005-brand-matches-main-site-wcag-aa.md))
- Keep `public/og-default.png` a 1200×630 PNG under that name. ([BLOG-0005](decisions/BLOG-0005-brand-matches-main-site-wcag-aa.md))
- Design changes never go in a post's pull request. ([BLOG-0006](decisions/BLOG-0006-writers-publish-by-pull-request.md))
