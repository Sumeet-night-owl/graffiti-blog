---
id: BLOG-0005
title: The blog uses the main site's brand, held to WCAG 2.1 AA, with self-hosted fonts
status: accepted
date: 2026-11-04
area: design
linear:
repos: [blog]
supersedes:
superseded_by:
---
## Context
The blog should look like part of mygraffiti.ai while staying readable and accessible.

## Decision
1. The design follows the main site (graffiti-frontend `globals.css`, `Home.tsx`, `Logo.tsx`, `SiteFooter.tsx`): dark `#191919` theme, Figtree, the Graffiti logo, the site's header and footer pattern. Colors are CSS custom properties in `src/styles/global.css`, the only stylesheet.
2. **WCAG 2.1 AA everywhere:** text and link text at least 4.5:1 in every state; large text, focus outlines and UI borders at least 3:1; body links underlined; a visible `:focus-visible` ring; one `h1` per page; `prefers-reduced-motion` respected. Where the site's own color fails as text (`#0275de` is 3.85:1), the blog uses a passing variant (links `#6cb6f7`; the button darkens to `#0262ba` on hover).
3. Fonts are self-hosted (Figtree 400–700, SIL OFL) and loaded with relative URLs. No Google Fonts request.
4. Code blocks use Shiki's `github-dark-high-contrast` theme (every token at least 9.2:1).
5. `public/og-default.png` stays a **1200×630 PNG with that name**: `src/components/SEO.astro` hard-codes its size and infers its type from the extension.

## Alternatives considered
- **The site's exact colors as text.** Rejected where they fail contrast (see 2).

## Consequences
- A brand change on the main site isn't picked up automatically; it needs a blog PR (see the [brand design runbook](../runbooks/brand-design.md)).
- Design changes never go in a post's pull request (AGENT_INSTRUCTIONS.md).

## Assumptions
- The main site keeps the dark theme and Figtree.

## Revisit when
- The main site's brand changes.

## References
- `src/styles/global.css`, `src/layouts/BaseLayout.astro`, `src/components/SEO.astro`, `astro.config.mjs` (`shikiConfig`), `public/og-default.png`
- [brand design runbook](../runbooks/brand-design.md) ("Rules that must keep working")
- commit: c72c4aa

## Revisions
