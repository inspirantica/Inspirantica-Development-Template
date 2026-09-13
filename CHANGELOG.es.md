# Changelog

[English](CHANGELOG.md)

Todos los cambios relevantes de esta plantilla. El formato se basa en
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones
siguen el [Versionado Semántico](https://semver.org/lang/es/).

Las rutas son relativas a la raíz de un proyecto creado con la plantilla.

## [1.0.4] - 2026-09-13

### Cambiado
- `CLAUDE.md` — Nueva sección *Dominios*: dominio local y público por app, y la regla de no arrancar servidores ni puertos. Claude lee este archivo en cada sesión; `docs/architecture.md` no lo abre por su cuenta.
- `docs/architecture.md` — La tabla de *Dominios* se reemplaza por una referencia a `CLAUDE.md`.
- `README.md` — La descripción de `architecture.md` ya no menciona los dominios.

## [1.0.3] - 2026-09-13

### Cambiado
- `docs/architecture.md` — La sección *Entorno* ahora tiene una tabla de *Dominios*: una fila por app con su dominio o ruta local y pública. Reemplaza la línea *Dominio local*.
- `CLAUDE.md` — Indica que los dominios de cada app están en `docs/architecture.md`.
- `README.md` — La descripción de `architecture.md` menciona los dominios.

## [1.0.2] - 2026-09-13

### Agregado
- `apps/landingpage/` — Landing page independiente, con su propio `README.md` y `CHANGELOG.md`. Aparece en `apps/README.md` y en el `README.md` de la raíz.

## [1.0.1] - 2026-09-13

### Cambiado
- `.gitignore` — La sección de secretos ahora ignora también `.env.local` y `.env.bak`, además de `.env`.

## [1.0.0] - 2026-09-12

Primera versión.

### Agregado
- `apps/` — las aplicaciones `web/`, `mobile/` y `admin/`, cada una con su `README.md` y `CHANGELOG.md`, y una guía en `apps/README.md`. `web/` incluye su `.gitignore`.
- `packages/` — plugins y módulos con ciclo de vida propio.
- `docs/` — `charter.md`, `schema.md`, `architecture.md`, `CHANGELOG.md`, `ISSUES.md`, `decisions/`, `notes/` y `sessions/`.
- `audits/` — informes de auditoría.
- `source/` — material autoral: `brand/` (avatar, brandkit, favicon, logo), `content/products/`, `designs/`, `docs/`, `img/`, `templates/` (components, email, pages) y `video/`.
- `generated/` — derivaciones reproducibles.
- `sandbox/` — experimentos desechables.
- `data/` — datos que se usan en un proceso: `raw/` y `processed/`. Su contenido no se versiona.
- `backups/` — respaldos locales por tipo (`database/`, `files/`) y fecha. Su contenido no se versiona.
- `dist/` — empaquetado local. No se versiona.
- `.claude/` — `settings.json`, `hooks/`, `rules/` y `skills/`.
- `CLAUDE.md`, `README.md` y `.gitignore` en la raíz. `README.md` indica al inicio la versión de la plantilla.
- Plantilla en inglés (`en/`) y en español (`es/`).
