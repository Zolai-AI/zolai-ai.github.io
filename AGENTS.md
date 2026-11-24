# `zolai-ai.github.io` — GitHub Pages Org Site

Static landing page for the [Zolai AI](https://github.com/Zolai-AI) organization.
Serves the bare root domain `https://zolai-ai.github.io/`.

## Contents
- `index.html` — animated landing page (brand theme, entrance + hover effects)
- `logo.png` — original brand logo (byte-identical to website)
- `_config.yml` — Jekyll minimal theme config
- `README.md` — build/source notes

## Role in the org
Public-facing static site. Not a code repo; no tests, no API, no Python package.

## UI Work

For page/section/layout design, color systems, typography, responsive, and design QA,
use the installed `web-design-master` skill at `~/.agents/skills/web-design-master`
(+ `ui-ux-pro-max`, `design-system`, `ui-styling`).

## Secret Hygiene (repo-specific)

- This org-profile repo is 100% public: workflow tokens come from GitHub Secrets (`${{ secrets.* }}`), never literal values in workflow YAML, README, or profile content.
- Canonical rules: workspace-root `AGENTS.md` § Secret Hygiene. Full procedure: `../context/code-standards.md` § Secret Hygiene — Prevention. Staged-change scan gate: `secret-scan` subagent; checklist: `secret-hygiene` skill. Do not duplicate that block here.

## Workspace alignment (2026-11-24)

This static org site is the public GitHub Pages surface. It follows the
workspace-canonical 7-stage SDLC and document map.

### ALIGNMENT RECORD — zolai-ai.github.io

- Canonical SDLC: [`../docs/SDLC.md`](../docs/SDLC.md)
- Canonical source-of-truth: [`../docs/governance/source-of-truth.md`](../docs/governance/source-of-truth.md)
- Status: aligned 2026-11-24; static-site scope unchanged.

### FRONTEND ALIGNMENT RECORD — zolai-ai.github.io

- Existing static/public-site layout retained; no framework migration.
- Component layer: shadcn/ui primary where UI is added; no Ant Design added.

### REUSE-FIRST RECORD — zolai-ai.github.io

- New components / UI kits: `none created — reused existing`.
- Reused existing site layout and org profile content; no dependency edits.
