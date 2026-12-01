# ISSUE-001 — Adaptar la estructura inicial a `carallo`

## Información General

| Campo | Valor |
|-------|-------|
| **ID** | `ISSUE-001` |
| **Fecha** | 2026-12-01 |
| **Reportado por** | dvyd (humano) |
| **Prioridad** | Media |
| **Estado** | Resuelto — commit de cierre creado tras GATE 3 |
| **Entorno** | Desarrollo |

## Descripción

El repositorio `carallo` se reinicializó en SHA-256 y se subió el commit raíz `9e590e9` con solo `README.md`. A continuación se añadió una estructura inicial reutilizada de otros proyectos (`AGENTS.md`, `CHANGELOG.md`, `docs/` y `mock/`), que actualmente está sin trackear.

Esa estructura no describe este repositorio: las plantillas contenían referencias a proyectos ajenos y a un stack sin equivalente aquí (el detalle diagnóstico está en `RESEARCH-001`); `AGENTS.md` definía un flujo GitFlow basado en `develop` cuando solo existía `main`; y el fichero `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` no estaba documentado ni tenía una decisión explícita de tratamiento.

El objetivo es dejar una base documental coherente, mínima y aplicable a `carallo`, entendido como una **demo/regalo para Adrián**, antes de empezar cualquier cambio de código.

## Pasos para Reproducir

1. Ejecutar `git status --short --branch`.
2. Observar que `AGENTS.md`, `CHANGELOG.md`, `docs/` y `mock/` aparecen como `??`.
3. Ejecutar `git branch -a -vv`.
4. Observar que solo existen `main` y `remotes/origin/main`; no hay `develop`.
5. Buscar términos heredados en `AGENTS.md` y `docs/`.
6. Observar referencias a proyectos ajenos a `carallo`.

## Comportamiento Esperado

- `AGENTS.md` y las plantillas describen `carallo` y su propósito real.
- Existe la rama `develop` como base de desarrollo documental.
- La documentación de issues, investigación, ADRs y planes está trackeada y usa convenciones propias.
- El fichero `mock/` tiene una decisión explícita: se versiona.
- No existen reglas inaplicables (stack inexistente, comandos de un gestor de
  dependencias ausente, formato de wiki interpretado como dependencia de
  plataforma) sin adaptar.
- Los agentes no ejecutan `push`; el humano lo hace.

## Comportamiento Actual

- Un único commit trackeado: `README.md`.
- Toda la estructura nueva está sin trackear.
- No hay `.gitignore`.
- `docs/wiki/` está vacío y Git no lo versionará.
- No hay manifiesto ni fichero de bloqueo de dependencias, ni código en `apps/`.
- El flujo definido en `AGENTS.md` no era ejecutable tal cual porque faltaba `develop`.

## Evidencia

### Logs relevantes

```text
$ git status --short --branch
## main...origin/main
?? AGENTS.md
?? CHANGELOG.md
?? docs/
?? mock/

$ git branch -a -vv
* main                9e590e9 [origin/main] first commit
  remotes/origin/main 9e590e9 first commit

$ git rev-parse --show-object-format
sha256
```

Hallazgos adicionales del sondeo (`repo-researcher`):

- `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html`: ~1,45 MB, 1077 líneas, título “For Adrián · 03:06 — 03:12”, dependencia de Google Fonts.
- `AGENTS.md` nombra a `software-architect` como coordinador, pero no lo incluye en la tabla de agentes.
- `commit.prompt.md` exige dejar el árbol “completamente limpio”, mientras `AGENTS.md` exige aprobación humana por fase.
- `CHANGELOG.md` usa encabezados en inglés (`Added`, `Changed`, …) frente a la regla de documentación en español.

### Capturas de pantalla

No aplica.

## Contexto Técnico

| Campo | Valor |
|-------|-------|
| **Componente** | `carallo` (repo personal — demo/regalo para Adrián) |
| **URL afectada** | `git@github.com:dvydll/carallo.git` |
| **Navegador** | No aplica |
| **Versión** | Commit `9e590e9`, repositorio SHA-256 |

## Análisis de Causa Raíz

La estructura se copió de otros proyectos sin un paso de adaptación al contexto de `carallo`. Como el repositorio se creó desde cero y solo contiene `README.md`, las referencias a componentes, stacks, versiones y ramas heredadas no tienen equivalente real aquí. El detalle completo está en `RESEARCH-001-estado-inicial-carallo.md`.

## Solución Propuesta

1. Registrar este issue y su investigación → **GATE 1**.
2. Definir mediante ADR el modelo de ramas y el alcance documental → **GATE 1b**.
3. Crear el plan de adaptación → **GATE 2**.
4. Adaptar `AGENTS.md`, plantillas, índices y `.gitignore`; crear `develop`; versionar `mock/` → revisión → **GATE 3**.
5. Commitear localmente con conventional commit. **Sin push** (lo ejecuta el humano).

## Resolución

| Campo | Valor |
|-------|-------|
| **Resuelto por** | Subagente de documentación, bajo coordinación de `software-architect` |
| **Fecha de resolución** | 2026-12-01 |
| **Commit** | Commit de cierre documental (GATE 3); hash no registrado para evitar autorreferencia |
| **Notas** | Cambios preparados en `develop` sin commit ni push. `mock/` queda sin ignorar y listo para incluirse en el commit final. |
