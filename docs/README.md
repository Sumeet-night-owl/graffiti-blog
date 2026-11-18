# Blog docs

Docs for people changing the blog itself. **Writing a post?** Use [CONTRIBUTING.md](../CONTRIBUTING.md), or point your AI agent at [AGENT_INSTRUCTIONS.md](../AGENT_INSTRUCTIONS.md).

| Path | What goes there |
|---|---|
| [decisions/](decisions/README.md) | ADRs (`BLOG-NNNN`) for decisions about this repo. Cross-repo decisions are backend ADRs (`BE-NNNN`) in graffiti-backend. |
| [contracts/](contracts/README.md) | The blog owns none; lists the main-site pages it links to. |
| [bugs/](bugs/README.md) | Records of non-trivial bugs (`BLOG-BUG-NNNN`): root cause, fix, lesson. |
| [gotchas.md](gotchas.md) | One-line rules that are easy to break; each links to an ADR or bug record. |
| [debt.md](debt.md) | Known shortcuts and deferred work. |
| [runbooks/](runbooks/) | How to do things, such as brand and design changes. |
| [research/](research/) | Dated audits and investigations (`YYYY-MM-topic.md`). Kept as written, not maintained. |
| [_templates/](_templates/) | Templates for ADRs and bug records. |

**Outside `docs/`, on purpose:** `README.md` (developers), `CONTRIBUTING.md` and `templates/post-template.md` (writers), `AGENT_INSTRUCTIONS.md` (writers' AI agents). Production server setup notes are kept outside this public repo.

Slash commands: `/adr <title>`, `/bug <linear-id>` and `/docs-check`. The rules for agents are in the root [CLAUDE.md](../CLAUDE.md).

Don't create `worth_flagging.md`, bug lists or loose root `.md` files.
