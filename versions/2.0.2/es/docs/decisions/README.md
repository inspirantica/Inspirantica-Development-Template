# Decisiones

Un documento por cada decisión importante: qué se eligió, qué otras opciones
había y qué consecuencias trae. Sirve para entender, meses después, por qué el
proyecto es como es.

Sigue el formato de los *Architecture Decision Records* (ADR), en su variante
ligera [MADR](https://adr.github.io/madr/).

## Nombre de archivo

    NNNN-titulo-con-guiones.md

    0001-elegir-base-de-datos.md
    0002-guardar-archivos-fuera-del-servidor.md

El número es consecutivo y nunca se reutiliza.

## Qué merece un documento

Una decisión costosa de revertir o que alguien podría cuestionar después: una
tecnología, un servicio externo, una forma de organizar el código o un límite
de alcance. Los cambios pequeños van en el changelog.

## Reglas

**Una decisión aceptada no se reescribe.** Si cambia, se escribe una nueva y en
la anterior solo se actualiza el estado: «reemplazada por 0007». Así queda el
historial de por qué se cambió de opinión.

**Una decisión registra un momento, no obliga al futuro.** Se tomó con lo que
se sabía entonces y para esa versión del proyecto. Que esté escrita no la
mantiene vigente: si las condiciones cambiaron, se escribe otra.

**Breve.** Una página suele bastar. Escríbela para quien llegue después, aunque
esa persona seas tú.

## Plantilla

    # NNNN — Título

    - Estado: propuesta | aceptada | reemplazada por NNNN | obsoleta
    - Fecha: AAAA-MM-DD

    ## Contexto
    Qué problema hay y qué factores influyen en la decisión.

    ## Opciones consideradas
    - Opción A
    - Opción B

    ## Decisión
    Qué se eligió y por qué.

    ## Consecuencias
    Qué se vuelve más fácil y qué más difícil. Todas, no solo las buenas.
