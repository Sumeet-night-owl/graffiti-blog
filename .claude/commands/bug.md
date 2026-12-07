---
description: Write a bug record (BLOG-BUG-NNNN) for the fix on this branch
argument-hint: <linear-id>
---
Write a bug record for Linear issue $ARGUMENTS, from the current fix.

1. Read the fix: `git diff main...HEAD` plus any uncommitted changes, and the tests that were added or changed.
2. Find the next free ID: list `docs/bugs/BLOG-BUG-*.md` and take the highest number + 1, zero-padded to 4 digits.
3. Copy `docs/_templates/bug.md` to `docs/bugs/BLOG-BUG-NNNN-<short-kebab-slug>.md`. Set `linear: $ARGUMENTS` (required for new bugs), `reported`, and `fixed` (today if the fix is on this branch). If the fix depends on or changes a decision, set `related_adr`.
4. Fill every section:
   - **Root cause:** the actual mechanism, not the symptom.
   - **Fix:** the commit or PR.
   - **Regression test:** the test file path, or "none" and why.
   - If something is unknown, say so; don't guess.
5. Add a row to `docs/bugs/README.md` (ID | title | status | severity | linear). Keep open rows at the top.
6. If the lesson is a rule someone could break again, add one line to `docs/gotchas.md` that links the record. Keep that file under ~15 lines.
