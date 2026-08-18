# GitHub Pages

Public site: **https://zlatko-lakisic.github.io/continue-comstar/**

This is a **static landing page**, not the upstream Mintlify/Next docs-site.

## Files

| Path | Role |
|------|------|
| `docs/index.html` | Entire site (inline CSS/JS) |
| `docs/assets/hero-logo.png` | Optional leftover art (current page is CSS/text branded) |
| `docs/assets/og-banner.png` | Social image (if referenced) |
| `docs/assets/favicon.svg` | Favicon |
| `.github/workflows/docs-gh-pages.yml` | Deploy |

The large `docs/**/*.mdx` tree is **upstream Continue documentation**. It is **not** what Pages publishes.

## How it publishes

Repo **Settings → Pages** uses **GitHub Actions** (`build_type: workflow`), not “branch `/`”.

On push to `main` touching:

- `docs/index.html`
- `docs/assets/**`
- the workflow file

the workflow copies `index.html` + assets into `_site/`, adds `.nojekyll`, and `actions/deploy-pages`.

`workflow_dispatch` can republish without a content change.

## Why “pushed but no site” happened before

Pages was on **legacy Jekyll from repo root** (`path: /`). There is no root `index.html`, so GitHub rendered the README and 404’d a real homepage. Serving **`/docs` with Jekyll** would also ingest hundreds of MDX files. The Actions workflow publishes **only** the landing files.

Do not switch Pages back to “Deploy from a branch → `/`”.

## Landing vs `config.example.yaml`

The redesigned `docs/index.html` may still show illustrative snippets (`provider: comstar`, port `8000`). Treat [[Configuration]] and `config.example.yaml` as correct: `provider: ao_reach`, `wss://…:8765`, `streamingEnabled`, `$AO_REACH_TOKEN`.
