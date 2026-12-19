# AGENTS.md

Christian Greciano's personal site (https://christiangreciano.com): landing page, study notes and flashcards link pages, and a blog.

## Tech Stack

- Static site built with Eleventy 3 (Nunjucks + Markdown), ESM, Node 24 (`.nvmrc`). No framework, no client-side build, no tests, no linter.
- Hosted on AWS: S3 static website hosting (bucket `christiangreciano.com`, us-east-1) behind CloudFront. Deployed by GitHub Actions on every push to `main` (see Deployment).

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
| `content/blog/posts/YYYY/MM/` | Blog posts. `posts.11tydata.js` adds the `posts` tag and `layouts/post.njk`. |
| `public/` | Passthrough-copied to site root. Blog images live in `public/images/blog-img/`. |
| `css/` | Per-area stylesheets inlined via `<style>{% include "css/x.css" %}</style>` into the CSS bundle. `css/style.css` appears unreferenced. |
| `scripts/` | Node maintenance scripts. |
| `.github/workflows/` | `ci.yml` (build check on PRs to `main`), `deploy.yml` (build, S3 sync, CloudFront invalidation on push to `main`). |
| `infra/` | CloudFormation for the GitHub OIDC provider and deploy role. The bucket and distribution are not managed as IaC. |
| `AIF-C01/` | Legacy Notion HTML export, **not** part of the build (outside `content/`). Don't edit or reference it. |
| `_site/`, `.cache/` | Build output and eleventy-img cache. Gitignored; never edit or commit. |

## Blog posts

Path: `content/blog/posts/YYYY/MM/NNNN_kebab-slug.md`, where `NNNN` is the next zero-padded serial (find the highest existing `NNNN_` prefix and add 1) and `MM` is zero-padded. The URL is derived from the path (`/blog/posts/2026/10/0029_slug/`), so never rename or move published posts. `content/blog/posts/2026/1/` is a legacy non-padded folder; leave it as is. The site displays the serial without leading zeros via `blogPostSerial`; `post_serial` front matter overrides it.

Images:

- Files: `public/images/blog-img/NNNN_descriptive-name.ext`; card thumbnails `NNNN_tn_descriptive-name.ext`.
- Embed exactly like existing posts, always with `alt` and `eleventy:ignore` (opts out of the eleventy-img transform; every post image uses it):

```html
<img src="{{ '0029_notegpt-screenshot.png' | blogImagePath }}" alt="A screenshot of NoteGPT's offering" eleventy:ignore>
```

Content: posts are the author's personal first-person writing. Don't rewrite voice or opinions, invent facts, or generate post prose unless explicitly asked. Fix typos/links only when asked or clearly flagged.

## Conventions and gotchas

- Formatting per `.editorconfig`: tabs, LF, final newline, trimmed trailing whitespace. Existing `.njk`/`.html` pages under `content/` mix in 4-space indentation; match the surrounding file.
- Internal links may point at input paths (`/notes.njk`, `/blog/index.njk`, `archive.njk`); `InputPathToUrlTransformPlugin` rewrites them to output URLs. Keep that style for consistency.
- Page-scoped CSS/JS: add a `<style>`/`<script>` in the template; it's collected into the `css`/`js` bundles. Use `eleventy:ignore` on the tag to opt out.
- Navigation in the blog header comes from `eleventyNavigation` front matter (`key`, `order`) in `content/blog/*.njk`.
- Feed (`/feed/feed.xml`, Atom, last 10 posts) is configured in `eleventy.config.js`; site metadata is duplicated there and in `_data/metadata.js`.
- Third-party scripts in `base.njk`: Ko-fi widget, Simple Analytics. Don't add trackers or new external dependencies without asking.
- Dates: `readableDate` / `htmlDateString` use UTC via Luxon.

## Verifying changes

1. `npm run build` succeeds with no errors or warnings you introduced.
2. Inspect the generated HTML in `_site/` (e.g. `_site/blog/posts/YYYY/MM/NNNN_slug/index.html`, `_site/blog/index.html`, `_site/tags/<slug>/index.html`).
3. For visual changes, run `npm start` and check the page in a browser, in both light and dark theme (toggle in navbar).

## Git workflow

Default to GitHub CLI `gh`, use MCP if missing or not logged in. Work on a branch (e.g. `blog-post-NNNN`), open a PR to `main`. Commit messages are short and descriptive, and follow Conventional Commits convention e.g. `blog: Post 0029 - Discover NoteGPT and EurekaMind` (`blog:` is a prefix for a commit that adds a new blog post, otherwise the usual `feat`, `fix`, `docs`, etc). Commit the post and its images together. Only commit/push when asked.

## Deployment

- Merging to `main` deploys to production: `.github/workflows/deploy.yml` builds, runs `rclone sync --checksum --delete-after` from `_site` to the bucket (pinned rclone version, SHA-256 verified), then invalidates `/*` on CloudFront and waits for it to complete. Don't upload to S3 or invalidate by hand.
- `--checksum` compares MD5s with S3 ETags, so only files whose content changed are uploaded and S3 "Last modified" reflects real changes. Exception: `sitemap.xml` changes on every CI build, because pages without a `date` (`/`, `/blog/`, `/blog/archive/`, `/blog/tags/`, `notes.html`, `flashcards.html`) take their file creation time, which is the checkout time in CI.
- The bucket has versioning on, with a lifecycle rule (set manually, not in IaC) that expires noncurrent versions after 30 days while keeping the 3 newest, and removes expired delete markers.
- Manual run: Actions → Deploy → Run workflow on `main`; tick `dry_run` to list the files that would be uploaded or deleted, without writing to S3 or invalidating.
- AWS auth is GitHub OIDC; there are no AWS credentials anywhere. The job runs in the `production` GitHub environment: secrets `AWS_ROLE_ARN` and `CLOUDFRONT_DISTRIBUTION_ID` (secrets so they're masked in the public Actions logs), variables `AWS_REGION` and `S3_BUCKET`. The role's trust policy only accepts tokens from that environment.
- The repo is public: never commit the AWS account ID, role ARN, or CloudFront distribution ID. Reference them via GitHub secrets, CloudFormation pseudo-parameters, or `--parameter-overrides`.
- The role is defined in `infra/github-deploy-role.yml` (stack `portfolio-website-github-deploy`). After changing it, redeploy locally with the `portfolioweb` AWS CLI profile (`aws login --profile portfolioweb`):

```sh
aws cloudformation deploy --profile portfolioweb --region us-east-1 \
	--stack-name portfolio-website-github-deploy \
	--template-file infra/github-deploy-role.yml \
	--capabilities CAPABILITY_NAMED_IAM \
	--parameter-overrides DistributionId="$(aws cloudfront list-distributions --profile portfolioweb \
		--query "DistributionList.Items[?contains(Aliases.Items, 'christiangreciano.com')].Id" --output text)"
```
