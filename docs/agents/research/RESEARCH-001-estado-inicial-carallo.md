# RESEARCH-001 — Estado inicial y coherencia de la estructura de `carallo`

## Información General

| Campo | Valor |
|-------|-------|
| **ID** | `RESEARCH-001` |
| **Fecha** | 2026-12-01 |
| **Issue** | `ISSUE-001` |
| **Estado** | GATE 1 aprobado |
| **Alcance** | Estructura documental inicial, ramas y ficheros sin trackear |
| **Exploración** | `repo-researcher` (solo lectura) + verificación Git directa |

## Propósito

Determinar qué hay realmente en el repositorio tras añadir la estructura inicial reutilizada, identificar incoherencias con el workflow definido y proponer un punto de partida aplicable a `carallo` como demo/regalo para Adrián.

Este documento es la entrada del **GATE 1**: el humano debe validar la causa raíz, las alternativas y el alcance antes de pasar a un ADR o a un plan.

## Comandos y Evidencia

```bash
$ git status --short --branch
## main...origin/main
?? AGENTS.md
?? CHANGELOG.md
?? docs/
?? mock/

$ git branch -a -vv
* main                9e590e9 [origin/main] first commit
  remotes/origin/main 9e590e9 first commit

$ git remote -v
origin  git@github.com:dvydll/carallo.git (fetch)
origin  git@github.com:dvydll/carallo.git (push)

$ git rev-parse --show-object-format
sha256

$ git log --oneline --decorate -5
9e590e9 (HEAD -> main, origin/main) first commit

$ find . -path ./.git -prune -o -type f -print | sort
./AGENTS.md
./CHANGELOG.md
./README.md
./docs/agents/adr/ADR-TEMPLATE.md
./docs/agents/adr/README.md
./docs/agents/issues/ISSUE-TEMPLATE.md
./docs/agents/issues/README.md
./docs/agents/plans/PLAN-TEMPLATE.md
./docs/agents/plans/README.md
./docs/agents/prompts/commit.prompt.md
./docs/agents/research/README.md
./mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html
```

Durante la investigación se creó la rama `develop` desde `main` (decisión del GATE 0), por lo que el estado actual de ramas es:

```text
develop  (sin commits propios todavía; documentación de ISSUE-001 / RESEARCH-001 en el árbol de trabajo)
main     9e590e9
```

## Hallazgos

### 1. Estado Git

- Único commit: `9e590e9 first commit`, con solo `README.md`.
- Repositorio en **SHA-256**, coherente con el remoto de GitHub.
- Antes del GATE 0 solo existía `main`; se ha creado `develop` desde ella.
- `AGENTS.md`, `CHANGELOG.md`, `docs/` y `mock/` están sin trackear.
- No hay `.gitignore`.

### 2. Estructura documental presente

| Ruta | Estado | Observación |
|------|--------|-------------|
| `AGENTS.md` | Sin trackear | 242 líneas. Define flujo de 8 pasos, 4 gates, 11 agentes y 6 skills. |
| `CHANGELOG.md` | Sin trackear | Keep a Changelog + SemVer, con títulos en inglés. |
| `docs/agents/issues/ISSUE-TEMPLATE.md` | Sin trackear | Plantilla con componentes y versión heredados de otro proyecto. |
| `docs/agents/issues/README.md` | Sin trackear | Introducción referida a otro proyecto. |
| `docs/agents/research/README.md` | Sin trackear | Introducción referida a “plataforma de reservas”. |
| `docs/agents/adr/ADR-TEMPLATE.md` | Sin trackear | Estructura válida; sin contenido heredado relevante. |
| `docs/agents/plans/PLAN-TEMPLATE.md` | Sin trackear | Frontmatter `issueRef`, `rootCause`, `filesToModify`. |
| `docs/agents/prompts/commit.prompt.md` | Sin trackear | Conventional Commits; pide árbol completamente limpio. |
| `docs/wiki/` | No existe como contenido | Se menciona en `AGENTS.md`, pero está vacío. |
| `mock/*.html` | Sin trackear | ~1,45 MB, contenido nominativo, sin referencia documental. |

### 3. Inconsistencias detectadas

| # | Inconsistencia | Impacto |
|---|----------------|---------|
| I1 | `AGENTS.md` define GitFlow desde `develop`, pero solo existía `main`. | Alto: bloqueaba el flujo. Mitigado creando `develop`. |
| I2 | Plantillas con nombres de otros proyectos y componentes ajenos. | Alto: induce a crear issues/ADRs/planes incorrectos. |
| I3 | Remoto GitHub vs. regla “formato GitLab Wiki” en `docs/wiki/`. | Medio: confusión de formato, no bloqueante si se interpreta como estilo de archivos planos. |
| I4 | Stack mezclado: tecnologías de backend/frontend y gestor de dependencias sin equivalente en el repositorio. | Medio: reglas no aplicables sin proyecto. |
| I5 | `commit.prompt.md` pide árbol limpio; los gates exigen aprobación por fase. | Medio: tensión entre “commitear todo” y “solo archivos verificados”. |
| I6 | `software-architect` se nombra coordinador, pero no está en la tabla de agentes. | Bajo: ambigüedad de responsabilidad. |
| I7 | Convenciones de nombres dispares (`ISSUE-NNN`, `RESEARCH-NNN`, `ADR-NNN`, `plan-NNN`). | Bajo: fricción al crear documentos. |
| I8 | `CHANGELOG.md` en inglés frente a regla de documentación en español. | Bajo: incoherencia de idioma. |
| I9 | Sin `.gitignore`; el HTML de 1,45 MB entraría en un `git add -A`. | Medio: ruido y fichero personal sin decisión. |

### 4. Alternativas consideradas

**Estructura heredada**

- **A. Adaptarla a `carallo`** — elegida. Conserva el workflow y las plantillas, pero reescribe ejemplos, stack, ramas y propósito.
- B. Conservarla tal cual — rechazada: deja referencias engañosas.
- C. Empezar mínimo — rechazada: se pierde el sistema de gates que el usuario quiere reutilizar.

**Fichero `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html`**

- **A. Versionarlo en el repo** — elegida por el humano.
- B. Ignorarlo vía `.gitignore` — rechazada.
- C. Moverlo fuera del repo — rechazada.

**Modelo de ramas**

- **A. Crear `develop` desde `main`** — elegida. Hace aplicable el flujo GitFlow documentado.
- B. Trabajar solo en `main` — rechazada; obligaría a reescribir `AGENTS.md` más profundamente.

## Causa Raíz

La estructura se importó de otros proyectos sin una fase de contextualización. `carallo` partía de un commit raíz mínimo, así que no había código, stack, ramas ni convenciones que sustentaran los ejemplos copiados. El workflow en sí es válido y se conserva; lo que falta es adaptar su contenido y crear la rama de desarrollo que él mismo exige.

## Decisiones del GATE 0 (humanas)

| Decisión | Valor |
|----------|-------|
| Estructura heredada | Adaptarla a `carallo` |
| Fichero `mock/` | Versionarlo en el repo |
| Rama `develop` | Crearla desde `main` |
| Propósito del repo | Demo/regalo para Adrián |

## Riesgos Abiertos

- El HTML contiene nombre y una marca temporal (“03:06 — 03:12”); al versionarlo pasa al historial de GitHub. El humano ya lo aceptó.
- El HTML depende de Google Fonts: la demo necesitará red para verse igual.
- Adaptar `AGENTS.md` y las plantillas es un cambio estructural; requiere ADR antes del plan.
- El contenido de `docs/wiki/` sigue sin definirse; conviene decidir si se mantiene como directorio con un `README.md` o se elimina la referencia.

## Conclusión y Siguiente Paso

La investigación es coherente con lo observado y las decisiones del GATE 0 están tomadas. El siguiente paso, **tras aprobación en GATE 1**, es:

1. Crear `ADR-001` para formalizar el modelo de ramas (`develop` como base documental, `main` para releases) y el alcance de la adaptación.
2. Pasar por **GATE 1b**.
3. Crear `PLAN-001` con las tareas concretas de limpieza de documentación, `.gitignore`, versionado de `mock/` y verificación.
4. Pasar por **GATE 2** antes de implementar.

No se ha ejecutado ningún `push` durante la investigación.
