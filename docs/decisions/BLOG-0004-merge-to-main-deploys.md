---
id: BLOG-0004
title: Every pull request must pass Validate blog, and merging to main deploys automatically with guarded rsync
status: accepted
date: 2026-11-04
area: deploy
linear:
repos: [blog]
supersedes:
superseded_by:
---
## Context
Writers publish by merging a pull request, so checks must run first and deploying must need no engineer.

## Decision
1. `.github/workflows/pr-checks.yml` runs **Validate blog** on every pull request into `main`: `npm ci`, post file check, image size check, `astro check`, build, link check. It should be a required status check on `main`.
2. `.github/workflows/deploy.yml` runs on every push to `main` (and by hand): a **build** job runs the same checks and uploads `dist/`; a separate **deploy** job, which only runs for `refs/heads/main` in the `production` environment, syncs it to the server with rsync over SSH.
3. Guards:
   - the build job has no environment and no deploy secrets, so npm packages never run next to the SSH key;
   - the deploy refuses an incomplete build (missing `index.html`, `404.html`, `rss.xml`, `sitemap-index.xml` or `_astro/`) or one nested a level too deep (`dist/blog/`), because `rsync --delete` would remove live files;
   - the target path is fixed and checked; `--delete` acts only inside it;
   - the server's host key is always verified (`StrictHostKeyChecking=yes`); the key file is removed afterwards;
   - one deploy at a time; a running deploy is never cancelled.
4. The server and nginx setup are kept **outside this public repo**. Only the deploy path and the names of the secrets appear in the workflow.

## Alternatives considered
- **Manual deploys only.** The first version (f981904) needed "Run workflow". Replaced by deploy-on-push (f4a8df6) once a manual deploy and the go-live succeeded; the manual trigger stays for re-deploys.

## Consequences
- Merging a post publishes it within minutes (unless `draft: true`).
- A broken `main` blocks deploys until fixed; the live site keeps the last good build.
- Rebuilding the server needs the founder's local setup notes, not this repo.

## Assumptions
- The `production` environment allows only `main` and holds `DEPLOY_SSH_KEY`, `DEPLOY_HOST`, `DEPLOY_USER` and `DEPLOY_KNOWN_HOSTS`.
- "Validate blog" is set as a required check on `main` (not verifiable from the repo).

## Revisit when
- The blog moves host, or deploys need preview environments.

## References
- `.github/workflows/pr-checks.yml`, `.github/workflows/deploy.yml`
- commits: 68f6c5b, f981904, f4a8df6

## Revisions
