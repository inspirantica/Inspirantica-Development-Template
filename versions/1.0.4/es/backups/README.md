# Backups

Respaldos locales, organizados por tipo y fecha. **Su contenido no va a git**:
solo este README y las carpetas, porque los respaldos contienen datos reales.

## Estructura

    database/   volcados de base de datos
    files/      archivos subidos por usuarios

## Nombre de archivo

    AAAAMMDD-HHMM-{entorno}-{nombre}.{ext}

    database/20260912-1430-dev-app.sql.gz
    database/20260912-1430-prod-app.sql.gz
    files/20260912-1430-prod-uploads.tar.gz

La fecha al inicio los ordena solos, igual que en `docs/sessions/` y `audits/`.

## Reglas

**Desarrollo aquí; producción, fuera de esta máquina.** Esta carpeta vive en el
mismo disco que el proyecto: si se pierde el equipo, se pierden los respaldos.
Los de producción conviene automatizarlos hacia un almacenamiento externo
cifrado, o usar los del hosting.

**Los archivos de configuración con secretos no van aquí.** Van en un gestor de
contraseñas.

**No dependas de las extensiones.** El `.gitignore` ignora la carpeta completa,
porque un archivo como `respaldo.sql.gz` no coincide con la regla `*.sql`.

**Restaurar sobrescribe la base de destino.** Si tienes dudas, restaura primero
en una base nueva y compara.
