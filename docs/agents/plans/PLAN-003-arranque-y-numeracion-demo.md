---
title: "Plan: Corregir el arranque y la numeración de la demo"
description: "Abrir siempre en portada con URL limpia y unificar el número de la navegación con el del encabezado"
summary: "Guarda explícita del hash, id para la sección huérfana y navegación derivada de .section-no; sin tocar fotos ni textos"
createdAt: "2026-12-02T00:00:00Z"
tags: ["demo", "bugfix", "navegacion", "hash"]
author: "software-architect"
status: "Aplicado — commit de cierre tras GATE 3"
metadata:
  issueRef: "ISSUE-003"
  rootCause: "findIndex con hash vacío coincide con la sección sin id (índice 5) y la navegación numera en un espacio distinto al de .section-no"
  filesToModify:
    - "mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html"
    - "docs/agents/issues/ISSUE-003-demo-arranca-en-seccion-intermedia.md"
    - "docs/agents/research/RESEARCH-003-arranque-y-numeracion-de-la-demo.md"
    - "docs/agents/plans/PLAN-003-arranque-y-numeracion-demo.md"
    - "docs/agents/issues/README.md"
    - "docs/agents/research/README.md"
    - "docs/agents/plans/README.md"
  previousAttempts:
    - "RESEARCH-003 documentó las dos causas raíz y las alternativas; GATE 1 aprobó la opción A de numeración"
---

## Contexto

### El Problema

La demo abre en la página 6 («Por si lo olvidas») en lugar de la portada cuando
la URL no lleva hash, y el número que pinta la navegación inferior no coincide
con el `.section-no` del encabezado de la misma sección. El visitante nunca ve el
inicio del relato, y el desfase numérico resta credibilidad al conjunto.

Decisiones ya tomadas en **GATE 1** (2026-12-02):

1. Causa raíz validada tal como está en `RESEARCH-003`.
2. Numeración: la navegación toma número y nombre de `.section-no` (opción A).
3. El cambio `.section-no` `04 → 05` que ya está en el árbol de trabajo se
   integra en el arreglo.
4. Se añade `id="sepas"` a la sección huérfana, sin enlace nuevo en la barra
   superior.
5. Alcance cerrado: solo arranque y numeración. Fotos, textos, storytelling y
   animaciones no se tocan.

### Diagnóstico

- `secs` tiene 10 elementos; el índice 5 (línea 918) no tiene `id`.
- Con `h === ''`, `secs.findIndex(s => s.id === h)` devuelve 5 en lugar de `-1`:
  `setPage(5)` y página 6 visible.
- `label` usa `i+1` sobre `secs.length` (01–10); `.section-no` numera 01–08 y
  omite portada y cierre. Son espacios distintos.
- El commit `78ab1ef` publica `01, 02, 03, 04, 04, 06, 07, 08`; el árbol de
  trabajo ya corrige el segundo `04` a `05`.

## Causas Raíz

| # | Causa | Archivo | Líneas | Impacto |
|---|-------|---------|--------|---------|
| 🔴 1 | `findIndex` con hash vacío coincide con el primer elemento sin `id` | `mock/sorpresa_...html` | 1032–1033 | **Alta**: arranque en página 6 |
| 🔴 2 | La sección del índice 5 no tiene `id` | `mock/sorpresa_...html` | 918 | **Alta**: provoca el falso positivo y la deja sin deep link |
| 🟡 3 | La navegación numera por posición absoluta, no por `.section-no` | `mock/sorpresa_...html` | 1004, 1015 | **Media**: desfase de +1 en todas las secciones |
| 🟡 4 | `.section-no` duplicado (`04` dos veces) en el commit base | `mock/sorpresa_...html` | 919 | **Media**: secuencia con duplicado y salto; ya corregido en el árbol de trabajo |

## Solución Propuesta

### Cambio 1: Rama de trabajo

Crear `bugfix/arranque-y-numeracion-demo` desde `develop`.

El cambio afecta a código servido (HTML) y a documentación. La rama arrastra los
cambios pendientes del árbol de trabajo (docs de ISSUE/RESEARCH y el ajuste
`.section-no` `04 → 05`), que así quedan incluidos en un único commit tras
**GATE 3**.

### Cambio 2: `id` para la sección huérfana — línea 918

```html
-<section class="section">
+<section class="section" id="sepas">
```

Sin enlace nuevo en `.nav`: la sección pasa a ser direccionable (`#sepas`) y
`setPage` deja de escribir una URL sin hash al navegar a ella.

### Cambio 3: guarda explícita del hash inicial — líneas 1032–1033

```js
-const h=location.hash.slice(1);const start=Math.max(0,secs.findIndex(s=>s.id===h));
-setPage(start,true);
+const h=location.hash.slice(1);
+const start=h?secs.findIndex(s=>s.id===h):-1;
+setPage(start<0?0:start,true);
```

Cubre los tres casos: URL limpia → portada; hash válido → deep link; hash
desconocido → portada. Deja de depender de que ninguna sección carezca de `id`.

### Cambio 4: navegación derivada de `.section-no` — líneas 1004–1005 y 1015

Sustituir el array `names` por metadatos con número y nombre:

```js
-const names=secs.map((el,i)=>{const n=el.querySelector('.section-no');return i===0?'Inicio':(n?n.textContent.split('/').pop().trim():'Final');});
-names[names.length-1]='Final';
+const metas=secs.map((el,i)=>{
+  const n=el.querySelector('.section-no');
+  if(n){const [num,...rest]=n.textContent.split('/');return {num:num.trim(),name:rest.join('/').trim()};}
+  return {num:'♡',name:i===0?'Inicio':'Final'};
+});
```

Y componer el label con esos metadatos:

```js
-label.innerHTML=String(i+1).padStart(2,'0')+' / '+String(secs.length).padStart(2,'0')+'<small>'+names[i]+'</small>';
+label.innerHTML=metas[i].num+'<small>'+metas[i].name+'</small>';
```

Formato resultante (dos líneas, sin total):

| Página | Línea principal | Línea secundaria |
|---|---|---|
| Portada | `♡` | `INICIO` |
| ARCHIVO | `01` | `ARCHIVO` |
| … | … | … |
| POR SI LO OLVIDAS | `05` | `POR SI LO OLVIDAS` |
| EN PERSONA | `08` | `EN PERSONA` |
| Cierre | `♡` | `FINAL` |

Coincide por construcción con el encabezado: si mañana se añade una sección
numerada, la navegación la refleja sin tocar JS. Se elimina el total `NN / 10`
porque contaba portada y cierre, justo el criterio que causaba el desfase.

### Cambio 5: estados del proceso (solo tras GATE 3)

- `ISSUE-003`: `Resuelto — commit de cierre tras GATE 3`.
- `RESEARCH-003`: `GATE 1 aprobado` (ya actualizado).
- `PLAN-003`: `Aplicado — commit de cierre tras GATE 3`.
- Índices `docs/agents/**/README.md` coherentes.

## Archivos Afectados

| # | Archivo | Cambio | Prioridad |
|---|---------|--------|-----------|
| 1 | `mock/sorpresa_...html` línea 918 | `id="sepas"` | 🔴 Crítico |
| 2 | `mock/sorpresa_...html` líneas 1032–1033 | Guarda de arranque | 🔴 Crítico |
| 3 | `mock/sorpresa_...html` líneas 1004–1005, 1015 | Label desde `.section-no` | 🔴 Crítico |
| 4 | `mock/sorpresa_...html` línea 919 | Conservar `05` ya presente en el árbol de trabajo | 🟡 Preventivo |
| 5 | `ISSUE-003`, `RESEARCH-003`, `PLAN-003` e índices | Estados de cierre | 🟡 Preventivo |

No se modifican textos, fotos, base64, CSS ni animaciones.

## Diagrama

```mermaid
flowchart TD
    A["GATE 2 aprueba PLAN-003"] --> B["Crear bugfix/arranque-y-numeracion-demo"]
    B --> C["Añadir id=sepas (línea 918)"]
    C --> D["Guarda del hash (1032-1033)"]
    D --> E["Label desde .section-no (1004, 1015)"]
    E --> F["Verificar en navegador las 10 páginas"]
    F --> G["GATE 3: revisar diff"]
    G --> H["Commit local y merge a develop"]
```

## Checklist de Implementación

### Cambios críticos

- [x] Rama `bugfix/arranque-y-numeracion-demo` creada desde `develop`.
- [x] Línea 918: `<section class="section" id="sepas">`.
- [x] Arranque: `h` vacío → `-1` → `setPage(0)`; hash desconocido → portada.
- [x] `metas` reemplaza a `names`; label = número + `<small>` nombre.
- [x] `.section-no` de «Por si lo olvidas» se mantiene en `05`.
- [x] Ningún texto, foto, base64, CSS ni animación modificados.

### Verificación

- [x] URL limpia → portada visible; el formato `NN / 10` ya no aparece.
- [x] `#memories`, `#secretos`, `#sepas`, `#cuando`, `#carta`, `#video` y `#final`
      abren su sección.
- [x] `#noexiste` → portada.
- [x] Recorrido completo con Anterior/Siguiente: 10 páginas, sin saltos.
- [x] Para cada página, número y nombre coinciden con su `.section-no`.
- [x] Portada y cierre muestran `♡` + nombre.
- [x] Recarga/URL: portada limpia el hash; las páginas con `id` lo conservan.
- [ ] Vista a 360 px: el label no desborda (verificación humana en GATE 3).
- [x] `git diff --check` limpio y diff limitado a las líneas previstas.
- [ ] Commit local tras GATE 3; **sin `git push`**.

Verificación automatizada (desechable, fuera del repo): un script en Node ejecuta
el IIFE de paginación extraído del propio HTML sobre un DOM mínimo construido con
los `id` y `.section-no` reales del fichero. Resultado: **16/16 comprobaciones
correctas**, incluida la correspondencia uno a uno encabezado/navegación en las
10 páginas. Queda pendiente la comprobación visual en navegador y a 360 px.

## Tiempo Estimado

| Fase | Duración |
|------|----------|
| Rama y tres retoques en el HTML | 10 min |
| Verificación manual en navegador | 10 min |
| Estados e índices | 10 min |
| **Total** | **~30 min** |

## Riesgos Identificados

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|--------------|---------|------------|
| R1 | El label más largo desborda el pill en móvil | Media | Bajo | Dos líneas y `min-width` actual; revisar a 360 px |
| R2 | Al crear la rama se pierde o se mezcla el cambio `04 → 05` | Baja | Medio | `git status` antes y después; el cambio viaja en el árbol de trabajo |
| R3 | `#sepas` sin enlace en `.nav` deja la barra sin elemento activo | Alta | Bajo | Aceptado en GATE 1; el indicador principal es el label |
| R4 | Recargar en una página con hash no vuelve a portada | Media | Bajo | Comportamiento deseado del deep link; solo la URL limpia abre en portada |
| R5 | Tocar por error el base64 de las fotos | Baja | Alto | Ediciones puntuales por línea; revisar que el diff no incluya líneas largas |
