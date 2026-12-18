# Inspirántica Templates — Development

[English](README.md)

Estructura de directorios para proyectos de desarrollo: las aplicaciones, su
documentación, el material de origen, los datos, lo generado y los respaldos,
cada uno en su lugar.

Repositorio: <https://github.com/inspirantica/Inspirantica-Development-Template>

## Contenido

    versions/
    ├── 1.0.0/
    ├── 1.0.1/
    ├── 1.0.2/
    ├── 1.0.3/
    ├── 1.0.4/
    ├── 2.0.0/
    ├── 2.0.1/
    └── 2.0.2/
        ├── en/    plantilla en inglés
        └── es/    plantilla en español

Cada versión es una plantilla completa, lista para copiar. Los dos idiomas
tienen las mismas carpetas y los mismos nombres de archivo; solo cambia el
texto.

La versión más reciente es la primera entrada de [CHANGELOG.es.md](CHANGELOG.es.md).

## Qué versión usa un proyecto

Aparece al inicio del `README.md` del proyecto:

    > Plantilla: **Inspirántica Templates — Development 2.0.2** (es)

El idioma entre paréntesis indica con qué carpeta comparar, por ejemplo
`versions/2.0.2/es/`.

## Actualizar un proyecto

1. Revisa la versión al inicio del `README.md` del proyecto.
2. Lee las entradas del [changelog](CHANGELOG.es.md) posteriores a esa versión.
   Cada entrada indica qué rutas se agregaron, cambiaron o eliminaron.
3. Por cada archivo que cambió, compara tres copias: la tuya, la de
   `versions/<tu versión>/` y la de `versions/<última versión>/`.

| ¿Lo cambió la plantilla? | ¿Lo editaste tú? | Qué hacer |
|---|---|---|
| No | — | Nada |
| Sí | No | Tomar el archivo nuevo |
| Sí | Sí | Revisar los dos cambios a mano |

4. Actualiza la línea de versión en el `README.md` del proyecto.

## Versiones

- **Mayor** (2.0.0): algo se movió, se renombró o se eliminó. Los proyectos
  existentes necesitan reorganizarse.
- **Menor** (1.1.0): se agregó algo. Los proyectos existentes siguen
  funcionando.
- **Parche** (1.0.1): cambió la redacción o una regla; la estructura, no.

Cada versión se publica en los dos idiomas a la vez.
