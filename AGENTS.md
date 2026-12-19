# AGENTS.md

Christian Greciano's personal site (https://christiangreciano.com): landing page, study notes and flashcards link pages, and a blog. Eleventy 3 (Nunjucks + Markdown), ESM, Node 24 (`.nvmrc`); S3 + CloudFront; deployed by GitHub Actions on push to `main`.

## Principles

- Lightweight static site: no backend, no database, no client-side framework or build step. Prefer HTML/CSS and Eleventy features; keep JS minimal.
- Build for the current need with the smallest reversible change. No speculative abstractions or new dependencies.
- The author writes the blog posts. Never draft or rewrite post prose. Proofreading and idea bullets only on request, and apply fixes only when approved.
- Beyond trivial changes, agree on a plan before editing. If something fails after 2–3 attempts, stop and explain.

## Commands

`npm start` (dev server), `npm run build`, `npm run add-blog-thumbnails`, `npm run replace-blog-tag`. No tests or linter.

## Hard rules

- Commit or push only when asked.
- Public repo: never commit the AWS account ID, role ARN, or CloudFront distribution ID.
- Never rename or move published posts (the URL comes from the path).
- Don't edit `AIF-C01/`, `_site/`, or `.cache/`.
- No trackers or external dependencies without asking.

## Read when relevant

- `docs/ARCHITECTURE.md`: before changing config, templates, filters, CSS, or JS
- `docs/ai-context/CODE_STYLE.md`: before editing code or templates
- `docs/ai-context/BLOG.md`: when touching `content/blog/` or blog images
- `docs/ai-context/GITHUB.md`: before branching, committing, or opening a PR
- `docs/ai-context/DOCS_STYLE.md`: when writing Markdown docs
- `docs/DEPLOYMENT.md`: when touching `.github/workflows/`, `infra/`, or AWS
- `docs/BACKLOG.md`: planned ideas

## Verifying changes

`npm run build` with no new errors or warnings; inspect the output in `_site/`; for visual changes, check `npm start` in a browser in both light and dark theme (toggle in navbar).
