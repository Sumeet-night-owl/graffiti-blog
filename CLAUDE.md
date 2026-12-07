**Helping a writer publish or edit a post?** Follow [AGENT_INSTRUCTIONS.md](AGENT_INSTRUCTIONS.md) and stop reading here. Its rules (only touch the post's folder, never merge) win for post work. The protocol below is for changes outside `src/content/posts/`.

## Docs protocol
- Before changing code, config, styles, scripts or workflows, read docs/gotchas.md and the ADRs for that area (docs/decisions/README.md).
- Never silently contradict an accepted ADR. If a change reverses one, stop and propose a new ADR that supersedes it (/adr).
- The blog owns no contracts and calls no API. It links to pages on the main site; docs/contracts/README.md lists them. If one of those pages moves, fix the link here in its own PR.
- After fixing a non-trivial bug (confusing root cause, regression, >1h), write a bug record (/bug). If the lesson is a rule, add one line to docs/gotchas.md linking the record.
- Code comments cite ADR IDs (e.g. "see BLOG-0003") or contract files, never plans or specs.
- Plans (docs/superpowers/plans/) are deleted when the work ships, after their decisions are extracted into ADRs. Specs are kept but frozen: add a banner "Shipped YYYY-MM-DD. Decisions now live in <ADR IDs>; this file is historical."
- Decisions that constrain another Graffiti repo are recorded as backend ADRs (BE-NNNN) in graffiti-backend/docs/decisions/.
- Do not create worth_flagging.md, bug lists, or loose root .md files. Use docs/bugs/, docs/gotchas.md, docs/debt.md, docs/runbooks/ or docs/research/. Root files that stay because people and tools rely on their paths: README.md, CONTRIBUTING.md (writers), AGENT_INSTRUCTIONS.md (writers' AI agents). templates/post-template.md also stays.
- **This repository is public.** Never put server hostnames, users, keys or production setup notes in docs. Those stay outside the repo (deploy/ is gitignored).
- Refer to other repos as plain text "graffiti-<repo>/path", not relative links.
