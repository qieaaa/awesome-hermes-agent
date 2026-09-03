# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only repository** (an "awesome list" of Hermes Agent ecosystem resources). It contains only Markdown files and static assets — no application code, no build system, no services, and no automated test suite.

### Reproducing CI locally

Two GitHub Actions workflows gate every pull request. Both can be run locally.

**`.github/workflows/links.yml`** — link checking with [lychee](https://github.com/lycheeverse/lychee) (pinned to v0.24.2):

```bash
lychee --no-progress --accept "200..=204,403,429" --max-concurrency 8 \
  --retry-wait-time 2 README.md CONTRIBUTING.md SECURITY.md
```

**`.github/workflows/validate.yml`** — core file presence and a secret-pattern scan:

```bash
test -f README.md && test -f LICENSE && test -f SECURITY.md \
  && test -f assets/github-social.svg && test -f assets/system-blueprint.svg

grep -REI '(api[_-]?key|sk-[a-zA-Z0-9]{20,}|BEGIN PRIVATE KEY)' README.md CONTRIBUTING.md
```

The `grep` must find **no** matches; CI fails if it does.

### Additional tools (not part of CI)

| Tool | Command | Purpose |
|------|---------|---------|
| `markdownlint` | `markdownlint *.md` | Markdown style linting |
| `grip` | `grip README.md 0.0.0.0:6419` | GitHub-style preview at `http://localhost:6419/` |

### Environment setup

The VM's `PATH` puts `/exec-daemon` ahead of nvm, so a bare `node` resolves to `/exec-daemon/node` while `npm` comes from nvm. That mismatch makes npm compute its global prefix as `/`, and global installs then fail with `EACCES`. Put nvm's bin directory first:

```bash
export PATH="$NVM_DIR/versions/node/v22.22.2/bin:$HOME/.local/bin:$PATH"
```

Install the tooling:

```bash
npm install -g markdownlint-cli
pip3 install --user --break-system-packages grip
# lychee: download the x86_64-unknown-linux-gnu tarball from the
# lychee-v0.24.2 release tag and place the binary on PATH
```

### Notes

- `markdownlint` reports many MD013 (line-length) and MD033 (inline HTML) warnings on existing content. These are **expected** — the list uses `<br>`, `<p>`, and `<div>` tags for layout — and are not gated by CI.
- Dead links surface regularly as listed projects disappear. `links.yml` also runs on a weekly schedule, so upstream fixes them in batches; a 404 is curation signal, not a broken environment.
- `grip` renders via the GitHub API and is rate-limited to 60 requests/hour without a `GITHUB_TOKEN`. Set that variable for heavy preview use.
- `.lycheecache` is already covered by `.gitignore`.
