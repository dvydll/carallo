---
title: "Plan: Desplegar la demo en Cloudflare Pages"
description: "Publicar mock/ sin build, con raíz limpia y noindex, desde la rama develop"
summary: "Añadir _redirects y _headers en mock/ y dejar la configuración lista para el humano"
createdAt: "2026-12-01T00:00:00Z"
tags: ["deploy", "cloudflare-pages", "demo", "estatico"]
author: "software-architect"
status: "Aplicado en local; GATE 3 aprobado. Pendiente de verificación en Pages."
metadata:
  issueRef: "ISSUE-002"
  rootCause: "La demo está versionada pero no tiene entrypoint web ni configuración de hosting"
  filesToModify:
    - "mock/_redirects"
    - "mock/_headers"
    - "docs/agents/issues/ISSUE-002-despliegue-estatico-cloudflare-pages.md"
    - "docs/agents/research/RESEARCH-002-opciones-despliegue-estatico.md"
    - "docs/agents/adr/ADR-002-despliegue-estatico-cloudflare-pages.md"
    - "docs/agents/plans/PLAN-002-despliegue-estatico-cloudflare-pages.md"
    - "docs/agents/issues/README.md"
    - "docs/agents/research/README.md"
    - "docs/agents/adr/README.md"
    - "docs/agents/plans/README.md"
  previousAttempts:
    - "RESEARCH-002 descartó GitHub Pages y Netlify; ADR-002 eligió Cloudflare Pages desde develop"
---

## Contexto

### El Problema

La demo para Adrián existe como un HTML estático en `mock/`, pero no es accesible públicamente: no hay configuración de hosting ni entrypoint en la raíz. El humano quiere publicarla gratis en Cloudflare Pages, con enlace público, URL limpia y sin que los buscadores la indexen.

### Diagnóstico

- El fichero pesa ~1,4 MB y no tiene assets locales ni build.
- `AGENTS.md`, `docs/` y `CHANGELOG.md` no deben publicarse.
- Cloudflare Pages admite `_redirects` con proxy `200` y `_headers` con `X-Robots-Tag`.
- La documentación oficial recomienda aplicar `noindex` a `*.pages.dev` y a las URLs de preview.
- GATE 1 y GATE 1b aprobados; ADR-002 decide producción desde `develop`.

## Causas Raíz

| # | Causa | Archivo | Líneas | Impacto |
|---|-------|---------|--------|---------|
| 🔴 1 | No existe entrypoint web para la demo | `mock/` | — | **Alta**: la URL raíz no sirve la demo |
| 🔴 2 | No hay configuración de Pages | Repo | — | **Alta**: no hay sitio publicado |
| 🟡 3 | Publicar desde la raíz expondría documentación interna | Raíz del repo | — | **Media**: mitigado con salida `mock/` |
| 🟡 4 | La demo podría aparecer en buscadores | Sitio público | — | **Media**: mitigado con `noindex` |

## Solución Propuesta

### Cambio 1: Rama de trabajo

Crear `feature/despliegue-estatico` desde `develop`.

Aunque el cambio es de ficheros de configuración web (`_redirects`, `_headers`), se trata de contenido servido públicamente; se usa rama GitFlow en lugar de tocar `develop` directamente.

### Cambio 2: `mock/_redirects` — raíz limpia

Contenido exacto:

```txt
# Sirve la demo en la raíz sin cambiar la URL visible
/   /sorpresa_seis_meses_adrian_rojo_azul_dorado.html   200
```

Cloudflare Pages interpreta la regla `200` como proxy/rewrite con ruta relativa. No se duplica el HTML y el enlace compartido queda en `/`.

### Cambio 3: `mock/_headers` — evitar indexación

Contenido exacto, siguiendo el ejemplo de la documentación oficial:

```txt
# Evita que las URLs de Pages y sus previews aparezcan en buscadores
https://:project.pages.dev/*
  X-Robots-Tag: noindex

https://:version.:project.pages.dev/*
  X-Robots-Tag: noindex
```

Esto cubre producción y preview sin afectar a un posible dominio propio futuro.

### Cambio 4: Estados del proceso

Solo tras GATE 3:

- `ISSUE-002`: `Resuelto — commit de cierre creado tras GATE 3`, con referencia sin hash.
- `RESEARCH-002`: `GATE 1 aprobado`.
- `ADR-002`: `Aceptado (GATE 1b aprobado)`.
- `PLAN-002`: `Aplicado — commit de cierre creado tras GATE 3`.

### Cambio 5: Verificación y configuración humana

Verificación local (agente):

```bash
git status --short --branch
cat mock/_redirects
cat mock/_headers
git check-ignore -v mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html || echo 'no ignorado'
git rev-parse --show-object-format
```

Verificación remota (humano, tras push y deploy):

```bash
curl -sS -o /dev/null -w '%{http_code}\n' https://<proyecto>.pages.dev/
curl -sSI https://<proyecto>.pages.dev/ | grep -i 'x-robots-tag'
curl -sS https://<proyecto>.pages.dev/ | grep -i 'Adrián' | head -1
```

Resultado esperado: `200`, presencia de `X-Robots-Tag: noindex` y contenido de la demo.

## Archivos Afectados

| # | Archivo | Cambio | Prioridad |
|---|---------|--------|-----------|
| 1 | `feature/despliegue-estatico` | Rama creada desde `develop` | 🔴 Crítico |
| 2 | `mock/_redirects` | Nuevo; proxy de raíz | 🔴 Crítico |
| 3 | `mock/_headers` | Nuevo; `noindex` | 🔴 Crítico |
| 4 | `ISSUE-002` y su índice | Estado de cierre | 🟡 Preventivo |
| 5 | `RESEARCH-002` y su índice | Estado de cierre | 🟡 Preventivo |
| 6 | `ADR-002` y su índice | Estado de cierre | 🟡 Preventivo |
| 7 | `PLAN-002` y su índice | Estado de cierre | 🟡 Preventivo |

No se modifica el HTML de la demo.

## Diagrama

```mermaid
flowchart TD
    A["GATE 2 aprueba PLAN-002"] --> B["Crear feature/despliegue-estatico desde develop"]
    B --> C["Añadir mock/_redirects"]
    C --> D["Añadir mock/_headers con noindex"]
    D --> E["Actualizar estados tras GATE 3"]
    E --> F["GATE 3: revisar diff"]
    F --> G["Commit local"]
    G --> H["Humano: push y crear proyecto en Cloudflare Pages"]
    H --> I["Verificar URL, 200 y X-Robots-Tag"]
```

## Checklist de Implementación

### Cambios críticos

- [ ] Rama `feature/despliegue-estatico` creada desde `develop`.
- [ ] `mock/_redirects` contiene la regla `/ → HTML` con `200`.
- [ ] `mock/_headers` contiene las dos reglas `X-Robots-Tag: noindex`.
- [ ] El HTML de la demo no se ha modificado.
- [ ] No se publica la raíz del repositorio como directorio de salida.

### Cambios preventivos

- [ ] Estados de ISSUE/RESEARCH/ADR/PLAN actualizados tras GATE 3.
- [ ] Índices `docs/agents/**/README.md` coherentes.
- [ ] Sin secretos ni credenciales en el diff.

### Verificación

- [ ] `git diff --check` sin errores propios.
- [ ] `git rev-parse --show-object-format` → `sha256`.
- [ ] Commit local con mensaje `feat(deploy): publicar demo en cloudflare pages`.
- [ ] **No se ejecuta `git push` por agentes.**
- [ ] Humano verifica `200`, `X-Robots-Tag: noindex` y contenido en la URL pública.

## Tiempo Estimado

| Fase | Duración |
|------|----------|
| Crear rama y ficheros de configuración | 10 min |
| Actualizar estados e índices | 10 min |
| Verificación local y commit | 10 min |
| Configuración de Cloudflare por el humano | 10 min |
| **Total** | **~40 min** |

## Riesgos Identificados

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|--------------|---------|------------|
| R1 | La regla `200` no se aplica por error de sintaxis | Baja | Medio | Verificar `_redirects` y probar `curl` tras deploy |
| R2 | `noindex` no cubre algún preview | Baja | Bajo | Incluir patrón `https://:version.:project.pages.dev/*` |
| R3 | Se publica `docs/` por configurar salida raíz | Media | Alto | Documentar explícitamente output directory `mock/` |
| R4 | Agente ejecuta push | Baja | Alto | Prohibición absoluta en `AGENTS.md` y checklist |
| R5 | Cloudflare limita crear proyecto en cuenta nueva | Media | Bajo | Esperar 48 h si aplica; documentado en RESEARCH-002 |
