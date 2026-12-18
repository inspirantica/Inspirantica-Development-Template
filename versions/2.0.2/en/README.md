# {PROJECT}

> Template: **Inspirántica Templates — Development 2.0.2** (en)

Directory map of the project.

## Directories

| Directory | Contents | In git |
|-----------|----------|--------|
| `apps/` | The applications: `web`, `landingpage`, `mobile` and `admin`, plus `packages/` with the code they share. The only part that gets published. | yes |
| `docs/` | Project documentation. | yes |
| `audits/` | Audits: reports, findings and a learning log. | yes |
| `source/` | Authored, irreplaceable material: brand, content, templates, media. | yes* |
| `generated/` | Reproducible derivatives: exports, screenshots, conversions. | yes |
| `sandbox/` | Disposable experiments. Promote them or delete them. | yes |
| `data/` | Data used in a process: `raw/` originals and `processed/` transformed. | **no** |
| `backups/` | Backups by type and date. They contain real data. | **no** |
| `dist/` | Local packaging for releases. | **no** |
| `.claude/` | Project settings, skills, hooks and rules. | yes |

\* If `source/` grows beyond ~50 MB, ignore it: uncomment its line in `.gitignore`.

### Inside `docs/`

| File | Purpose |
|------|---------|
| `00_charter.md` | The project's purpose: why it exists and what it leaves out. |
| `01_architecture.md` | The map (directories, modules, how they connect), the stack, the environment, integrations and where credentials are stored. |
| `02_roadmap.md` | What's next: now, next, later, and what was decided against. |
| `CHANGELOG.md` | Internal changes, including what is not published. |
| `ISSUES.md` | Open and closed issues. Closed issues are never deleted. |
| `decisions/` | One significant decision per file: context, options and consequences. |
| `notes/` | One file per topic. Anything that doesn't fit above. |
| `sessions/` | One summary per work session: `YYYYMMDD-title.md`. |

The first three carry a numeric prefix because they're read in that order
when starting a project; the rest are consulted on demand.

### Inside `apps/packages/`

Code shared across the apps: UI, types, utilities, config and database.

| Directory | Purpose |
|-----------|---------|
| `ui/` | Components and design system. |
| `types/` | Contracts and Zod schemas. |
| `lib/` | Utilities, fetchers, auth client. |
| `config/` | eslint, tsconfig, tailwind preset. |
| `db/` | Schema and migrations, if the database is shared across apps. |

None of these exist until they're needed; see `apps/packages/README.md`.

### Inside `source/`

    brand/      avatar, brandkit, favicon, logo, palette
    templates/  email, components, pages
    content/    editorial material, products
    designs/    design files
    img/        images
    video/      video
    docs/       PDFs and reference material

## Rules

**A file becomes a folder once it has three siblings.** `00_charter.md` stays
a file until there are three charter documents. Don't create structure for
content that doesn't exist yet.

**Secrets never go into the repository**, not even a private one. Keep them in
a password manager; the repository only holds a configuration template without
values, such as `.env.example`. `docs/01_architecture.md` records *where*
things are stored, never the values.

**Dependencies are not backed up: they are rebuilt** from their definition
files. Lock files are versioned, because they guarantee an identical rebuild.
