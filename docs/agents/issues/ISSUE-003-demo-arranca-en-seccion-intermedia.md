# ISSUE-003 — La demo arranca en la sección 6 y la numeración no coincide con la navegación

## Información General

| Campo | Valor |
|-------|-------|
| **ID** | `ISSUE-003` |
| **Fecha** | 2026-12-02 |
| **Reportado por** | dvyd (humano) |
| **Prioridad** | Alta |
| **Estado** | Resuelto — commit de cierre tras GATE 3 |
| **Entorno** | Demo (`mock/`) |

## Descripción

Al abrir la demo `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` sin hash en
la URL, no se muestra el inicio (`#inicio`) sino la sexta sección («Por si lo
olvidas»). Como el modo paginado oculta todas las secciones salvo la activa, el
visitante nunca ve la portada ni el principio del relato.

Además, los números que aparecen en el encabezado de cada sección
(`.section-no`, p. ej. «04 / ENTRE NOSOTROS») no coinciden con los que muestra la
navegación inferior (`#sectorNav`, p. ej. «05 / 10»). La numeración del
encabezado y la de la navegación usan criterios distintos.

Se quiere conservar la demo tal cual: mismas secciones, storytelling, fotos y
textos.

## Pasos para Reproducir

1. Abrir `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` en el navegador
   con la URL limpia, sin `#` (por ejemplo `file:///.../sorpresa_...html` o la
   raíz publicada en Cloudflare Pages).
2. Observar qué sección queda visible y qué marca `#sectorLabel`.
3. Comparar el número de `.section-no` del encabezado con el número mostrado en
   `#sectorLabel` para la misma sección.
4. Recargar con `Ctrl+F5` y repetir: el resultado es siempre el mismo.

## Comportamiento Esperado

1. Con la URL limpia, la demo debe abrir en la primera página («Inicio»).
2. Un hash válido (`#carta`, `#video`, etc.) debe abrir esa sección, y un hash
   desconocido debe degradar al inicio.
3. El número visible en la navegación debe coincidir con el `.section-no` del
   encabezado de la sección activa, sin duplicados ni saltos.

## Comportamiento Actual

1. La demo abre en la página 6 de 10 («05 / POR SI LO OLVIDAS»), no en Inicio.
2. Recargar mantiene el mismo arranque incorrecto, porque el fallo es
   determinista y no depende del historial del navegador.
3. La navegación numera 01–10 contando la portada, mientras el encabezado numera
   01–08 y omite portada y cierre: toda sección con `.section-no` aparece
   desplazada un número respecto a la navegación (ver tabla de evidencia).

## Evidencia

### Estructura de secciones

```text
$ grep -nE '<(section|main|/main)[ >]' mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html
849:<section class="hero" id="inicio">
863:<main>
864:<section class="section" id="memories">
877:<section class="section" id="momentos">
888:<section class="section" id="detalles">
899:<section class="section" id="secretos">
918:<section class="section">            <-- sin id
930:<section class="section" id="cuando">
945:<section class="section" id="carta">
967:<section class="section" id="video">
974:<section class="section" id="final">
983:</main>
```

### Código de arranque (final del script de paginación)

```js
const secs=[...document.querySelectorAll('.hero, main > .section')];
...
const h=location.hash.slice(1);
const start=Math.max(0,secs.findIndex(s=>s.id===h));
setPage(start,true);
```

Con la URL limpia, `h` es `''`; `s.id === ''` es cierto para la sección de la
línea 918 (sin `id`), que ocupa el índice 5. Por eso `start === 5` y no `0`.

### Correspondencia índice / encabezado / navegación

Con el árbol de trabajo actual (`.section-no` de «Por si lo olvidas» ya corregido
de `04` a `05`):

| Índice en `secs` | `id` | `.section-no` (encabezado) | `#sectorLabel` (navegación) |
|---|---|---|---|
| 0 | `inicio` | — (portada) | `01 / 10` Inicio |
| 1 | `memories` | `01 / ARCHIVO` | `02 / 10` ARCHIVO |
| 2 | `momentos` | `02 / MÁS DE NOSOTROS` | `03 / 10` MÁS DE NOSOTROS |
| 3 | `detalles` | `03 / ENTRE NOSOTROS` | `04 / 10` ENTRE NOSOTROS |
| 4 | `secretos` | `04 / MENSAJES PRIVADOS` | `05 / 10` MENSAJES PRIVADOS |
| 5 | **—** | `05 / POR SI LO OLVIDAS` | `06 / 10` POR SI LO OLVIDAS |
| 6 | `cuando` | `06 / PARA CUALQUIER DÍA` | `07 / 10` PARA CUALQUIER DÍA |
| 7 | `carta` | `07 / LA CARTA` | `08 / 10` LA CARTA |
| 8 | `video` | `08 / EN PERSONA` | `09 / 10` EN PERSONA |
| 9 | `final` | — (cierre) | `10 / 10` Final |

En el commit `78ab1ef` el encabezado de la línea 919 todavía dice `04`, de modo
que la secuencia publicada es `01, 02, 03, 04, 04, 06, 07, 08` (duplicado y salto).

### Estado de Git

```text
$ git status -sb
## develop...origin/develop
 M mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html
```

La única modificación sin commitear es precisamente el cambio `.section-no` de
`04` a `05`. No forma parte de un plan aprobado; se decide en GATE 1 si se
incorpora al arreglo o se revierte.

### Capturas de pantalla

Pendientes de adjuntar por el humano: carga inicial y comparación
encabezado/navegación.

## Contexto Técnico

| Campo | Valor |
|-------|-------|
| **Componente** | `mock/` — demo estática para Adrián |
| **Fichero** | `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` (~1,4 MB) |
| **Rama** | `develop` (documentación); el arreglo irá en `bugfix/...` si se aprueba |
| **Commit de partida** | `78ab1ef` (repositorio SHA-1) |
| **Navegador** | Cualquiera con soporte de `Element.prototype.scrollIntoView` y `history.replaceState` |
| **Zonas afectadas** | Script de paginación (`setPage`, arranque por hash), sección sin `id`, `.section-no`, `#sectorLabel` |

## Análisis de Causa Raíz

Dos defectos independientes que se refuerzan:

1. **Arranque**: la búsqueda del hash inicial no distingue «sin hash» de «hash
   que coincide con un elemento sin `id`». `findIndex` sobre `s.id === ''`
   devuelve la primera sección sin `id` (índice 5, «Por si lo olvidas») en lugar
   de `-1`, que habría caído en el `Math.max(0, ...)` y abierto el inicio.
2. **Numeración**: la navegación numera por posición absoluta dentro de `secs`
   (incluye portada y cierre), mientras `.section-no` numera solo las secciones
   intermedias. Son dos espacios de numeración distintos, así que el desfase es
   estructural y no un error puntual de una etiqueta.

Detalle completo en `RESEARCH-003-arranque-y-numeracion-de-la-demo.md`.

## Solución Propuesta

Aprobada en GATE 1 y detallada en `PLAN-003-arranque-y-numeracion-demo.md`:

1. Guarda explícita del hash: sin hash o con hash desconocido se abre en portada.
2. `id="sepas"` para la sección de la línea 918, sin enlace nuevo en la barra.
3. La navegación toma número y nombre de `.section-no`, eliminando el desfase por
   construcción (se retira el total `NN / 10`).
4. Se conserva el cambio `.section-no` `04 → 05` que ya estaba en el árbol de
   trabajo.

No se tocan fotos, textos, storytelling ni animaciones.

## Resolución

| Campo | Valor |
|-------|-------|
| **Resuelto por** | `software-architect` (GATE 1, 2 y 3 del humano) |
| **Fecha de resolución** | 2026-12-02 |
| **Commit** | Commit de cierre de `ISSUE-003` tras GATE 3 |
| **Notas** | Verificado con 16/16 comprobaciones automatizadas sobre el script real de la demo. Queda la comprobación visual en navegador y a 360 px. |
