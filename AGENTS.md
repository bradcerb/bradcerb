# AGENTS.md

## Repository overview

This is `bradcerb/bradcerb`, a **GitHub profile README repository**. GitHub renders
the root `README.md` on the user's profile page (https://github.com/bradcerb). There is
no application source code, package manager, build system, or automated test suite — the
only meaningful artifact is `README.md`.

"Development" here means editing `README.md` and previewing how it will render on GitHub.

## Cursor Cloud specific instructions

- There is nothing to build, and no test/lint suite exists. Do not fabricate one. The
  meaningful validation for a change is confirming that `README.md` renders correctly.
- The startup update script installs [`grip`](https://github.com/joeyespo/grip) (GitHub
  Readme Instant Preview) at the user level (`~/.local/bin/grip`). `~/.local/bin` may not
  be on `PATH`, so invoke it as `~/.local/bin/grip` (or add that dir to `PATH`).
- Preview the README exactly as GitHub renders it:
  - Live server: `~/.local/bin/grip README.md 0.0.0.0:6419` then open `http://localhost:6419/`.
  - Static export (useful as a render/validation check): `~/.local/bin/grip README.md --export /tmp/readme_preview.html`.
- `grip` renders Markdown by calling GitHub's rendering API (`api.github.com/markdown`),
  so it needs network egress. Unauthenticated use is rate-limited to ~60 requests/hour; if
  you hit `403` rate limits, pass a token via `grip --pass <token>` or the `GRIPURL`/auth
  options. Rendered GitHub CSS is cached under `~/.grip/`.
- The README embeds an external image from `github-readme-stats.vercel.app`. This card
  renders on the real GitHub profile but frequently shows a broken-image placeholder in a
  local `grip` preview (external third-party service, not proxied). This is expected and
  is not a bug in the repository.
