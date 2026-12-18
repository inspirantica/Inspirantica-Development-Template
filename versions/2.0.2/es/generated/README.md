# Generated

Derivaciones: todo lo que se produjo **a partir de otra cosa** y se puede volver
a producir.

## El criterio

    ¿Se puede volver a producir a partir de otra cosa?
      Sí  →  generated/
      No  →  source/

`source/` es autoral e irreemplazable: si pierdes el logo, necesitas al
diseñador otra vez. `generated/` es derivado: si lo pierdes, lo vuelves a
generar.

El logo vive en `source/brand/`. Los PNG exportados de ese logo en distintos
tamaños viven aquí.

Los datos que forman parte de un proceso van aparte, en `data/`.

## Qué suele ir aquí

    capturas de pantalla
    exportaciones PNG o JPG de archivos SVG
    imágenes optimizadas o redimensionadas para web
    conversiones a PDF
    diagramas renderizados
    extractos de datos e informes

## Organización

Una carpeta por trabajo: cada exportación, o cada grupo de cosas similares,
crea la suya. Nada suelto en la raíz. Es la excepción a la regla de los tres
hermanos: aquí la carpeta va desde la primera.

    generated/logo-png/
    generated/capturas-landing/

## Peso

Va a git. Si algún día se llena de exportaciones pesadas y el repositorio crece
de más, se puede ignorar en el `.gitignore`: lo que hay aquí se regenera, así
que no se pierde nada.
