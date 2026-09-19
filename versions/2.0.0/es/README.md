# {PROYECTO}

> Plantilla: **Inspirántica Templates — Development 2.0.0** (es)

Mapa de directorios del proyecto.

## Directorios

| Directorio | Qué contiene | Va a git |
|------------|--------------|----------|
| `apps/` | Las aplicaciones: `web`, `landingpage`, `mobile` y `admin`, más `packages/` con el código que comparten. Es lo único que se publica. | sí |
| `docs/` | Documentación del proyecto. | sí |
| `audits/` | Auditorías: informes, hallazgos y bitácora de aprendizaje. | sí |
| `source/` | Material autoral e irreemplazable: marca, contenido, plantillas, medios. | sí* |
| `generated/` | Derivaciones reproducibles: exportaciones, capturas, conversiones. | sí |
| `sandbox/` | Experimentos desechables. Se gradúan o se borran. | sí |
| `data/` | Datos de un proceso: `raw/` originales y `processed/` transformados. | **no** |
| `backups/` | Respaldos por tipo y fecha. Contienen datos reales. | **no** |
| `dist/` | Empaquetado local para publicar versiones. | **no** |
| `.claude/` | Configuración, skills, hooks y rules del proyecto. | sí |

\* Si `source/` supera unos 50 MB, se ignora: descomenta su línea en `.gitignore`.

### Dentro de `docs/`

| Archivo | Para qué |
|---------|----------|
| `00_charter.md` | La finalidad del proyecto: por qué existe y qué deja fuera. |
| `01_architecture.md` | El mapa (directorios, módulos, cómo se conectan), el stack, el entorno, las integraciones y dónde están las credenciales. |
| `02_roadmap.md` | Qué sigue: ahora, después, más adelante y lo que se decidió no hacer. |
| `CHANGELOG.md` | Cambios internos, incluido lo que no se publica. |
| `ISSUES.md` | Incidencias abiertas y cerradas. Las cerradas no se borran. |
| `decisions/` | Una decisión importante por archivo: contexto, opciones y consecuencias. |
| `notes/` | Un archivo por tema. Todo lo que no cabe en los anteriores. |
| `sessions/` | Un resumen por sesión de trabajo: `AAAAMMDD-titulo.md`. |

Los tres primeros llevan prefijo numérico porque se leen en ese orden al
arrancar un proyecto; el resto se consulta bajo demanda.

### Dentro de `apps/packages/`

Código compartido entre las apps: interfaz, tipos, utilidades, configuración y
base de datos.

| Directorio | Para qué |
|------------|----------|
| `ui/` | Componentes y design system. |
| `types/` | Contratos y esquemas Zod. |
| `lib/` | Utilidades, fetchers, cliente de auth. |
| `config/` | Preset de eslint, tsconfig, tailwind. |
| `db/` | Schema y migraciones, si la base de datos es compartida entre apps. |

Ninguno existe hasta que hace falta; ver `apps/packages/README.md`.

### Dentro de `source/`

    brand/      avatar, brandkit, favicon, logo, paleta
    templates/  email, components, pages
    content/    material editorial, products
    designs/    archivos de diseño
    img/        imágenes
    video/      video
    docs/       PDFs y material de consulta

## Reglas

**Un archivo se vuelve carpeta cuando tiene tres hermanos.** `00_charter.md`
sigue siendo un archivo hasta que existan tres documentos de charter. No
crees estructura para contenido que todavía no existe.

**Los secretos nunca van al repositorio**, aunque sea privado. Se guardan en un
gestor de contraseñas; en el repositorio solo va la plantilla de configuración
sin valores, por ejemplo `.env.example`. En `docs/01_architecture.md` se
documenta *dónde* están, nunca los valores.

**Las dependencias no se respaldan: se regeneran** a partir de sus archivos de
definición. Los archivos de bloqueo (`.lock`) sí se versionan, porque garantizan
que la reconstrucción sea idéntica.
