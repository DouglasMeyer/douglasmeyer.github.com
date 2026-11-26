# AGENTS.md

## Project shape

- Zola static site (personal blog), not an application: no package manifest, JS build, test suite, lint, or formatter config. `zola.toml` is the main config; `content/` is the source, `public/` is generated and gitignored.
- `CNAME` (`www.douglas-meyer.name`) and `base_url` in `zola.toml` must stay in sync with each other and with GitHub Pages.

## Local commands

- CI pins Zola `v0.23.6` (`.github/workflows/deploy.yml`); use that version locally when possible.
- `zola serve` to preview, `zola check` to validate content/links, `zola build` to render. There is no other verification step: use `zola check` + `zola build` instead of guessing at test commands.

## Theme is a submodule

- `themes/linkita` is a pinned third-party submodule (`70f9809`, tracked in `.gitmodules` to `salif/linkita` `main`). Fresh clones need `git submodule update --init --recursive` before any build; CI checkout uses `submodules: true`.
- Don't edit/commit inside the submodule for site changes. Site-level overrides go in root `templates/` and `static/` (both currently empty); Zola gives matching paths there precedence over theme files.

## Content and deployment

- Content uses TOML front matter delimited by `+++` (not YAML's `---`). Post example: `content/ledger_llm.md` has `date`, `description`, and `[taxonomies] tags = [...]`; `content/_index.md` is the homepage section. `tags` is the only taxonomy (feeds on, 4 items per page).
- Deploy is push-driven and automatic: pushes to `master` run `.github/workflows/deploy.yml` (`getzola/github-pages@v1` build → `actions/deploy-pages@v4`). Other branches do not deploy; there is no manual publish command.
