# Apps

Una carpeta por aplicación. Cada una se instala y se despliega por separado, y
tiene su propio `README.md` y `CHANGELOG.md`.

    web/          sitio o aplicación web
    landingpage/  landing page independiente
    mobile/       aplicación móvil
    admin/        panel de administración con su propio código
    packages/     código compartido entre las apps; no es una aplicación

## Reglas

**Cada carpeta se nombra por su función:** `web`, `api`, `admin`, `mobile`. No
repitas el nombre del proyecto, que ya está en la carpeta de arriba.

**Un framework con su frontend es una sola aplicación.** Laravel con React
compilado por Vite, por ejemplo, vive completo en `web/`. Un panel que forma
parte de esa misma aplicación también se queda ahí: `admin/` es para un panel
con su propio código.

**`packages/` es la excepción: no es una aplicación.** No se despliega por su
cuenta ni lleva `CHANGELOG.md`; guarda el código que usan varias apps. Detalle
en `packages/README.md`.

**Borra las carpetas que el proyecto no use** y agrégalas cuando aparezca la
aplicación.

## Dependencias

Cada aplicación guarda sus herramientas de compilación: `package.json`,
`composer.json` y sus archivos de bloqueo. Las dependencias instaladas, como
`node_modules` y `vendor`, no se versionan.
