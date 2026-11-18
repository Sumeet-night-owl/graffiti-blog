---
id: BLOG-0002
title: Each post is one folder whose name is its permanent slug, and content rules fail the build
status: accepted
date: 2026-11-02
area: content
linear:
repos: [blog]
supersedes:
superseded_by:
---
## Context
Writers are semi-technical and edit Markdown in the browser or through an AI agent. Mistakes (a wrong date, a misplaced file, a huge image) must be caught before publishing, with a message that names the file.

## Decision
1. Every post is `src/content/posts/<slug>/index.md`, with its images in the same folder, referenced by relative path. `scripts/check-post-files.mjs` rejects any other layout.
2. The folder name is the slug, unchanged: lowercase kebab-case (`POST_SLUG_PATTERN`) and not a reserved name (`RESERVED_SLUGS`: `tags`, `rss.xml`, `404`, `500`, `index`, sitemap files, `og-default.png`, `_astro`, `_image`). **A published post's folder is never renamed**, because that changes its URL.
3. Frontmatter is validated by a Zod schema in `src/content.config.ts`:
   - required `title`, `description`, `author`, `pubDate`;
   - `pubDate` and `updatedDate` are real calendar dates in `YYYY-MM-DD` form, checked on the raw frontmatter so YAML can't roll `2026-02-30` over; shown in UTC;
   - `heroImageAlt` is required when `heroImage` is set;
   - tags are grouped by slug (`AI` and `ai` share a page) and each needs a letter or digit.
4. Every post image is at most 1 MB (1,000,000 bytes), checked by `scripts/check-image-sizes.mjs`.
5. Any violation fails the build with an error naming the file.

## Alternatives considered
Not recorded at the time.

## Consequences
- Editing a published post means editing in place and setting `updatedDate`; there are no redirects for renamed slugs.
- Changing the schema or the check scripts affects every post at once; writers and their agents must never change them to make a check pass (AGENT_INSTRUCTIONS.md, BLOG-0006).

## Assumptions
- Posts stay in Git; nothing generates them elsewhere.

## Revisit when
- Slugs need to change after publishing (would need redirects), or posts need non-image media.

## References
- `src/content.config.ts`, `src/consts.ts`, `scripts/check-post-files.mjs`, `scripts/check-image-sizes.mjs`, `templates/post-template.md`, `CONTRIBUTING.md`
- commits: fa267d3, 68f6c5b

## Revisions
