# {PROYECTO}

Mapa de directorios en `README.md`. Las aplicaciones viven en `apps/`.

- Auditorías → `audits/`; decisiones → `docs/decisions/`; notas → `docs/notes/`; sesiones → `docs/sessions/`; incidencias → `docs/ISSUES.md`.
- Datos → `data/raw/` y `data/processed/`; lo reproducible → `generated/`; pruebas → `sandbox/`; respaldos → `backups/`.
- `source/` y `data/raw/` no se sobrescriben. Antes de crear un archivo en una carpeta, lee su README.

## Idioma
- Código, archivos, carpetas, base de datos y commits: {pendiente}
- Documentación y comentarios: {pendiente}
- Interfaz: {pendiente}

No lo deduzcas de la conversación ni de la documentación. Si dice {pendiente}, pregunta.

## URLs — dominio o ruta
- web: {local} | {producción}

Arranque y entorno local: `CLAUDE.local.md`, fuera de git.

## Reglas
No debería pasar de 50 líneas. Revisa lo que ya no haga falta.

Antes de agregar una regla, confirma que sea imprescindible, propónla y di de qué tipo es:
- permanente — se queda aquí
- de entorno — va en `CLAUDE.local.md`
- momentánea — va en `docs/ISSUES.md`
