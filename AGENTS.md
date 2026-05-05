# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** (an "awesome list" of Hermes Agent ecosystem resources). It contains only Markdown files — no application code, no build system, no services, and no automated tests.

### Available dev tools

| Tool | Command | Purpose |
|------|---------|---------|
| Markdown linter | `markdownlint *.md` | Lint all Markdown files for style issues |
| Link checker | `markdown-link-check README.md` | Validate all URLs in the README |
| Preview server | `grip README.md 0.0.0.0:6419` | GitHub-style Markdown preview at `http://localhost:6419/` |

### Notes

- The linter will report many MD013 (line-length) and MD033 (inline HTML) warnings on the existing content. These are **expected** for an awesome-list repo that uses `<br>`, `<p>`, and `<div>` tags for layout.
- `markdown-link-check` may find dead links (404s) — this is useful for curating the list but does not indicate a broken dev environment.
- `grip` uses the GitHub API for rendering. Without a `GITHUB_TOKEN`, it is rate-limited to 60 requests/hour. For heavy preview use, set `GITHUB_TOKEN` as an environment variable.
