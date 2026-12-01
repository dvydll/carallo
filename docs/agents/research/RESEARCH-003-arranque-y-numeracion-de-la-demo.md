# RESEARCH-003 — Arranque por hash y numeración de secciones en la demo

- **Issue**: `ISSUE-003-demo-arranca-en-seccion-intermedia.md`
- **Fecha**: 2026-12-02
- **Estado**: GATE 1 aprobado (2026-12-02)
- **Alcance**: `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html`
- **Commit de partida**: `78ab1ef` (rama `develop`, repositorio SHA-1)

## 1. Síntoma

Al abrir la demo con la URL limpia (sin `#`), se muestra la sexta página
(«Por si lo olvidas») en lugar de la portada. Además, el número del encabezado de
cada sección no coincide con el que pinta la navegación inferior.

## 2. Método

1. Revisión del estado de Git y del árbol de trabajo.
2. Extracción de la estructura de secciones (`<section>`, `id`, `.section-no`).
3. Lectura del script de paginación completo (arranque, `setPage`, intercepción
   de `scrollIntoView`, enlaces de la barra superior).
4. Simulación mental del arranque con `location.hash` vacío, con hash válido y
   con hash desconocido.
5. Comparación de los dos espacios de numeración implicados.

No se ha ejecutado la demo en navegador: el fallo es determinista y se deduce
del código. La verificación en navegador queda para el GATE 3.

## 3. Estructura real de `secs`

`secs = [.hero, ...main > .section]`, es decir 10 elementos en este orden:

| Índice | Elemento | `id` | `.section-no` | Enlace en `.nav` |
|---|---|---|---|---|
| 0 | `section.hero` | `inicio` | — | — |
| 1 | `section.section` | `memories` | `01 / ARCHIVO` | Historia |
| 2 | `section.section` | `momentos` | `02 / MÁS DE NOSOTROS` | Más momentos |
| 3 | `section.section` | `detalles` | `03 / ENTRE NOSOTROS` | Recuerdos |
| 4 | `section.section` | `secretos` | `04 / MENSAJES PRIVADOS` | Secretos |
| 5 | `section.section` | **(ninguno)** | `05 / POR SI LO OLVIDAS` | — |
| 6 | `section.section` | `cuando` | `06 / PARA CUALQUIER DÍA` | Abre cuando |
| 7 | `section.section` | `carta` | `07 / LA CARTA` | Carta |
| 8 | `section.section` | `video` | `08 / EN PERSONA` | Vídeo |
| 9 | `section.section` | `final` | — | — |

Dos secciones quedan fuera de la numeración de encabezado (portada y cierre) y la
sección del índice 5 queda fuera de la barra superior. Esa asimetría es la raíz
del desfase.

## 4. Causa raíz A — arranque en la página 6

Código relevante (final del segundo `<script>`):

```js
const h=location.hash.slice(1);
const start=Math.max(0,secs.findIndex(s=>s.id===h));
setPage(start,true);
```

Con la URL limpia, `h === ''`. La comparación `s.id === h` es cierta para
cualquier elemento **sin** `id`, y el primero es el índice 5. Por tanto:

```text
h = ''  →  findIndex(...) = 5  →  Math.max(0,5) = 5  →  setPage(5)  →  «05 / POR SI LO OLVIDAS» renderizada como 6 de 10
```

La intención evidente era `-1` (no encontrado) y caer al inicio, pero un
elemento sin `id` produce un falso positivo. El fallo no depende del historial
del navegador: se reproduce en cada carga limpia, y persiste al recargar.

```mermaid
flowchart TD
    A["Carga de la página"] --> B{"¿location.hash vacío?"}
    B -->|"Sí (h = '')"| C["findIndex busca s.id === ''"]
    C --> D["Coincide la sección sin id (índice 5)"]
    D --> E["setPage(5): página 6 visible"]
    B -->|"No"| F{"¿Existe el id?"}
    F -->|"Sí"| G["setPage(k): deep link correcto"]
    F -->|"No"| H["findIndex = -1 → inicio"]
```

Agravante: `setPage(5, true)` conserva el scroll, así que la página aparece
arriba y sin contexto de que existía un inicio. Como `body.paged` oculta todas
las secciones salvo `.page-active`, el visitante no puede «subir» a la portada.

## 5. Causa raíz B — dos espacios de numeración

- **Encabezado**: `.section-no` numera solo las secciones intermedias, `01`–`08`;
  portada y cierre no llevan número.
- **Navegación**: `label` compone `String(i+1).padStart(2,'0') + ' / ' + total`,
  donde `i` es la posición absoluta en `secs` y `total = secs.length = 10`. La
  portada cuenta como `01`.

Consecuencia: toda sección numerada aparece un número por encima en la
navegación (`01 / ARCHIVO` → `02 / 10`). No es una etiqueta mal escrita: son dos
sistemas distintos.

Estado del árbol de trabajo: hay una modificación sin commitear que cambia
`.section-no` de «Por si lo olvidas» de `04` a `05`. Sin ella, el commit
`78ab1ef` publica la secuencia `01, 02, 03, 04, 04, 06, 07, 08` (duplicado `04` y
salto de `05`). Con ella, la secuencia queda `01`–`08` sin huecos. Es un arreglo
parcial válido, pero ajeno a un plan aprobado: debe decidirse en GATE 1 si se
conserva dentro del arreglo o se revierte.

Además, `names` se construye con `n.textContent.split('/').pop().trim()`, de modo
que la navegación reutiliza el texto descriptivo del encabezado pero **no** su
número: de ahí que el nombre coincida y el número no.

## 6. Alternativas para el arranque

| Opción | Cambio | Valoración |
|---|---|---|
| **A. Guarda explícita del hash** | `const k = h ? secs.findIndex(...) : -1; setPage(k < 0 ? 0 : k, true)` | **Recomendada**. 2 líneas, corrige URL limpia, hash desconocido y hash válido. No toca diseño ni contenido. |
| B. Eliminar la lectura del hash | `setPage(0, true)` | Rompe los deep links (`#carta`, `#video`) y los enlaces de la barra superior. Descartada. |
| C. Filtrar elementos con `id` | `secs.filter(s=>s.id)` | Cambia los índices de paginación y rompe la correspondencia con `.nav`. Descartada. |
| D. Añadir `id` a la sección del índice 5 sin tocar la guarda | Solo `id="sepas"` | No corrige la URL limpia (`h=''` seguiría sin coincidir, pero el resultado pasaría a `-1` → inicio). Funcionaría por accidente: dependería de que no exista ninguna sección sin `id`. Frágil. Descartada como solución única. |

**Recomendación**: aplicar A y, además, añadir `id` a la sección del índice 5
(ver §7) para que todas las secciones sean direccionables y el arranque no
dependa de un detalle accidental del marcado.

## 7. `id` para la sección del índice 5

Título: «Cosas que quiero que **sepas**». Propuesta de `id`: `sepas` (alternativas:
`promesas`, `recuerda`). No se añade enlace en la barra superior salvo decisión
explícita del humano: es un cambio visible de navegación y el issue pide
conservar la demo. Con `id`, esa página se vuelve enlazable y `setPage` deja de
escribir la URL sin hash cuando se navega a ella.

## 8. Alternativas para la numeración

| Opción | Planteamiento | Pros | Contras |
|---|---|---|---|
| **A. Una sola fuente de verdad** | La navegación pinta el número y el nombre tomados de `.section-no`; portada y cierre muestran solo su nombre | Cero desfase por construcción; no se reescribe ningún texto; una sección nueva con número aparece bien sin tocar JS | Cambia el formato del label (desaparece el total `NN / 10`); hay que decidir qué mostrar en portada y cierre |
| B. Encabezados al espacio absoluto | Renumerar los encabezados a `02`–`09` y numerar portada (`01`) y cierre (`10`) | Una única secuencia `01`–`10` en toda la demo | Toca 8 textos existentes y añade número a portada y cierre: altera el diseño y el storytelling. Contradice «conservar la demo» |
| C. Navegación solo de contenido | Numerar `01`–`09` incluyendo el cierre, portada sin número | Secuencia continua y total significativo | Obliga a añadir `.section-no` al cierre y a reescribir su encabezado; sigue habiendo dos espacios |
| D. No tocar la numeración | Solo arreglar el arranque | Mínimo riesgo | No resuelve la incoherencia reportada |

**Recomendación (A), con formato de dos líneas para no romper el layout**
(`.sector-label` mide 118 px y ya usa `<small>` para el nombre):

```text
línea principal:  05
línea secundaria: POR SI LO OLVIDAS
```

- Sección con `.section-no`: se parte por `/` → número y descriptor.
- Portada: principal `♡` (o vacío), secundaria `Inicio`.
- Cierre: principal `♡` (o vacío), secundaria `Final`.
- Si en el futuro una sección no tiene `.section-no`, se degrada a su posición
  actual para no romper nada.

Punto abierto para GATE 1: si se prefiere conservar un total, la variante sería
`05 / 08` (8 = secciones numeradas) y `— / 08` en portada y cierre. Implica
mostrar un total que no cuenta las dos páginas sin número; hay que decidirlo.

## 9. Riesgos y efectos colaterales

| Riesgo | Mitigación |
|---|---|
| El label cambia de longitud y desborda en móvil | Mantener dos líneas y `min-width` actual; verificar a 360 px en GATE 3 |
| `history.replaceState` sigue escribiendo hash solo para `i > 0` | Comportamiento deseado: la portada queda con URL limpia; el resto, enlazable |
| El cambio de `.section-no` sin commitear se pierde o se mezcla | Decidir en GATE 1: incluirlo en la rama `bugfix/` o revertirlo antes de empezar |
| La intercepción de `scrollIntoView` depende del índice | Al añadir `id` no cambia ningún índice; la guarda del hash no la toca |
| Enlaces `#...` de la barra superior | Ya pasan por `setPage(k)`; el arreglo no los altera |

## 10. Plan de verificación (GATE 3)

1. URL limpia → portada («Inicio»), `#sectorLabel` sin número absoluto.
2. `#carta`, `#video`, `#final` y `#sepas` → abren su sección.
3. `#noexiste` → portada.
4. Recorrer las 10 páginas con Anterior/Siguiente: sin páginas en blanco, sin
   saltos y con número de navegación igual al `.section-no`.
5. Recargar en cada página: la portada vuelve a la portada; las demás conservan
   su hash.
6. Comprobar que fotos, textos y animaciones no han cambiado (`git diff` acotado
   a las líneas tocadas).

## 11. Decisiones aprobadas en GATE 1 (2026-12-02)

| # | Pregunta | Decisión |
|---|---|---|
| 1 | Causa raíz | **Aprobada** tal como se describe en §4 y §5 |
| 2 | Numeración | **Opción A**: la navegación toma número y nombre de `.section-no`; sin total `NN / 10` |
| 3 | Cambio `04 → 05` sin commitear | **Se integra** en el arreglo y en el commit de cierre |
| 4 | `id` de la sección huérfana | **Se añade** `id="sepas"`, **sin** enlace nuevo en la barra superior |
| 5 | Alcance | **Cerrado** a arranque y numeración; sin tocar fotos, textos, storytelling ni animaciones |

Con estas decisiones se redacta `PLAN-003-arranque-y-numeracion-demo.md`.
