---
id: BLOG-0003
title: Drafts are validated but left out of production, and the repo is public, so drafts aren't private
status: accepted
date: 2026-11-04
area: content
linear:
repos: [blog]
supersedes:
superseded_by:
---
## Context
Writers sometimes want to merge a post now and publish later. This repository is public on GitHub.

## Decision
1. `draft: true` keeps a post off the website: in production builds drafts are removed from the content store after validation, so their pages and images never reach `dist/`, RSS or the sitemap. `npm run dev` shows them, labelled.
2. Drafts are still validated, so a broken draft fails the build like any post.
3. **A draft is not private.** Anything committed, including drafts, their images, and posts in open pull requests, is visible to anyone. Writers are warned (CONTRIBUTING.md), and agents must warn before committing anything that looks confidential, unannounced or personal (AGENT_INSTRUCTIONS.md, hard rule 3).

## Alternatives considered
Not recorded at the time. A private repo or a separate drafts store wasn't weighed in any record found.

## Consequences
- Unannounced work can't be staged in this repo, even as a draft.
- `src/content/posts/example-post/` is a draft kept as a Markdown showcase; it never ships.

## Assumptions
- The repository stays public.

## Revisit when
- The repo is made private, or writers need confidential drafts.

## References
- `src/content.config.ts:116-130`, `src/lib/posts.ts:16`, `CONTRIBUTING.md` ("Drafts are not private"), `AGENT_INSTRUCTIONS.md`
- commits: fa267d3, b45b8fb

## Revisions
