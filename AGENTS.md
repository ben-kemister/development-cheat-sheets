# AGENTS.md

Guidance for agents working in this repository.

## Overview

- A public **Hugo** static site ("Development Cheat Sheets") capturing development cheat sheets, hosted on **GitHub Pages**.
- All site content is Markdown in `content/`, organised into nested topic sections.
- Theme: [hugo-theme-relearn](https://github.com/McShelby/hugo-theme-relearn), installed via Go modules (`config.toml`, `go.mod`, `go.sum`) — not vendored in `themes/`.
- Pushing to `master` runs `.github/workflows/hugo.yaml`, which builds with `hugo --gc --minify --baseURL <pages url>` using `hugo_extended` **0.111.3** and deploys to GitHub Pages.

## Repository layout

| Path | Purpose |
|---|---|
| `content/` | All site content (Markdown, images, PDFs) — see conventions below |
| `archetypes/default.md` | Template used by `hugo new`: title derived from filename, `date`, `draft: true` |
| `config.toml` | Site config: title, theme, relearn params, search outputs, menu shortcuts. Note `baseURL` here is a placeholder; the workflow overrides it at deploy time |
| `static/` | Files copied verbatim to the site root (currently only `images/favicon.png`) |
| `themes/` | Empty — theme is a Go module dependency |
| `data/` | Empty / reserved |
| `layouts/` | Only an empty `partials/` — no template overrides |
| `quickstart/` | Empty / reserved |
| `resources/` | Hugo build cache (`_gen`) — generated, do not edit |
| `public/` | Build output — gitignored, do not edit |
| `.github/workflows/hugo.yaml` | GitHub Pages build + deploy workflow (runs on push to `master`) |
| `go.mod` / `go.sum` | Go module pinning the theme version |
| `opencode.jsonc` | OpenCode agent configuration for this repo |
| `.gitignore` | Ignores `.idea`, `.run`, `/_site/`, `**/.hugo_build.lock`, `/public` |

## Conventions

### Content structure

- Top-level sections: `concepts/`, `games/`, `hardware/`, `languages/`, `llm_ai/`, `operating_systems/`, `posts/`, `tools/` (plus top-level pages `content/_index.md` — home — and `content/to_research.md`).
  - Exception: `content/concepts/` has no top-level `_index.md`; its sub-sections do.
- Every section index page is `_index.md` and lists child pages with the relearn shortcode, usually:
  - `{{% children sort="title" description="true" %}}` — see `content/tools/_index.md`, `content/llm_ai/_index.md`
  - Some use `{{% children sort="title" %}}` — see `content/languages/java/_index.md`
- Section intro prose goes before the shortcode (e.g. `content/operating_systems/_index.md`).

### Front matter

- `title:` is always present (quoting is optional).
- `tags:` uses a YAML block list with lowercase values — see `content/tools/wireguard.md`, `content/llm_ai/_index.md`. Tags feed the site's `/tags` page (menu shortcut in `config.toml`).
- Posts (`content/posts/`) always carry `date:` and an explicit `draft:` — see `content/posts/2024-02-25-longhorn-on-k3s.md`. `hugo new` defaults drafts to `true` via `archetypes/default.md`.
- Optional fields (seen on a small number of pages, not required): `description:`, `summary:`, `categories:`, `status:` — see `content/llm_ai/openwhispr.md`, `content/operating_systems/ubuntu/apparmor.md`, `content/posts/2022-03-05-K3s-on-raspbery-pi.md`.
- The home page `content/_index.md` additionally uses `archetype: home` and `showTOC: false`.

### Page body

- A `<!--more-->` divider follows the opening paragraph on most pages (controls the summary shown in child listings) — see `content/tools/wireguard.md`.
- In the opening paragraph, link the core topic/application/service to its official webpage (where possible) — see `[WireGuard®](https://www.wireguard.com/)` in `content/tools/wireguard.md`, `[Jsonnet](https://jsonnet.org/)` in `content/languages/jsonnet.md`, `[Ruby](https://www.ruby-lang.org/en/)` in `content/languages/ruby.md`.
- `##` for topics, `###` for subsections.
- Code blocks are fenced with a language hint; `shell`, `yaml`, `powershell`, and `text` are the most common.
- Command references are often tabulated under a "Handy Commands" / "Commands" heading — see `content/tools/wireguard.md`, `content/tools/nodejs/_index.md`.
- Internal page links use relative paths from the page and must not include the `.md` extension, so they resolve correctly once pages render to `.html` — see `[k3s](../tools/kubernetes/k3s)` in `content/posts/2024-07-28-OIDC-on-k3s/_index.md`.
- Images and other assets are stored next to the Markdown and referenced relatively — see `![Pi Zero](./r_pi_zero.png)` in `content/hardware/raspberry-pi/_index.md`.
- Pages with multiple assets may use a page bundle (directory + `_index.md`) — see `content/posts/2024-07-28-OIDC-on-k3s/`.

### Naming

- Topic pages: lowercase filenames, hyphens or underscores (`content/hardware/dell_optiplex_micro.md`, `content/llm_ai/stable-diffusion/`).
- Posts: `YYYY-MM-DD-Title-words.md` (`content/posts/2024-02-25-longhorn-on-k3s.md`).

### Local development

- Serve with `hugo serve -D --disableFastRender` (README.md); `-D` shows drafts, which production builds exclude.
- Docker fallback exists in README.md, with a warning that file changes are not detected on Windows hosts.
- New post: `hugo new content posts/YYYY-MM-DD-name.md` (see `content/tools/hugo/_index.md`).

### Commits

- Imperative, page-oriented messages: "Create X page", "Improve X page", "Fix X page" — see `git log`.

## Rules

1. **Never commit secrets or private infrastructure details.** This repository deploys publicly. Real passwords, tokens, API keys, private keys, private hostnames, and home-lab IPs must not appear in content. Replace them with placeholders, following the patterns already in use:
   - Angle-bracket uppercase placeholders (e.g. `<YOUR_...>`, `<PRIVATE_REGISTRY_HOST>`) — see `content/tools/kubernetes/k3s/private_registry.md`, `content/tools/wireguard.md`
   - `<REDACTED>` / `<truncated>` inside partially masked values — see `content/posts/2022-03-05-K3s-on-raspbery-pi.md`, `content/tools/kubernetes/metallb.md`
   - When editing existing pages, scrub any sensitive values you encounter as well.
2. **Do not edit generated artifacts:** `public/` (gitignored build output) and `resources/_gen` (Hugo cache).
3. **Do not edit `themes/`** — it is empty by design; the theme is managed through `go.mod`/`go.sum`.
4. **Set `draft:` explicitly** on posts (`true` while in progress, `false` to publish); a broken build or accidental draft state affects the public site.
5. **Verify the site builds before committing** — the deploy workflow fails the public site on build errors. Run `hugo serve -D --disableFastRender` or `hugo --gc --minify` locally first.
6. **Match the existing style of the file being edited** (tag style, heading structure, divider placement) rather than introducing new patterns.