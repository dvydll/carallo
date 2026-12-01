# ADR-001: Modelo de ramas y alcance documental de `carallo`

- **Estado**: Aceptado (GATE 1b aprobado)
- **Fecha**: 2026-12-01
- **Autor**: dvyd (humano) / software-architect (agente coordinador)

## Contexto

`carallo` es un repositorio personal pensado como **demo/regalo para Adrián**. Se reinicializó en SHA-256 con un único commit (`9e590e9`, solo `README.md`) y a continuación se añadió una estructura documental reutilizada de otros proyectos (`AGENTS.md`, `CHANGELOG.md`, plantillas de issues/research/ADR/plans y un HTML de demo en `mock/`).

El workflow definido en `AGENTS.md` exige una rama `develop` como base de desarrollo, pero el repositorio solo tenía `main`. Además, la documentación heredada contiene referencias a otros proyectos, stacks y convenciones sin equivalente aquí (incluida la interpretación del “formato GitLab Wiki” como dependencia de plataforma), mientras el remoto real es GitHub y no existe aún código ni manifiesto de dependencias.

En el GATE 0 el humano decidió:

- adaptar la estructura a `carallo` en lugar de conservarla o reemplazarla por una mínima;
- **versionar** `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html`;
- **crear `develop`** desde `main`;
- mantener el propósito de demo/regalo para Adrián.

Esta decisión es arquitectónica porque fija el modelo de ramas, define qué contenido se considera parte del repositorio y determina cómo se interpretan las convenciones documentales heredadas. El análisis completo está en `ISSUE-001` y `RESEARCH-001`.

## Decisiones Consideradas

### Opción A: GitFlow documental con `develop` y alcance explícito

Mantener el workflow de `AGENTS.md`. `develop` será la rama de trabajo para documentación y cambios menores; `main` quedará reservada para releases y solo el humano la fusionará. Se versiona el HTML de `mock/` como parte de la demo y se conserva `docs/wiki/` con un `README.md` que aclara que el “formato GitLab Wiki” significa archivos planos `.md`, no una dependencia de plataforma (el remoto es GitHub).

#### Pros

- Hace ejecutable el flujo de 8 pasos y los 4 gates ya definidos.
- Respeta las decisiones explícitas del humano en el GATE 0.
- Conserva la inversión en plantillas y el sistema de trazabilidad issues → research → ADR → plan.
- Elimina la ambigüedad de `docs/wiki/` sin borrar la convención.
- Separa claramente “trabajo” (`develop`) de “release” (`main`).

#### Contras

- Añade una rama más en un repo que hoy solo tiene documentación.
- Requiere reescribir partes de `AGENTS.md`, `CHANGELOG.md` y las plantillas.
- Versiona un HTML de ~1,45 MB con contenido nominativo y dependencia de Google Fonts.

### Opción B: Rama única `main` y recorte de alcance

Trabajar directamente en `main`, no versionar el HTML de `mock/` (o moverlo fuera del repo) y eliminar la referencia a `docs/wiki/` por no ser aplicable.

#### Pros

- Modelo más simple para un repositorio pequeño.
- Evita incluir un fichero grande y personal en el historial de GitHub.
- Menos documentación que mantener.

#### Contras

- Contradice el workflow que el usuario quiere reutilizar.
- Obliga a reescribir `AGENTS.md` más profundamente.
- Descarta decisiones ya tomadas por el humano en el GATE 0.
- Pierde la convención de wiki en archivos planos aunque el formato en sí no hace daño.

## Decisión

**Opción elegida: Opción A — GitFlow documental con `develop` y alcance explícito.**

- `develop`: rama base para documentación, issues, research, ADRs y planes. Ya creada desde `main` durante el GATE 0.
- `main`: rama de release. Solo el humano fusiona `develop` → `main` y ejecuta `push`.
- `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html`: se versiona en el repositorio como parte de la demo.
- `docs/wiki/`: se mantiene con un `README.md` que documenta el formato de archivos planos y aclara que es independiente del proveedor remoto.

### Justificación

El usuario quiere reutilizar el sistema de trabajo, no empezar de cero. La estructura existente ya define gates, agentes y convenciones útiles; el problema no es el modelo sino el contenido heredado. Crear `develop` resuelve el bloqueo sin alterar `main`. Versionar el HTML fue una decisión humana explícita pese a su tamaño. Mantener `docs/wiki/` como directorio con `README.md` preserva la convención y elimina la confusión GitHub/GitLab con una aclaración mínima.

## Consecuencias

### Positivas

- El workflow de `AGENTS.md` pasa a ser ejecutable desde el primer cambio.
- Hay trazabilidad completa: `ISSUE-001` → `RESEARCH-001` → `ADR-001` → `PLAN-001`.
- La demo para Adrián queda guardada junto al código/documentación que la explica.
- Las reglas de push, commits y ramas quedan alineadas con la realidad del repo.

### Negativas

- El historial incluirá ~1,45 MB de HTML con datos personales y dependencia externa de fuentes.
- `develop` y `main` diverge temporalmente hasta el primer merge permitido.
- Hay que invertir un paso más en limpiar plantillas y textos heredados.

### Riesgos Mitigados

- **Rama inexistente**: mitigado creando `develop` desde `main`.
- **`git add -A` accidental**: se mitigará con un `.gitignore` explícito.
- **Documentación engañosa**: se mitigará adaptando `AGENTS.md`, `CHANGELOG.md` y las plantillas en el plan.
- **Confusión de plataforma**: se mitigará documentando que “GitLab Wiki” es solo el formato de archivos planos `.md`.
- **Push accidental de agentes**: mitigado por la regla absoluta de que solo el humano hace `push`.

## Implementación

1. Crear `develop` desde `main` — **ya ejecutado** en el GATE 0.
2. Adaptar `AGENTS.md`: roles, stack, ramas, regla de push y nota sobre el formato wiki.
3. Limpiar `CHANGELOG.md` (títulos en español) y las plantillas de issues, research, ADR y plans.
4. Añadir `.gitignore` para artefactos temporales.
5. Versionar `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` en el commit planificado.
6. Crear `docs/wiki/README.md` con la aclaración de formato.
7. Verificar `git diff`, hacer commit conventional local y **no hacer push**.

## Referencias

- `docs/agents/issues/ISSUE-001-adaptar-estructura-inicial.md`
- `docs/agents/research/RESEARCH-001-estado-inicial-carallo.md`
- `AGENTS.md`
- `RESEARCH-001` — GATE 0: decisiones del humano
