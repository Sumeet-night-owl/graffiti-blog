# Debt

Known shortcuts and deferred work that isn't a bug and isn't a decision. One entry each: what, why it's deferred, and what would trigger fixing it.

## Server setup lives only in the founder's local notes
- **What:** the nginx config and production setup steps for `/blog/` are kept out of this public repo on purpose (`deploy/` is gitignored), so they exist only on one machine.
- **Why deferred:** they must not be public (BLOG-0004), and no private place for them has been chosen.
- **Fix when:** someone else needs to rebuild or change the server, or before the founder's machine is replaced. Move them to a private store (a private repo or the team password manager) and link to its name, not its contents, from here.
