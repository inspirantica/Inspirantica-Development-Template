# Data

Datos que se usan en un proceso: importaciones, análisis, informes o carga de
información en la aplicación. **Su contenido no va a git** por defecto, porque
los datos suelen ser pesados o contener información personal. Solo se
versionan este README y las carpetas.

Si el proyecto no trabaja con datos, borra esta carpeta.

## Estructura

    raw/         datos originales, tal como llegaron
    processed/   datos limpiados, combinados o transformados

## Reglas

**`raw/` no se modifica nunca.** Si hay que corregir algo, se corrige al
procesar y el resultado va a `processed/`. Así siempre se puede volver a
empezar desde el original.

**`processed/` se puede volver a producir a partir de `raw/`.** Anota cómo: el
script, la herramienta o los pasos. Sin eso, lo procesado se vuelve
irreemplazable.

**No es lo mismo que `generated/`.** `generated/` guarda exportaciones y
capturas sueltas; `data/` guarda datos que forman parte de un proceso.

**Tampoco es la base de datos de la aplicación.** Las migraciones viven dentro
de la aplicación y los volcados en `backups/`.

## Versionar datos

Si los datos son pequeños y no contienen información personal, puedes
versionarlos: quita el bloque de `data/` del `.gitignore` de la raíz.
