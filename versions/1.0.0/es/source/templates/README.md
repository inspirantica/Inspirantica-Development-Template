# Templates

Artefactos terminados y reutilizables. Lo contrario de `sandbox/`.

    email/        plantillas de correo en HTML
    components/   componentes sueltos reutilizables
    pages/        estructuras de página completas

## Qué va aquí y qué no

**Sí:** una plantilla de correo lista para usar, un componente que vas a
reutilizar entre proyectos o secciones, un layout resuelto.

**No:** pruebas y variantes, que van en `sandbox/`, ni código que ya vive
dentro de una aplicación, que va en `apps/`.

## La diferencia con `apps/`

Si una aplicación consume el archivo directamente, su lugar es `apps/`. Aquí vive
la versión canónica de referencia de una plantilla, que luego se adapta o se
copia donde haga falta.
