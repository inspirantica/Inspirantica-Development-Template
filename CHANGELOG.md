# Changelog

[Español](CHANGELOG.es.md)

All notable changes to this template. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/).

Paths are relative to the root of a project created from the template.

## [2.0.2] - 2026-12-18

### Changed
- `docs/decisions/README.md` — New rule: a decision records a moment and does not bind the future. It was made with what was known then and for that version of the project; being written down does not keep it in force. It complements the rule that an accepted decision is never rewritten: the document is immutable, its content is not a permanent constraint.

## [2.0.1] - 2026-10-04

### Added
- `CLAUDE.local.md.example` — Template for the machine-specific local file: environment and how the app is started. Rename it to `CLAUDE.local.md`, which `.gitignore` ignores.

### Changed
- `CLAUDE.md` — New *Language* section: the language of code, files, folders, database and commits is declared separately from that of the documentation and the interface. While it says `{pending}`, ask; it is not inferred from the conversation or the documentation.
- `CLAUDE.md` — *Domains* becomes *URLs*, since an app may answer at a domain or at a path. One example row instead of four fixed apps.
- `CLAUDE.md` — The rule against starting servers or ports is gone: it belonged to one environment, not to the template. Startup is now declared as data in `CLAUDE.local.md`.
- `CLAUDE.md` — The *Rules* section sets a 50-line ceiling and asks for every new rule to be classified before being written: permanent stays, environment goes to `CLAUDE.local.md`, momentary to `docs/ISSUES.md`. Each kind now has a destination, and migrating environments means replacing one file. The comment about what can be inferred from the code is gone.
- `.gitignore` — Ignores `CLAUDE.local.md`.

## [2.0.0] - 2026-09-19

### Changed
- `docs/charter.md` → `docs/00_charter.md`; `docs/architecture.md` → `docs/01_architecture.md` — Numeric prefix so they're read in order when starting a project. Breaks the path for 1.x projects: that's why this is major.
- `docs/schema.md` merges into `docs/01_architecture.md` as its opening *Map* section (directories, modules, how they connect); it no longer exists as a separate file.
- `packages/` → `apps/packages/` — Moves inside `apps/`. No longer "plugins and modules with their own lifecycle": now it's code shared across the apps, with optional subfolders (`ui/`, `types/`, `lib/`, `config/`, `db/`) documented in its new `README.md`. None are created by default. Breaks the path for 1.x projects.
- `apps/README.md` — Lists `packages/` and states it is the exception: not an application, not deployed on its own, no `CHANGELOG.md`.
- `.gitignore` — The dependency paths for packages change from `packages/*/` to `apps/packages/*/`.
- `README.md` — The *Directories* table folds the `packages/` row into the `apps/` one; the *Inside `docs/`* table uses the new names, adds `02_roadmap.md` and drops the `schema.md` row; new *Inside `apps/packages/`* section.
- `sandbox/README.md`, `generated/README.md` — The *Organization* section is no longer "no structure": each request, or each group of similar things, now goes in its own folder and nothing stays loose at the root. This is the exception to the three-siblings rule.
- `docs/notes/README.md` — Reference updated to the new file names.

### Added
- `docs/02_roadmap.md` — What's next: now, next, later, and what was decided against.
- `apps/packages/README.md` — Documents the available subfolders and when each applies.

### Removed
- `docs/schema.md` — Its content now lives in `docs/01_architecture.md`.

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
