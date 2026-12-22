# GitHub Conventions

Use the GitHub CLI (`gh`); fall back to a GitHub MCP server if `gh` is missing or not authenticated.

## Branches

Never commit to `main` directly. Branch per change, named `<type>/<kebab-summary>` (e.g. `feat/dark-mode-toggle`, `ci/conventional-commits`), or `blog-post-NNNN` for posts. Open a PR to `main`; merging deploys to production.

## Commits and PR titles

[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) with lowercase type and scope; the subject may use any case: `<type>(<optional scope>)!: <subject>`. Enforced on PR titles and every non-merge commit in the PR by `.github/workflows/conventional-commits.yml`; older commits predate the rule.

| Type | Use for |
| - | - |
| `blog` | Adding or editing post content or post images (`blog: post 0036 - <short title>`, `blog: fix typo in post 0012`) |
| `feat` | New page, section, or user-visible behavior |
| `fix` | Wrong behavior corrected |
| `style` | Visual/CSS changes with no new behavior, or formatting only |
| `refactor` | Restructuring with no behavior change |
| `perf` | Performance |
| `docs` | `README.md`, `AGENTS.md`, `docs/`, skills |
| `build` | Dependencies, `package.json`, Eleventy config plumbing |
| `ci` | `.github/workflows/` |
| `chore` | Housekeeping that fits nothing above (`infra/`, tooling) |
| `test`, `revert` | As in the spec |

- Subject starts lowercase, imperative, no trailing period, ≤ 72 characters for the whole line.
- Pick the type of the primary change. Keep commits focused.
- No AI attribution anywhere: no `Co-Authored-By` for an agent, no "Generated with" footers, in commits or PRs.
- Commit or push only when asked. Never rewrite published history (`--amend`, force-push) without asking.

## Pull requests

- Title follows the commit rules above.
- Body is 2–4 short bullets grounded in the diff: no headings, no test plan, no attribution footer.
- Reference PRs and issues as `owner/repo#N` or full URLs, never bare `#N`.
- `main` requires the CI checks to pass before merging; admins can bypass.
