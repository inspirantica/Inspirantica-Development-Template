# {PROJECT}

Directory map in `README.md`. Applications live in `apps/`.

- Audits → `audits/`; decisions → `docs/decisions/`; notes → `docs/notes/`; sessions → `docs/sessions/`; issues → `docs/ISSUES.md`.
- Data → `data/raw/` and `data/processed/`; reproducible output → `generated/`; experiments → `sandbox/`; backups → `backups/`.
- Never overwrite `source/` or `data/raw/`. Before creating a file in a folder, read its README.

## Language
- Code, files, folders, database and commits: {pending}
- Documentation and comments: {pending}
- Interface: {pending}

Don't infer it from the conversation or the documentation. If it says {pending}, ask.

## URLs — domain or path
- web: {local} | {production}

Local startup and environment: `CLAUDE.local.md`, outside git.

## Rules
Should not grow past 50 lines. Review what is no longer needed.

Before adding a rule, confirm it is essential, propose it and say which kind it is:
- permanent — stays here
- environment — goes in `CLAUDE.local.md`
- momentary — goes in `docs/ISSUES.md`
