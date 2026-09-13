# Changelog

[Español](CHANGELOG.es.md)

All notable changes to this template. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

Paths are relative to the root of a project created from the template.

## [1.0.4] - 2026-09-13

### Changed
- `CLAUDE.md` — New *Domains* section: local and public domain per app, and a rule not to start servers or ports. Claude reads this file every session; it doesn't open `docs/architecture.md` on its own.
- `docs/architecture.md` — The *Domains* table is replaced by a pointer to `CLAUDE.md`.
- `README.md` — The description of `architecture.md` no longer mentions domains.

## [1.0.3] - 2026-09-13

### Changed
- `docs/architecture.md` — The *Environment* section now has a *Domains* table: one row per app with its local and public domain or path. It replaces the single *Local domain* line.
- `CLAUDE.md` — Points to `docs/architecture.md` for each app's domains.
- `README.md` — The description of `architecture.md` mentions the domains.

## [1.0.2] - 2026-09-13

### Added
- `apps/landingpage/` — A standalone landing page, with its own `README.md` and `CHANGELOG.md`. Listed in `apps/README.md` and in the root `README.md`.

## [1.0.1] - 2026-09-13

### Changed
- `.gitignore` — The secrets section now also ignores `.env.local` and `.env.bak`, alongside `.env`.

## [1.0.0] - 2026-09-12

First release.

### Added
- `apps/` — The `web/`, `mobile/` and `admin/` applications, each with its own `README.md` and `CHANGELOG.md`, plus a guide in `apps/README.md`. `web/` includes its `.gitignore`.
- `packages/` — Plugins and modules with their own lifecycle.
- `docs/` — `charter.md`, `schema.md`, `architecture.md`, `CHANGELOG.md`, `ISSUES.md`, `decisions/`, `notes/` and `sessions/`.
- `audits/` — Audit reports.
- `source/` — Authored material: `brand/` (avatar, brandkit, favicon, logo), `content/products/`, `designs/`, `docs/`, `img/`, `templates/` (components, email, pages) and `video/`.
- `generated/` — Reproducible derivatives.
- `sandbox/` — Disposable experiments.
- `data/` — Data used in a process: `raw/` and `processed/`. Contents are not versioned.
- `backups/` — Local backups by type (`database/`, `files/`) and date. Contents are not versioned.
- `dist/` — Local packaging. Not versioned.
- `.claude/` — `settings.json`, `hooks/`, `rules/` and `skills/`.
- `CLAUDE.md`, `README.md` and `.gitignore` at the root. `README.md` shows the template version at the top.
- Template in English (`en/`) and Spanish (`es/`).
