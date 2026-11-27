# React Render-Phase DoS via Unvalidated User Content

Security research write-up: how unvalidated user content reaching a vulnerable
sink during React's render phase causes unhandled exceptions that unmount the
whole component tree — and how this scales from a self-inflicted crash to
stored, cross-user DoS.

**Live read:** https://shitcontrol666.github.io/react-render-phase-dos-article/
(enable Pages first — see below)

**AST scanner used in the 35-repository campaign (~193k files):**
https://github.com/Shitcontrol666/react-render-phase-dos-scanner

## Repo layout
- `docs/` — the write-up page (GitHub Pages source): `index.html`, `media/`,
  and the downloadable `article.docx`

## Disclosure
The ToolJet finding was reported via GitHub Private Vulnerability Reporting
and assigned GHSA-jvpf-87gp-mgf9.

## Enabling GitHub Pages
Repo Settings → Pages → Source: **Deploy from a branch**, Branch: **main**,
Folder: **/docs** → Save.
