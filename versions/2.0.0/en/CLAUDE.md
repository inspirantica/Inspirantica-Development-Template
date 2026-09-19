# {PROJECT}

Directory map in `README.md`. Applications live in `apps/`.

- Audits → `audits/`; decisions → `docs/decisions/`; notes → `docs/notes/`; sessions → `docs/sessions/`; issues → `docs/ISSUES.md`.
- Data → `data/raw/` and `data/processed/`; reproducible output → `generated/`; experiments → `sandbox/`; backups → `backups/`.
- Never overwrite `source/` or `data/raw/`. Before creating a file in a folder, read its README.

## Domains
Use the local domain; don't start servers or ports.
- web: {local} | {public}
- landingpage: {local} | {public}
- admin: {local} | {public}

## Rules
<!-- Only what can't be inferred from the code: non-obvious commands and
     mistakes that already happened and must not be repeated. -->
