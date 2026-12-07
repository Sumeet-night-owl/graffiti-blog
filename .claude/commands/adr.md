---
description: Write a new ADR (BLOG-NNNN) from this conversation and the code
argument-hint: <title>
---
Write an Architecture Decision Record titled: $ARGUMENTS

1. Find the next free ID: list `docs/decisions/BLOG-*.md` and take the highest number + 1, zero-padded to 4 digits (BLOG-0001, BLOG-0002, ...).
2. Copy `docs/_templates/adr.md` to `docs/decisions/BLOG-NNNN-<short-kebab-slug>.md`. Fill the frontmatter: `date` is today, `area` is one of the listed values, `repos` is `[blog]`, `linear` is the GRA ID if there is one. If the decision also constrains another Graffiti repo, stop and tell the user: it belongs in graffiti-backend as a BE ADR.
3. Fill every section from this conversation and the code. Cite `path:line` and commit hashes under References.
   - **Alternatives considered:** only alternatives that were actually discussed or recorded, each with why it was rejected. If none were, write "Not recorded at the time." Don't invent alternatives.
   - **Assumptions:** checkable statements (for example "production runs a replica set"). If one is already false, set `status: needs-review` and say which.
4. If it supersedes an ADR: set `supersedes: BLOG-XXXX` here, and in the old file set `status: superseded` and `superseded_by: BLOG-NNNN`. Update both rows in the index.
5. Add a row to the table in `docs/decisions/README.md` (ID | title | status | area | date). Keep proposed and needs-review rows at the top.
6. If code comments should point at this decision, suggest "see BLOG-NNNN" comments; don't add them unless asked.

Status is `proposed` unless the user says the decision is already made and in force.
