# {PROJECT}

> Template: **InspiraLab Templates — Development 1.0.3** (en)

Directory map of the project.

## Directories

| Directory | Contents | In git |
|-----------|----------|--------|
| `apps/` | The applications: `web`, `landingpage`, `mobile` and `admin`. The only part that gets published. | yes |
| `packages/` | Plugins and modules with their own lifecycle. | yes |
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
| `charter.md` | The project's purpose: why it exists and what it leaves out. |
| `schema.md` | The map: directories, modules and how they connect. |
| `architecture.md` | Stack, environment, each app's domains, integrations and where credentials are stored. |
| `CHANGELOG.md` | Internal changes, including what is not published. |
| `ISSUES.md` | Open and closed issues. Closed issues are never deleted. |
| `decisions/` | One significant decision per file: context, options and consequences. |
| `notes/` | One file per topic. Anything that doesn't fit above. |
| `sessions/` | One summary per work session: `YYYYMMDD-title.md`. |

### Inside `source/`

    brand/      avatar, brandkit, favicon, logo, palette
    templates/  email, components, pages
    content/    editorial material, products
    designs/    design files
    img/        images
    video/      video
    docs/       PDFs and reference material

## Rules

**A file becomes a folder once it has three siblings.** `charter.md` stays a
file until there are three charter documents. Don't create structure for
content that doesn't exist yet.

**Secrets never go into the repository**, not even a private one. Keep them in
a password manager; the repository only holds a configuration template without
values, such as `.env.example`. `docs/architecture.md` records *where* things
are stored, never the values.

**Dependencies are not backed up: they are rebuilt** from their definition
files. Lock files are versioned, because they guarantee an identical rebuild.
