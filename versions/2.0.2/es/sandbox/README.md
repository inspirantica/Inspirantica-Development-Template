# Sandbox

Espacio de pruebas. Todo lo que hay aquí es **desechable**.

Aquí van los experimentos: probar cómo se ve una sección, un componente suelto,
un HTML rápido para validar una idea, una variante que quizá no sobreviva.

## Regla

Nada de aquí es definitivo. Si algo funciona y lo vas a reutilizar, **gradúalo**:

    sandbox/prueba-header/header.html     →   source/templates/components/header.html
    sandbox/correo-v3/bienvenida.html     →   source/templates/email/bienvenida.html
    sandbox/seccion-precios/precios.jsx   →   apps/web/...

Lo que se queda aquí se puede borrar sin pensarlo. Si dudas en borrar algo, es
que ya no era un experimento: gradúalo.

## Organización

Una carpeta por experimento: cada petición, o cada grupo de cosas similares,
crea la suya. Nada suelto en la raíz. Es la excepción a la regla de los tres
hermanos: aquí la carpeta va desde la primera.

    sandbox/header-nuevo/
    sandbox/variantes-precios/

Nombres descriptivos y ya: es un espacio de trabajo, no un archivo.
