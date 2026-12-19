# Architecture

Static site built with Eleventy 3 (Nunjucks + Markdown), ESM, Node 24 (`.nvmrc`). No framework, no client-side build, no tests, no linter. Hosted on S3 behind CloudFront; see [DEPLOYMENT.md](DEPLOYMENT.md).

## Layout

| Path | Purpose |
| - | - |
| `eleventy.config.js` | Plugins, markdown-it setup, CSS/JS bundles, drafts preprocessor, image transform, feed. `dir.input` is `content/`. |
| `_config/filters.js` | All custom Nunjucks filters (`readableDate`, `htmlDateString`, `head`, `blogPostSerial`, `blogImagePath`, `youtubeThumbnailUrl`, `estimatedReadingTime`, …). Add new filters here. |
| `_data/metadata.js` | Site-wide metadata (title, url, author). |
| `_data/eleventyDataSchema.js` | Zod validation of front matter (currently only `draft: boolean`). |
| `_includes/layouts/` | Layout chain: `base.njk` → `content.njk` (top-level pages) or `blog.njk` → `post.njk` (posts). `_includes/postslist.njk` renders post cards. |
| `content/` | Eleventy input. `index.html`, `notes.njk`, `flashcards.njk`, `404.njk`, `sitemap.xml.njk`, `feed/`. |
| `content/blog/` | Blog index (latest 3), `archive.njk`, `tags.njk`, `tag-pages.njk` (paginated per-tag pages at `/tags/<slug>/`). |
| `content/blog/posts/YYYY/MM/` | Blog posts. `posts.11tydata.js` adds the `posts` tag and `layouts/post.njk`. Conventions in [ai-context/BLOG.md](ai-context/BLOG.md). |
| `public/` | Passthrough-copied to site root. Blog images live in `public/images/blog-img/`. |
| `css/` | Per-area stylesheets inlined via `<style>{% include "css/x.css" %}</style>` into the CSS bundle. `css/style.css` appears unreferenced. |
| `scripts/` | Node maintenance scripts (`add-blog-thumbnails`, `replace-blog-tag`), run via `npm run`. |
| `.github/workflows/` | `ci.yml` (build check on PRs), `conventional-commits.yml` (PR title and commit subject check), `deploy.yml` (build, S3 sync, CloudFront invalidation on push to `main`). |
| `infra/` | CloudFormation for the GitHub OIDC provider and deploy role. The bucket and distribution are not managed as IaC. |
| `docs/` | Project docs for humans and agents; `docs/ai-context/` holds agent-oriented conventions. |
| `.agents/skills/` | Agent skills; `.claude/skills` is a symlink to it. |
| `AIF-C01/` | Legacy Notion HTML export, **not** part of the build (outside `content/`). Don't edit or reference it. |
| `_site/`, `.cache/` | Build output and eleventy-img cache. Gitignored; never edit or commit. |

## Mechanics

- Internal links may point at input paths (`/notes.njk`, `/blog/index.njk`, `archive.njk`); `InputPathToUrlTransformPlugin` rewrites them to output URLs.
- Page-scoped CSS/JS: a `<style>`/`<script>` in a template is collected into the `css`/`js` bundles. `eleventy:ignore` on the tag opts out.
- Blog header navigation comes from `eleventyNavigation` front matter (`key`, `order`) in `content/blog/*.njk`.
- Drafts: `draft: true` appends "(draft)" to the title in `npm start` and excludes the page from `npm run build`.
- Feed (`/feed/feed.xml`, Atom, last 10 posts) is configured in `eleventy.config.js`; site metadata is duplicated there and in `_data/metadata.js`.
- Third-party scripts in `base.njk`: Ko-fi widget and Simple Analytics.
- Dates: `readableDate` / `htmlDateString` use UTC via Luxon.
