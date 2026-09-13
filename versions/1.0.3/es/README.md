# {PROYECTO}

> Plantilla: **InspiraLab Templates — Development 1.0.3** (es)

Mapa de directorios del proyecto.

## Directorios

| Directorio | Qué contiene | Va a git |
|------------|--------------|----------|
| `apps/` | Las aplicaciones: `web`, `landingpage`, `mobile` y `admin`. Es lo único que se publica. | sí |
| `packages/` | Plugins y módulos con ciclo de vida propio. | sí |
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
| `charter.md` | La finalidad del proyecto: por qué existe y qué deja fuera. |
| `schema.md` | El mapa: directorios, módulos y cómo se conectan. |
| `architecture.md` | Stack, entorno, dominios de cada app, integraciones y dónde están las credenciales. |
| `CHANGELOG.md` | Cambios internos, incluido lo que no se publica. |
| `ISSUES.md` | Incidencias abiertas y cerradas. Las cerradas no se borran. |
| `decisions/` | Una decisión importante por archivo: contexto, opciones y consecuencias. |
| `notes/` | Un archivo por tema. Todo lo que no cabe en los anteriores. |
| `sessions/` | Un resumen por sesión de trabajo: `AAAAMMDD-titulo.md`. |

### Dentro de `source/`

    brand/      avatar, brandkit, favicon, logo, paleta
    templates/  email, components, pages
    content/    material editorial, products
    designs/    archivos de diseño
    img/        imágenes
    video/      video
    docs/       PDFs y material de consulta

## Reglas

**Un archivo se vuelve carpeta cuando tiene tres hermanos.** `charter.md` sigue
siendo un archivo hasta que existan tres documentos de charter. No crees
estructura para contenido que todavía no existe.

**Los secretos nunca van al repositorio**, aunque sea privado. Se guardan en un
gestor de contraseñas; en el repositorio solo va la plantilla de configuración
sin valores, por ejemplo `.env.example`. En `docs/architecture.md` se documenta
*dónde* están, nunca los valores.

**Las dependencias no se respaldan: se regeneran** a partir de sus archivos de
definición. Los archivos de bloqueo (`.lock`) sí se versionan, porque garantizan
que la reconstrucción sea idéntica.
