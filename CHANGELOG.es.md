# Changelog

[English](CHANGELOG.md)

Todos los cambios relevantes de esta plantilla. El formato se basa en
[Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones
siguen el [Versionado Semántico](https://semver.org/lang/es/).

Las rutas son relativas a la raíz de un proyecto creado con la plantilla.

## [2.0.2] - 2026-12-18

### Cambiado
- `docs/decisions/README.md` — Nueva regla: una decisión registra un momento y no obliga al futuro. Se tomó con lo que se sabía entonces y para esa versión del proyecto; que esté escrita no la mantiene vigente. Complementa a la regla de que una decisión aceptada no se reescribe: el documento es inmutable, su contenido no es una restricción permanente.

## [2.0.1] - 2026-10-04

### Agregado
- `CLAUDE.local.md.example` — Plantilla del archivo local, propio de cada máquina: entorno y forma de arranque. Se renombra a `CLAUDE.local.md`, que el `.gitignore` ignora.

### Cambiado
- `CLAUDE.md` — Nueva sección *Idioma*: el idioma del código, los archivos, las carpetas, la base de datos y los commits se declara aparte del de la documentación y del de la interfaz. Mientras diga `{pendiente}`, hay que preguntar; no se deduce de la conversación ni de la documentación.
- `CLAUDE.md` — *Dominios* pasa a ser *URLs*, porque una app puede responder en un dominio o en una ruta. Queda una fila de ejemplo en vez de cuatro apps fijas.
- `CLAUDE.md` — Sale la regla de no arrancar servidores ni puertos: era propia de un entorno, no de la plantilla. Ahora el arranque se declara como dato en `CLAUDE.local.md`.
- `CLAUDE.md` — La sección *Reglas* fija un techo de 50 líneas y pide clasificar cada regla nueva antes de escribirla: permanente se queda, de entorno va a `CLAUDE.local.md`, momentánea a `docs/ISSUES.md`. Así cada tipo tiene destino y migrar de entorno es reemplazar un archivo. Sale el comentario sobre qué se deduce del código.
- `.gitignore` — Ignora `CLAUDE.local.md`.

## [2.0.0] - 2026-09-19

### Cambiado
- `docs/charter.md` → `docs/00_charter.md`; `docs/architecture.md` → `docs/01_architecture.md` — Prefijo numérico para que se lean en orden al arrancar un proyecto. Rompe la ruta de proyectos en 1.x: por eso es mayor.
- `docs/schema.md` se fusiona dentro de `docs/01_architecture.md` como su sección de apertura *Mapa* (directorios, módulos, cómo se conectan); deja de existir como archivo aparte.
- `packages/` → `apps/packages/` — Se mueve dentro de `apps/`. Deja de ser "plugins y módulos con ciclo de vida propio": ahora es código compartido entre las apps, con subcarpetas opcionales (`ui/`, `types/`, `lib/`, `config/`, `db/`) documentadas en su nuevo `README.md`. Ninguna se crea por defecto. Rompe la ruta de proyectos en 1.x.
- `apps/README.md` — Lista `packages/` y aclara que es la excepción: no es una aplicación, no se despliega por su cuenta ni lleva `CHANGELOG.md`.
- `.gitignore` — Las rutas de dependencias de los paquetes pasan de `packages/*/` a `apps/packages/*/`.
- `README.md` — La tabla *Directorios* absorbe la fila de `packages/` en la de `apps/`; la tabla *Dentro de `docs/`* usa los nuevos nombres, agrega `02_roadmap.md` y quita la fila de `schema.md`; nueva sección *Dentro de `apps/packages/`*.
- `sandbox/README.md`, `generated/README.md` — La sección *Organización* deja de ser "sin estructura": ahora cada petición, o cada grupo de cosas similares, va en su propia carpeta y nada queda suelto en la raíz. Es la excepción a la regla de los tres hermanos.
- `docs/notes/README.md` — Referencia actualizada a los nuevos nombres de archivo.

### Agregado
- `docs/02_roadmap.md` — Qué sigue: ahora, después, más adelante y lo que se decidió no hacer.
- `apps/packages/README.md` — Documenta las subcarpetas disponibles y cuándo aplica cada una.

### Eliminado
- `docs/schema.md` — Su contenido vive ahora en `docs/01_architecture.md`.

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
