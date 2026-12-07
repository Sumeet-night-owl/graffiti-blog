# Contracts

The blog owns no contracts and calls no API: it is a static site (BLOG-0001). It does depend on these pages and URLs outside this repo:

| URL | Owner | Used in |
|---|---|---|
| `https://mygraffiti.ai/` | graffiti-frontend | `MAIN_SITE_URL` in `src/consts.ts`: header and footer links |
| `https://mygraffiti.ai/privacy` | graffiti-frontend (`/privacy` route) | `PRIVACY_URL`: footer |
| `https://mygraffiti.ai/terms` | graffiti-frontend (`/terms` route) | `TERMS_URL`: footer |
| Chrome Web Store listing (`pkebec…`) | graffiti-extension (store ID) | `CHROME_STORE_URL`: "Add to Chrome" button |
| `https://mygraffiti.ai/blog/` path on the shared server | server config, outside every repo | where the deploy workflow syncs `dist/` (BLOG-0004) |

If one of these moves, update `src/consts.ts` in its own PR.
