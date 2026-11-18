---
id: BLOG-0006
title: Writers publish through pull requests, by hand in github.dev or through an AI agent that only touches the post's folder
status: accepted
date: 2026-11-04
area: writing
linear:
repos: [blog]
supersedes:
superseded_by:
---
## Context
Writers are semi-technical. They shouldn't need to install anything or understand the codebase, and a mistake mustn't break the site.

## Decision
1. **Never commit to `main`.** Every post goes through its own branch (`post/<slug>`) and pull request, so the checks run and an owner reviews it. Writers and agents never merge.
2. Two supported paths:
   - **By hand** in the browser with github.dev, following [CONTRIBUTING.md](../../CONTRIBUTING.md).
   - **Through any AI coding agent**, told to "Read AGENT_INSTRUCTIONS.md and follow it", which then does every step: slug, folder, images, checks, preview, commit, push, pull request.
3. Agent hard rules (AGENT_INSTRUCTIONS.md): only touch `src/content/posts/<slug>/` unless the writer explicitly asks for design work; don't invent facts, quotes or numbers; warn before committing anything confidential (BLOG-0003); never commit secrets, `dist/`, `node_modules/`, `.astro/` or `deploy/`; never change scripts, config or the schema to make a check pass.
4. Design work uses the [brand design runbook](../runbooks/brand-design.md) and its own pull request, never a post's.

## Alternatives considered
Not recorded at the time. A CMS was ruled out by BLOG-0001.

## Consequences
- `CONTRIBUTING.md` and `AGENT_INSTRUCTIONS.md` stay at the repo root under those names: writers and their agents find them there.
- Changes to the writer workflow must update both files, and `templates/post-template.md` and the PR template if fields change.

## Assumptions
- Writers have GitHub accounts with push access to branches.

## Revisit when
- Writers outgrow the PR flow, or a CMS is adopted.

## References
- `CONTRIBUTING.md`, `AGENT_INSTRUCTIONS.md`, `templates/post-template.md`, `.github/pull_request_template.md`
- commits: 68f6c5b, 7089fe8

## Revisions
