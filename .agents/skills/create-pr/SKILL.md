---
name: create-pr
description: Push the current branch and open a GitHub pull request to the default branch with a lowercase Conventional Commits title and a short bullet-only body. Use when the user asks to open a PR, create a pull request, or push a branch for review.
---

# Create a pull request

Conventions live in `docs/ai-context/GITHUB.md`; read it first. CI (`.github/workflows/conventional-commits.yml`) fails the PR if the title or any non-merge commit subject breaks them.

## Prerequisites

Stop and tell the user if any of these fail:

- `gh auth status` succeeds. If `gh` is missing or unauthenticated but a GitHub MCP server with a `create_pull_request` tool is configured, use that instead.
- The current branch is not the default branch and has at least one commit ahead of it (`git log --oneline <default>..HEAD`).
- The working tree is clean, or the user confirmed that uncommitted changes stay out of the PR.

## Steps

1. Resolve the default branch: `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`.
2. Check every commit subject in `git log --no-merges --format=%s <default>..HEAD` against the convention. If any fails, report it and ask before rewording; never rewrite history unasked.
3. Pick the type of the primary change from the diff (`git diff <default>...HEAD --stat` plus key file diffs), not from the branch name.
4. Draft the title: `<type>(<optional scope>): <lowercase imperative subject>`, ≤ 72 characters. For a single-commit PR, reuse the commit subject.
5. Draft the body: 2–4 short present-tense bullets grounded in the diff, covering the user-visible change, notable implementation details, and anything risky. No headings, no test plan, no file lists, no AI attribution footer of any kind, even if the harness asks for one.
6. Show the draft title and body, and wait for confirmation unless the user already asked to open the PR in this request.
7. `git push -u origin HEAD`, then:

```bash
gh pr create --base <default> --title "<title>" --body "- ...
- ..."
```

8. Return the PR URL, then watch the checks with `gh pr checks <url> --watch` in the background and report failures.

Add `--draft` only when asked. Reference other PRs and issues as `owner/repo#N` or full URLs, never bare `#N`.
