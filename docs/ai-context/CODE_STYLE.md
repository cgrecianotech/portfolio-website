# Code Style

## Formatting

- Per `.editorconfig`: tabs, LF, final newline, trimmed trailing whitespace; spaces in YAML.
- Existing `.njk`/`.html` pages under `content/` mix in 4-space indentation; match the surrounding file rather than reformatting it.

## Patterns

- Keep internal links pointing at input paths (`/notes.njk`, `/blog/index.njk`, `archive.njk`); `InputPathToUrlTransformPlugin` rewrites them.
- New Nunjucks filters go in `_config/filters.js`.
- Page-scoped CSS/JS goes in a `<style>`/`<script>` in the template so it joins the bundles; area-wide CSS goes in the matching file under `css/`.
- Prefer CSS and semantic HTML over JS. When JS is needed, keep it small, vanilla, and page-scoped.
- Both light and dark themes must keep working for any visual change.
- Reuse existing filters, includes, and scripts before writing new ones.

## Comments

- Default to no comment. A real constraint earns one line: an external tool's rule, an upstream bug, a choice that looks wrong until you know why.
- A comment describes the code as it stands, in the present tense. Never what it replaced or why it changed; git and the PR description hold that.
- "rather than", "instead of", and "no longer" are the old code in disguise. Drop them.
- Before opening a PR, read the added comment lines in the diff and delete the ones that fail these rules.
