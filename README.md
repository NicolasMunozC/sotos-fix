# Bug: desborde horizontal en mobile en la página de producto (`/l/:id`) de web.sotos.app

> **Cómo usar este documento:** la forma de usarlo es enviarle al agente el mensaje corto de abajo; no hace falta nada más, porque el agente va a leer el README desde el repositorio.

**Mensaje para el agente (copiar y pegar):**

> Lee el README de este repositorio: https://github.com/NicolasMunozC/sotos-fix
> Describe un bug de layout en mobile en la página de producto de web.sotos.app (desborde horizontal en iPhone), con la causa ya diagnosticada y la solución verificada. Aplicá la corrección en el código del frontend siguiendo los pasos del README y, al terminar, reportá lo que pide la sección "Qué reportar".

---

## Síntoma

En mobile, la página de producto (`/l/:id`) desborda horizontalmente: aparece scroll lateral en toda la página.

- Ocurre en iPhone 16 Pro Max con Safari, con un viewport de **430px** de ancho.
- El header ocupa correctamente el ancho de la pantalla, pero la galería, el título, los botones y el resto del contenido se salen por la derecha.
- URL de ejemplo: <https://web.sotos.app/l/3098ef65-5754-44f2-a874-65a166f29827>
- Medición en producción: el ancho de scroll del documento (`document.documentElement.scrollWidth`) es **657px** cuando el viewport es de **430px**. Debería ser 430.
- Solo ocurre en productos con suficientes fotos para superar el ancho de pantalla. Con pocas fotos la página se ve bien.

---

## Causa (ya diagnosticada)

El problema está en la galería de la página de producto. Esta es la estructura relevante del componente:

```html
<div class="grid gap-8 md:grid-cols-2">
  <div class="relative">                      <!-- hijo directo de la grilla -->
    <div class="flex flex-col gap-3">
      <div class="relative aspect-square w-full overflow-hidden ...">  <!-- imagen principal -->
      <div class="flex gap-2 overflow-x-auto pb-1">                    <!-- tira de miniaturas -->
        <button class="relative h-16 w-16 shrink-0 ...">  × N
```

La cadena causal es esta:

1. Bajo el breakpoint `md`, la grilla no define columnas: `md:grid-cols-2` solo aplica desde `md` hacia arriba. El track implícito es `auto`, y un track `auto` **nunca baja del ancho `min-content` de sus ítems**.
2. El hijo directo `div.relative` tiene `min-width: auto`, que es el valor inicial de un ítem de grilla. Por eso toma como ancho mínimo el `min-content` de su propio contenido.
3. La tira de miniaturas es un flex `nowrap` con hijos `shrink-0`, así que su `min-content` es la **suma de todas las miniaturas**. Con 9 fotos son 9×64 + 8×8 = **640px**: 64px por miniatura (`h-16 w-16`) más 8px por cada uno de los 8 huecos del `gap-2`. El `overflow-x-auto` de la tira no llega a actuar, porque el contenedor nunca recibe un ancho limitado: se expande hasta el tamaño de su contenido.
4. La columna de la grilla termina midiendo **640px** y la imagen principal, que es `w-full`, la acompaña. Por eso **parece que la imagen causa el desborde, pero la causa real es la tira de miniaturas.**

Medición en producción: el contenedor de la grilla mide **398px** de ancho, pero su `grid-template-columns` computado es de **640px**.

---

## Solución (verificada)

Son dos cambios de clases, en el mismo componente de la galería:

```diff
- grid gap-8 md:grid-cols-2
+ grid grid-cols-1 gap-8 md:grid-cols-2

- relative
+ relative min-w-0
```

Por qué funciona:

- `min-w-0` es el fix mínimo y suficiente. Permite que el ítem de grilla baje de su `min-content`, con lo que el contenedor recibe un ancho real y la tira de miniaturas pasa a scrollear internamente. Está verificado en un iPhone 16 Pro Max real con Safari: el ancho de scroll pasó de **657px** a **430px**.
- `grid-cols-1` (en Tailwind v4 equivale a `repeat(1, minmax(0, 1fr))`) es un refuerzo: deja la grilla con tracks explícitos de tipo `minmax(0, 1fr)`, lo que la hace robusta para cualquier hijo de esa fila.
- Conviene aplicar **ambos** cambios. Si el proyecto no usa Tailwind v4 o no tiene disponible `grid-cols-1`, el obligatorio es `min-w-0`.

---

## Pasos para el agente

1. **Ubicar el componente** en el código del frontend. Se reconoce por las clases `grid gap-8 md:grid-cols-2` y `flex gap-2 overflow-x-auto pb-1`; probablemente sea el componente de galería de la página de producto.
2. **Reproducir antes de cambiar nada.** Con un viewport de 430px y un producto de 9 o más fotos, comprobar que el ancho de scroll del documento supera el ancho de la ventana y que hay scroll horizontal.
3. **Agregar un test de regresión primero**, si el proyecto ya tiene tests E2E de navegador (Playwright u otro). El test debe abrir la página de producto con un viewport de 430px y un producto con muchas fotos (o un fixture equivalente) y comprobar que el ancho de scroll del documento no supera el ancho de la ventana. Debe fallar con el código actual. Si el proyecto no tiene tests E2E, no inventar infraestructura: dejarlo indicado en el reporte.
4. **Aplicar la corrección** de la sección anterior.
5. **Buscar el mismo patrón en otras páginas.** Cualquier grilla que no defina columnas bajo `md` y tenga hijos con contenido de `min-content` grande (tiras de miniaturas, carruseles, tablas, bloques de texto que no cortan) puede repetir el problema. Corregir donde corresponda con el mismo criterio: `min-w-0` en el hijo de grilla.
6. **Correr los checks del proyecto**: lint, typecheck y tests, con los comandos que ya use el repositorio.

---

## Criterios de aceptación

- Con un viewport de 430px y un producto de 9 o más fotos, el ancho de scroll del documento es igual al ancho de la ventana (430px) y no hay scroll horizontal.
- La imagen principal mide aproximadamente **398px** (el ancho de la ventana menos el padding del contenedor), no 640px.
- La tira de miniaturas scrollea horizontalmente de forma independiente, sin empujar el layout de la página.
- Desde el breakpoint `md` en adelante, el layout de dos columnas se ve exactamente igual que antes.
- Lint, typecheck y tests del proyecto quedan en verde.

---

## Qué no hacer

- No cambiar los tamaños de las miniaturas (`h-16 w-16`) ni de la imagen principal, ni el `gap`.
- No usar `overflow-x: hidden` en `body` ni en `html`: esconde el síntoma, pero el contenido sigue cortado y además se rompe el scroll de la tira de miniaturas.
- No cambiar el diseño ni el orden de los elementos: la corrección es exclusivamente de layout.

---

## Qué reportar

1. **Archivos cambiados**: rutas exactas y el diff aplicado.
2. **Test agregado**: ruta del test y su resultado, o por qué no se agregó si el proyecto no tiene tests E2E.
3. **Checks**: comandos de lint, typecheck y tests ejecutados, con su resultado.
4. **Medición**: ancho de scroll antes y después del fix con viewport de 430px (esperado: 657 → 430), y confirmación de que desde `md` el layout no cambió.
5. **Otros lugares**: si se encontró el mismo patrón en otras páginas, listarlas y decir si se corrigieron o quedan pendientes.
