---
title: "Plan: Adaptar la estructura inicial a carallo"
description: "Ajustar AGENTS.md, plantillas, índices, .gitignore, mock/ y docs/wiki/ al contexto real del repositorio"
summary: "Dejar una base documental coherente y ejecutable antes de cualquier cambio de código"
createdAt: "2026-12-01T00:00:00Z"
tags: ["documentacion", "workflow", "gitflow", "demo"]
author: "software-architect"
status: "Aplicado — commit de cierre creado tras GATE 3"
metadata:
  issueRef: "ISSUE-001"
  rootCause: "Estructura importada de otros proyectos sin contextualizar; rama develop ausente y decisiones de alcance no registradas"
  filesToModify:
    - "AGENTS.md"
    - "CHANGELOG.md"
    - "docs/agents/issues/ISSUE-TEMPLATE.md"
    - "docs/agents/issues/README.md"
    - "docs/agents/research/README.md"
    - "docs/agents/adr/README.md"
    - "docs/agents/plans/README.md"
    - "docs/agents/prompts/commit.prompt.md"
    - "docs/agents/issues/ISSUE-001-adaptar-estructura-inicial.md"
    - "docs/agents/research/RESEARCH-001-estado-inicial-carallo.md"
    - "docs/agents/adr/ADR-001-modelo-de-ramas-y-alcance-documental.md"
    - ".gitignore"
    - "docs/wiki/README.md"
    - "mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html"
  previousAttempts:
    - "Reinicialización del repositorio en SHA-256 y commit raíz correcto; sin adaptación documental posterior"
---

> **Nota de ejecución (2026-12-01)**: el plan se aplicó en `develop`, fue revisado
> y aprobado en **GATE 3** y se cierra con un commit documental local. Las
> menciones a proyectos y stacks ajenos que aparecen en el texto son diagnóstico
> heredado ya corregido en la documentación activa; se conservan solo como
> trazabilidad del problema. No se ha ejecutado `git push`.

## Contexto

### El Problema

`carallo` tiene un commit raíz correcto (`9e590e9`, SHA-256, solo `README.md`) y una rama `develop` ya creada, pero la estructura documental añadida después sigue describiendo otros proyectos: Altadis Tracker, `inntrackWeb`, reservas de aparcamiento, `Core API`, `pnpm`, Java/Netty y formato GitLab Wiki con remoto GitHub.

Además, `AGENTS.md`, `CHANGELOG.md`, `docs/` y `mock/` están sin trackear, no hay `.gitignore` y `docs/wiki/` no existe como contenido. El resultado es un workflow que no puede ejecutarse literalmente y documentación que induciría a error a cualquier agente.

### Diagnóstico

- **GATE 0** aprobado: adaptar estructura, versionar `mock/`, crear `develop`, propósito demo/regalo para Adrián.
- **GATE 1** aprobado: `RESEARCH-001` válido.
- **GATE 1b** aprobado: `ADR-001` Opción A aceptada.
- Estado deseado: documentación propia, gates ejecutables, `mock/` trackeado, wiki aclarada, `develop` como base y `main` intacta hasta merge humano.

## Causas Raíz

| # | Causa | Archivo | Líneas | Impacto |
|---|-------|---------|--------|---------|
| 🔴 1 | Plantillas copiadas de otros proyectos con componentes y stacks ajenos | `AGENTS.md`, `docs/agents/**` | Múltiples | **Alta** |
| 🔴 2 | Workflow definido sobre `develop` cuando solo existía `main` | `AGENTS.md` | Flujo y reglas GitFlow | **Alta** (mitigado: `develop` ya creada) |
| 🟡 3 | Ausencia de `.gitignore` ante un `git add -A` con HTML de 1,45 MB | Raíz del repo | — | **Media** |
| 🟡 4 | `mock/` sin decisión documental pese a contener nombre y marca temporal | `mock/*.html` | 1077 líneas | **Media** (decisión ya tomada: versionar) |
| 🟡 5 | Referencia a “GitLab Wiki” con remoto GitHub y directorio vacío | `AGENTS.md`, `docs/wiki/` | Regla de documentación | **Media** |
| 🟡 6 | `commit.prompt.md` exige árbol limpio sin coordinarlo con los gates | `docs/agents/prompts/commit.prompt.md` | Texto completo | **Media** |
| 🟢 7 | Convenciones de nombres dispares (`plan-NNN` vs `PLAN-NNN`) | `docs/agents/plans/README.md` | Convención | **Baja** |

## Solución Propuesta

### Cambio 1: `AGENTS.md` — adaptar reglas al repo real

Reescribir los ejemplos y reglas heredadas:

- Propósito: `carallo`, demo/regalo para Adrián.
- Ramas: `develop` base documental; `main` solo releases; merge `develop` → `main` exclusivamente humano.
- Stack: eliminar Java/Netty/Hibernate y `pnpm --filter` hasta que exista código real; sustituir por “sin stack definido todavía”.
- Coordinación: usar `software-architect` como coordinador y añadirlo a la tabla de agentes.
- Wiki: aclarar que “formato GitLab Wiki” significa archivos planos `.md`, no dependencia de plataforma.
- Push: mantener la prohibición absoluta para agentes.

### Cambio 2: Plantillas e índices — quitar ruido heredado

- `ISSUE-TEMPLATE.md`: sustituir `inntrackWeb / inntrackServiciosRest / MySQL / Traefik` y `v2.1.x` por `carallo (demo/regalo)` y `commit <hash> / SHA-256`.
- `issues/README.md`: cambiar “Altadis Tracker” por `carallo` y mantener el registro `ISSUE-001`.
- `research/README.md`: cambiar “plataforma de reservas” por `carallo`; mantener `RESEARCH-001`.
- `adr/README.md`: cambiar “plataforma de reservas de aparcamiento” por `carallo`; mantener `ADR-001`.
- `plans/README.md`: cambiar introducción y fase MVP por un registro mínimo con `PLAN-001`; unificar convención a `PLAN-NNN-descripcion-corta.md`.
- `commit.prompt.md`: alinear con los gates: commitear solo archivos verificados tras GATE 3, sin exigir árbol limpio antes de tiempo.

### Cambio 3: `CHANGELOG.md` — español y semántica real

Sustituir encabezados `Added / Changed / Deprecated / Removed / Fixed / Security` por `Añadido / Cambiado / Obsoleto / Eliminado / Corregido / Seguridad`, y dejar `[Unreleased]` acorde con la documentación inicial, no con versiones inventadas.

### Cambio 4: `.gitignore` — nuevo fichero

Contenido mínimo propuesto:

```gitignore
# Sistema operativo / editores
.DS_Store
Thumbs.db
*.swp
.idea/
.vscode/

# Temporales y salida
tmp/
temp/
*.log

# Node (si aparece más adelante)
node_modules/
dist/
build/
```

No se ignorará `mock/`, porque el ADR-001 decide versionarlo.

### Cambio 5: `mock/` — versionar la demo

Incluir `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` en el commit. Se documenta en `docs/wiki/README.md` o en `README.md` que es una demo personal con dependencia de Google Fonts. No se modifica su contenido.

### Cambio 6: `docs/wiki/README.md` — nuevo fichero

Contenido propuesto:

```markdown
# Wiki de `carallo`

Los archivos de esta carpeta siguen el formato de GitLab Wiki (Markdown plano),
pero se versionan en este repositorio de GitHub como documentación normal.

Este directorio no depende de GitLab; solo conserva la convención de archivos
planos `.md` para poder mover la documentación sin conversión.
```

### Cambio 7: Estados del proceso

Al final de la implementación, tras GATE 3:

- `ISSUE-001`: estado `Resuelto`, commit registrado.
- `RESEARCH-001`: `GATE 1 aprobado`.
- `ADR-001`: estado `Aceptado` (de `Propuesto`).

Estos cambios se incluyen en el mismo commit documental, nunca antes de la aprobación.

## Archivos Afectados

| # | Archivo | Cambio | Prioridad |
|---|---------|--------|-----------|
| 1 | `AGENTS.md` | Adaptar propósito, ramas, stack, roles y wiki | 🔴 Crítico |
| 2 | `docs/agents/issues/ISSUE-TEMPLATE.md` | Sustituir contexto heredado | 🔴 Crítico |
| 3 | `docs/agents/issues/README.md` | Adaptar introducción y registro | 🟡 Preventivo |
| 4 | `docs/agents/research/README.md` | Adaptar introducción y registro | 🟡 Preventivo |
| 5 | `docs/agents/adr/README.md` | Adaptar introducción y registro | 🟡 Preventivo |
| 6 | `docs/agents/plans/README.md` | Adaptar introducción, registro y convención | 🔴 Crítico |
| 7 | `docs/agents/prompts/commit.prompt.md` | Alinear con gates | 🟡 Preventivo |
| 8 | `CHANGELOG.md` | Encabezados en español | 🟡 Preventivo |
| 9 | `.gitignore` | Nuevo | 🟡 Preventivo |
| 10 | `docs/wiki/README.md` | Nuevo | 🟡 Preventivo |
| 11 | `mock/*.html` | Versionar sin modificar | 🔴 Crítico |
| 12 | `ISSUE-001`, `RESEARCH-001`, `ADR-001` | Actualizar estados tras aprobación | 🟡 Preventivo |

## Diagrama

```mermaid
flowchart TD
    A["GATE 2 aprueba PLAN-001"] --> B["Adaptar AGENTS.md y plantillas"]
    B --> C["Crear .gitignore"]
    C --> D["Versionar mock/"]
    D --> E["Crear docs/wiki/README.md"]
    E --> F["Actualizar índices y estados de proceso"]
    F --> G["GATE 3: revisar git diff y secretos"]
    G --> H["Commit local conventional"]
    H --> I["Humano ejecuta push / merge"]
```

## Checklist de Implementación

### Cambios críticos

- [ ] `AGENTS.md` describe `carallo`, no otros proyectos.
- [ ] `develop` existe y está documentada como rama base.
- [ ] Plantillas sin referencias a Altadis, inntrack, aparcamientos ni `Core API`.
- [ ] `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` incluido en el commit.
- [ ] `docs/wiki/README.md` creado con la aclaración de formato.

### Cambios preventivos

- [ ] `.gitignore` creado.
- [ ] `CHANGELOG.md` en español.
- [ ] `commit.prompt.md` alineado con los gates.
- [ ] Convención `PLAN-NNN` unificada en índices.
- [ ] Estados de `ISSUE-001`, `RESEARCH-001` y `ADR-001` actualizados solo tras GATE 3.

### Verificación

- [ ] `git status --short --branch` muestra `## develop`.
- [ ] `git diff --check` sin errores.
- [ ] `grep -R "Altadis\|inntrack\|aparcamiento\|core-api" AGENTS.md docs` sin resultados relevantes.
- [ ] No hay secretos, credenciales ni tokens en el diff.
- [ ] `git rev-parse --show-object-format` sigue devolviendo `sha256`.
- [ ] No se ejecuta `git push` bajo ningún concepto.
- [ ] Commit creado con mensaje conventional, p. ej. `docs(workflow): adaptar estructura inicial a carallo`.

## Tiempo Estimado

| Fase | Duración |
|------|----------|
| Adaptar `AGENTS.md` | 20 min |
| Limpiar plantillas e índices | 20 min |
| `.gitignore` y `CHANGELOG.md` | 10 min |
| `mock/` y `docs/wiki/README.md` | 10 min |
| Actualización de estados y verificación | 10 min |
| **Total** | **~70 min** |

## Riesgos Identificados

| ID | Riesgo | Probabilidad | Impacto | Mitigación |
|----|--------|--------------|---------|------------|
| R1 | Commit accidental de artefactos temporales | Media | Medio | `.gitignore` + revisión de `git status` antes del commit |
| R2 | HTML con dato personal en historial remoto | Alta (ya aceptado) | Medio | Decisión humana explícita en ADR-001; no modificar el fichero |
| R3 | Quede algún texto heredado en plantillas | Media | Medio | `grep` de verificación en checklist |
| R4 | Agente ejecute `push` pese a la regla | Baja | Alto | Prohibición absoluta en `AGENTS.md` y checklist de verificación |
| R5 | `docs/wiki/` siga vacío en Git | Media | Bajo | Crear `docs/wiki/README.md` con contenido real |
| R6 | Estados de proceso actualizados antes de GATE 3 | Media | Bajo | Agrupar cambios de estado en el commit final tras aprobación |
