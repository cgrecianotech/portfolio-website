# Blog Conventions

## Writing

The author writes every post. Agents don't draft, rewrite, or extend post prose, and don't change voice, opinions, or claims. On request, agents may suggest idea bullets or proofread (`proofread` skill); fixes are applied only once approved.

## Files and URLs

- Path: `content/blog/posts/YYYY/MM/NNNN_kebab-slug.md`, with `MM` and the serial `NNNN` zero-padded. The serial is the highest existing `NNNN_` prefix plus 1.
- The URL is derived from the path (`/blog/posts/2026/10/0029_slug/`): never rename or move published posts.
- `content/blog/posts/2026/1/` is a legacy non-padded folder and `2025/08/2025-08-30_first-blog-post.md` a legacy draft; leave both as they are.
- The site displays the serial without leading zeros via `blogPostSerial`; `post_serial` front matter overrides it.

## Front matter

Every post has `title`, `description`, `date` (`YYYY-MM-DD`), `tags` (inline array, e.g. `["AI", "Exam Prep"]`), and `thumbnail_image`. Optional: `thumbnail_video` (YouTube URL, fallback when there's no image), `post_serial`, `draft: true` (excluded from `npm run build`).

Bulk edits:

- Use the scripts when they fit: `npm run replace-blog-tag -- "<old>" ["<new>"]` renames or removes a tag everywhere; `npm run add-blog-thumbnails [-- --force]` fills `thumbnail_*` from each post's first image or video.
- Tags are case-sensitive but slugify to the same URL: two tags differing only in case break the build. Reuse existing tag spellings.
- Change only the targeted keys. Keep key order, quoting style, and everything below the front matter untouched, and never change `date` or `title` as a side effect.
- After a bulk edit, run `npm run build` and spot-check `_site/blog/` and `_site/tags/`.

## Images

- Files: `public/images/blog-img/NNNN_descriptive-name.ext`; card thumbnails `NNNN_tn_descriptive-name.ext`.
- Embed like existing posts, always with `alt` and `eleventy:ignore` (opts out of the eleventy-img transform; every post image uses it):

```html
<img src="{{ '0029_notegpt-screenshot.png' | blogImagePath }}" alt="A screenshot of NoteGPT's offering" eleventy:ignore>
```

## Commits

Adding or editing post content or images uses the `blog` type, e.g. `blog: post 0036 - <short title>` or `blog: fix link in post 0005`. Commit a post and its images together. See [GITHUB.md](GITHUB.md).
