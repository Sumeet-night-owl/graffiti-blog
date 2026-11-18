# Decisions (ADRs)

One file per decision: `BLOG-NNNN-short-slug.md`, from [the template](../_templates/adr.md). Create one with `/adr <title>`.

Status values:
- `proposed`: not decided yet.
- `accepted`: in force.
- `needs-review`: an assumption no longer holds.
- `superseded`: replaced; see `superseded_by`.

Open and needs-review rows are listed first.

| ID | Title | Status | Area | Date |
|---|---|---|---|---|
| [BLOG-0001](BLOG-0001-static-astro-site-under-blog-path.md) | The blog is a static Astro site of Markdown files, served under mygraffiti.ai/blog/ | accepted | content | 2026-11-02 |
| [BLOG-0002](BLOG-0002-folder-is-the-slug-and-build-time-content-rules.md) | Each post is one folder whose name is its permanent slug; content rules fail the build | accepted | content | 2026-11-02 |
| [BLOG-0003](BLOG-0003-drafts-are-hidden-not-private.md) | Drafts are left out of production, but the repo is public, so drafts aren't private | accepted | content | 2026-11-04 |
| [BLOG-0004](BLOG-0004-merge-to-main-deploys.md) | Every PR must pass Validate blog; merging to main deploys with guarded rsync | accepted | deploy | 2026-11-04 |
| [BLOG-0005](BLOG-0005-brand-matches-main-site-wcag-aa.md) | The blog uses the main site's brand, held to WCAG 2.1 AA, with self-hosted fonts | accepted | design | 2026-11-04 |
| [BLOG-0006](BLOG-0006-writers-publish-by-pull-request.md) | Writers publish through pull requests, by hand or through an AI agent limited to the post's folder | accepted | writing | 2026-11-04 |

Decisions that also constrain another Graffiti repo are backend ADRs, listed in graffiti-backend/docs/decisions/README.md.
