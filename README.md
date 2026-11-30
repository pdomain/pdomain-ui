---
Status: active
Owner: CT
Created: 2026-05-16
Last verified: 2026-11-07
Kind: usage
verified_against:
  - "package.json"
  - ".storybook/preview.ts"
  - "theme/tokens.css"
  - "theme/reset.css"
  - "theme/primitives.css"
---

# @pdomain/pdomain-ui

`@pdomain/pdomain-ui` is the shared TS/React/Vite frontend library for the
`pdomain-*` suite. It provides canvas, worklist, shell, primitives, icons,
generated types, and store factories. The library is intended for pdomain-* end-user
SPAs, including labeler-spa, pgdp-prep, and trainer-spa. Consumer adoption must
be verified in each application repository. The library is published to the
self-hosted `pdomain-index-npm` registry at `@pdomain/pdomain-ui`.

For current design records, constraints, and documentation workflow, see [the docs index](docs/README.md).

## Repository guidance

- [Agent entrypoint](AGENTS.md) — canonical guidance, commands, and repository rules.
- `CLAUDE.md` — compatibility symlink to `AGENTS.md`.
- [Codex context](CODEX.md)
- [Repository conventions](CONVENTIONS.md)
- [Agent Practice Docs governance](AGENT-PRACTICE-DOCS.md)
- [Documentation index](docs/README.md)
- [Changelog](CHANGELOG.md) — release notes are incomplete between 0.9.0 and 0.13.0
- [Consumer bootstrap draft](docs/usage/consumer-bootstrap.md)

## Cross-app modules

`pdomain-ui` exports presentation-only modules for repeated suite patterns:

- `@pdomain/pdomain-ui/records`
- `@pdomain/pdomain-ui/source-intake`
- `@pdomain/pdomain-ui/viewport`
- `@pdomain/pdomain-ui/settings`
- `@pdomain/pdomain-ui/status`
- `@pdomain/pdomain-ui/workbench`

These modules render typed UI and call app callbacks. Apps still own data
loading, routing, jobs, OCR policy, source validation, and stage machines.

## CSS theme layering

Three separate CSS files control theming. Import them in this order:

```js
// 1. Always required — defines all CSS custom property tokens
import '@pdomain/pdomain-ui/theme/tokens.css';

// 2. Opt-in reset — ONLY if your app has no CSS reset and no Tailwind preflight
//    Skip this for Tailwind apps (labeler-spa, simple-gui) — preflight handles it.
//    Include this for non-Tailwind apps (trainer-spa) and pdomain-ui Storybook.
import '@pdomain/pdomain-ui/theme/reset.css';

// 3. Component primitive classes (.btn, .chip, .badge, etc.) — reset-free
import '@pdomain/pdomain-ui/theme/primitives.css';
```

| Consumer | tokens | reset | primitives |
|---|---|---|---|
| Tailwind SPA (labeler-spa, simple-gui) | yes | **no** — Tailwind preflight covers it | yes |
| Non-Tailwind SPA (trainer-spa) | yes | **yes** | yes |
| pdomain-ui Storybook | yes | **yes** | yes |
