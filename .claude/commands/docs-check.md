---
description: Check the current branch against ADRs, contracts and gotchas (read-only)
---
Read-only check. Don't edit any file.

1. Get the change set: `git diff main...HEAD --stat`, then the full diff, plus uncommitted changes.
2. Read `docs/gotchas.md`, `docs/decisions/README.md`, and the ADRs whose area matches the changed code. Read `docs/contracts/README.md` if links to the main site changed.
3. Report, with `path:line` for each:
   - **Contradictions:** a change that breaks an accepted ADR or a gotcha. Name the ADR and say whether a superseding ADR is needed.
   - **Broken dependencies:** a changed main-site URL in `src/consts.ts` that `docs/contracts/README.md` doesn't list, or a listed page that no longer exists.
   - **Public-repo leaks:** server hostnames, users, keys or production setup notes added anywhere in the diff.
   - **Missing records:** a non-trivial bug fix with no bug record; a new lasting decision with no ADR.
   - **Stale pointers:** code comments citing plans or specs instead of ADR IDs or contract files.
   - **Scatter:** new `worth_flagging.md`, bug lists, or loose root `.md` files.
4. End with a short verdict: clean, or the list of records to add (suggest `/adr` or `/bug`).
