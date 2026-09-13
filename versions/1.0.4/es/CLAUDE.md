# {PROYECTO}

Mapa de directorios en `README.md`. Las aplicaciones viven en `apps/`.

- Auditorías → `audits/`; decisiones → `docs/decisions/`; notas → `docs/notes/`; sesiones → `docs/sessions/`; incidencias → `docs/ISSUES.md`.
- Datos → `data/raw/` y `data/processed/`; lo reproducible → `generated/`; pruebas → `sandbox/`; respaldos → `backups/`.
- `source/` y `data/raw/` no se sobrescriben. Antes de crear un archivo en una carpeta, lee su README.

## Dominios
Usa el dominio local; no arranques servidores ni puertos.
- web: {local} | {público}
- landingpage: {local} | {público}
- admin: {local} | {público}

## Reglas
<!-- Solo lo que no se deduce del código: comandos que no se adivinan y
     errores que ya ocurrieron y no deben repetirse. -->
