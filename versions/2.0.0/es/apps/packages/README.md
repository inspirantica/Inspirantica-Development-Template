# Packages

Código compartido entre las aplicaciones de `apps/`: lo que usaría más de una
a la vez. Vive dentro de `apps/` pero no es una aplicación: no se despliega por
su cuenta. Si el proyecto tiene una sola app, esta carpeta no aplica: bórrala.

    ui/       componentes + design system
    types/    contratos, esquemas Zod
    lib/      utilidades, fetchers, cliente de auth
    config/   eslint, tsconfig, preset de tailwind
    db/       schema + migraciones, si la base de datos es compartida

## Reglas

**Ninguna de estas carpetas existe hasta que hace falta.** Un archivo se
vuelve carpeta cuando tiene tres hermanos: créala cuando el primer código
compartido la necesite, no antes.

**`db/` solo aplica si varias apps usan la misma base de datos.** Si solo una
la usa, el schema y las migraciones viven dentro de esa app, no aquí.
