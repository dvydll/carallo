# AGENTS.md — Workflow y Coordinación de Agentes

Este documento define cómo los agentes de IA deben trabajar en `carallo`, un
repositorio personal concebido como **demo/regalo para Adrián**: flujo de
trabajo, habilidades disponibles, puntos de intervención humana y reglas de
operación.

En la actualidad el repositorio contiene documentación y la demo de `mock/`;
**todavía no hay stack de código definido**. Las reglas que mencionan
implementación se aplicarán cuando exista código real.

## Flujo de Trabajo Estándar

Todo cambio en el repositorio sigue este flujo secuencial:

```mermaid
flowchart TD
    I["1. ISSUE"]
    IN["2. INVESTIGACIÓN"]
    ADR{"3. ADR<br>necesario?"}
    A["Crear ADR"]
    P["4. PLAN"]
    BR{"¿Cambio en<br>código?"}
    B["5. CREAR RAMA<br>feature/bugfix/refactor"]
    IMP["6. IMPLEMENTACIÓN"]
    R["7. REVIEW"]
    C["8. COMMIT<br>(agente, tras GATE 3)"]

    G1{"⛔ GATE 1<br>Humano revisa"}
    G1b{"⛔ GATE 1b<br>Humano revisa ADR"}
    G2{"⛔ GATE 2<br>Humano revisa"}
    G3{"⛔ GATE 3<br>Humano revisa"}

    I --> IN
    IN --> G1
    G1 -->|Rechaza| IN
    G1 -->|Aprueba| ADR

    ADR -->|No| P
    ADR -->|Sí| A
    A --> G1b
    G1b -->|Rechaza| A
    G1b -->|Aprueba| P

    P --> G2
    G2 -->|Rechaza| P
    G2 -->|Aprueba| BR

    BR -->|Sí, código| B
    BR -->|No, docs/otros| IMP

    B --> IMP
    IMP --> R
    R --> G3
    G3 -->|Rechaza| IMP
    G3 -->|Aprueba| C

    style I fill:#e3f2fd,stroke:#1565c0,color:#000
    style IN fill:#fff3e0,stroke:#e65100,color:#000
    style A fill:#fff3e0,stroke:#e65100,color:#000
    style P fill:#fff3e0,stroke:#e65100,color:#000
    style B fill:#d1c4e9,stroke:#4527a0,color:#000
    style IMP fill:#e8f5e9,stroke:#2e7d32,color:#000
    style R fill:#fce4ec,stroke:#c62828,color:#000
    style C fill:#e8f5e9,stroke:#2e7d32,color:#000
    style ADR fill:#e3f2fd,stroke:#1565c0,color:#000
    style BR fill:#e3f2fd,stroke:#1565c0,color:#000

    style G1 fill:#ffcdd2,stroke:#b71c1c,color:#000
    style G1b fill:#ffcdd2,stroke:#b71c1c,color:#000
    style G2 fill:#ffcdd2,stroke:#b71c1c,color:#000
    style G3 fill:#ffcdd2,stroke:#b71c1c,color:#000
```

### Paso 1: Issue

- Se reporta un problema o se solicita una mejora.
- Se documenta en `docs/agents/issues/` siguiendo la plantilla `ISSUE-TEMPLATE.md`.
- El coordinador (`software-architect`) analiza y decide el siguiente paso.

### Paso 2: Investigación

- Se analiza la causa raíz y se exploran las partes implicadas.
- Se documenta en `docs/agents/research/`.
- **⛔ GATE 1: humano revisa** → si la investigación no es correcta o está
  incompleta, se itera antes de continuar.

### Paso 3: ADR (solo si procede)

- Si el cambio implica una decisión arquitectónica relevante (modelo de ramas,
  cambio de tecnología, modificación estructural, nueva dependencia).
- Se documenta en `docs/agents/adr/` siguiendo la plantilla `ADR-TEMPLATE.md`.
- **⛔ GATE 1b: humano revisa** → el ADR debe aprobarse antes de crear el plan.

### Paso 4: Plan

- Se crea un plan detallado de implementación con tareas concretas.
- Se documenta en `docs/agents/plans/` siguiendo la plantilla `PLAN-TEMPLATE.md`,
  con el nombre `PLAN-NNN-descripcion-corta.md`.
- **⛔ GATE 2: humano revisa** → el plan debe aprobarse antes de implementar.

### Paso 5: Crear Rama (si aplica)

- Si el plan implica cambios en **código fuente**, se crea una rama desde
  `develop` siguiendo la convención GitFlow:
  - `feature/<nombre-descriptivo>` para nuevas funcionalidades.
  - `bugfix/<nombre-descriptivo>` para correcciones.
  - `refactor/<nombre-descriptivo>` para refactorizaciones.
- Si el plan solo implica **documentación, issues u otros cambios menores**, se
  trabaja directamente sobre `develop`.

### Paso 6: Implementación

- Los agentes especializados ejecutan las tareas del plan.
- Cada agente se selecciona según el tipo de trabajo (ver tabla de agentes).
- `software-architect` coordina y supervisa; cualquier imprevisto se reporta al
  humano antes de continuar.

### Paso 7: Review (humano)

- **⛔ GATE 3: humano revisa la implementación**.
- Se revisa `git diff`, se verifica que no hay secretos, que los tests pasan
  (si existen) y que los cambios siguen las convenciones del proyecto.
- **Solo tras la aprobación humana** se pasa al paso 8. No se commitea nada antes
  de esta aprobación.

### Paso 8: Commit (agente, tras GATE 3)

- El agente ejecuta `git commit` con un mensaje **conventional commit**.
- El mensaje sigue el formato `tipo(ámbito): descripción`, por ejemplo
  `docs(workflow): adaptar estructura inicial a carallo`.
- Si se trabajó en una rama GitFlow, se fusiona a `develop` tras el commit.
- `main` queda reservada para releases: solo el humano fusiona `develop` → `main`.
- **Nunca hacer push a remotos**. Solo el humano ejecuta `git push`.

## Agentes Disponibles

| Agente | Capa | Responsabilidad | Cuándo triggerearlo |
|--------|------|-----------------|---------------------|
| `software-architect` | planners | Coordinar el workflow, descomponer el trabajo y supervisar los gates | Coordinador por defecto en cualquier cambio; ante ambigüedad, consulta al humano |
| `task-decomposer` | planners | Descomponer tareas complejas en subtareas manejables | Cuando un plan es demasiado vago o una tarea necesita dividirse |
| `repo-researcher` | planners | Explorar el repositorio, entender estructuras y dependencias | Antes de investigar un problema o al llegar a una parte desconocida |
| `backend-engineer` | engineering | Implementar lógica de backend, APIs y persistencia | Cuando exista código de backend y el plan lo requiera |
| `frontend-engineer` | engineering | Implementar la interfaz de usuario | Cuando exista interfaz web y el plan lo requiera |
| `refactor-engineer` | engineering | Reorganizar código existente sin cambiar comportamiento | Cuando se necesite refactorizar |
| `code-reviewer` | quality | Validar calidad del código, arquitectura y buenas prácticas | Después de una implementación, antes del GATE 3 |
| `debugger` | quality | Investigar errores runtime, excepciones y fallos | Cuando haya bugs concretos con logs o trazas conocidas |
| `test-engineer` | quality | Crear y mantener tests automatizados | Cuando el plan incluya testing unitario, integración o funcional |
| `performance-optimizer` | specialists | Optimizar rendimiento (CPU, memoria, E/S) | Cuando haya cuellos de botella identificados |
| `security-auditor` | specialists | Analizar seguridad del código y dependencias | En cambios que afecten autenticación, datos sensibles o exposición de red |
| `docs-writer` | specialists | Redactar y mantener documentación técnica | Cuando se creen o actualicen documentos, wiki o especificaciones |

## Skills Disponibles

Las skills son instrucciones especializadas que los agentes pueden cargar para
realizar tareas específicas con mayor precisión.

| Skill | Descripción | Cuándo triggerearla |
|-------|-------------|---------------------|
| **bash-defensive-patterns** | Técnicas defensivas de Bash para scripts de producción, CI/CD y utilidades del sistema | Al escribir scripts shell, pipelines CI/CD o utilidades que requieran tolerancia a fallos |
| **bitacora** | Gestión de bitácoras de trabajo con frontmatter estandarizado | Al completar un bloque de trabajo que se quiera documentar, o al consultar la bitácora existente |
| **conventional-commit** | Generación de mensajes de commit convencionales | Preparar mensajes de commit estandarizados (**uso exclusivo bajo petición de commit del humano**) |
| **find-skills** | Descubrimiento e instalación de nuevas skills | Cuando se busque una funcionalidad que podría existir como skill instalable |
| **jira** | Gestión de issues en Jira: buscar, crear, actualizar, transicionar, comentar, registrar tiempo, subtareas y sprints | Cuando se mencione una tarea, ticket o issue de Jira, o se pida cualquier operación sobre ellos |
| **mermaid-diagrams** | Creación de diagramas software con sintaxis Mermaid | Al modelar arquitectura, flujos, diagramas de clases, secuencia, ERD, C4 o cualquier visualización técnica |

## Puntos de Intervención Humana (Human-in-the-Loop)

Estos son los puntos obligatorios donde un humano debe revisar y aprobar antes
de continuar:

### ⛔ GATE 1: Investigación → ADR / Plan

- **Cuándo**: después de completar `docs/agents/research/`.
- **Quién revisa**: humano.
- **Qué revisa**:
  - ¿El análisis de causa raíz es correcto?
  - ¿Se exploraron todas las alternativas relevantes?
  - ¿La investigación está completa y documentada?

**Si hay ADR**: el ADR también se revisa aquí (GATE 1b).

### ⛔ GATE 1b: ADR → Plan

- **Cuándo**: después de crear el ADR en `docs/agents/adr/`.
- **Quién revisa**: humano.
- **Qué revisa**: decisión, alternativas, justificación y consecuencias. Solo
  tras la aprobación se crea el plan.

### ⛔ GATE 2: Plan → Implementación

- **Cuándo**: después de crear `docs/agents/plans/`.
- **Quién revisa**: humano.
- **Qué revisa**:
  - ¿Las tareas están bien desglosadas?
  - ¿El enfoque técnico es correcto?
  - ¿Se consideraron casos límite y riesgos?
  - ¿La estimación es realista?

### ⛔ GATE 3: Implementación → Commit

- **Cuándo**: después de que los agentes implementen los cambios.
- **Quién revisa**: humano (revisa); agente (commitea tras la aprobación).
- **Qué revisa el humano**:
  - `git diff` para verificar los cambios exactos.
  - ¿Los cambios siguen las convenciones del proyecto?
  - ¿No hay secretos, credenciales o datos sensibles?
  - ¿Los tests pasan, si existen?
  - ¿Los estados de los issues, research, ADR y plan reflejan el cierre del proceso?

**Qué hace el agente tras la aprobación**:

- Ejecuta `git add` solo de los archivos verificados.
- Ejecuta `git commit` con mensaje conventional commit.
- **Nunca hace push**.

## Reglas de Operación

### Sobre Commits y Push

- ✅ Los agentes **sí** ejecutan `git commit`, **pero solo tras aprobación
  explícita del humano** (GATE 3).
- ✅ Los commits usan el formato **conventional commit** (skill
  `conventional-commit`).
- ❌ Los agentes **nunca** ejecutan `git push`, `git push --force` ni ninguna
  operación que envíe cambios a remotos.
- ✅ Solo el humano ejecuta `git push`, incluidos los merges hacia `main`.

### Sobre Gestión de Ramas (GitFlow)

- La rama base de desarrollo y documentación es `develop`.
- `main` es la rama de releases: se mantiene intacta hasta que el humano decida
  fusionar `develop` → `main`.
- **Nunca** se trabaja directamente en `develop` para cambios de código fuente.
- Las excepciones permitidas directamente en `develop` son:
  - Creación o modificación de issues en `docs/agents/issues/`.
  - Modificaciones de documentación (`README.md`, wiki, etc.).
  - Otros cambios menores que no afecten a código fuente.
- Para cualquier cambio en **código fuente**, se crea una rama desde `develop`:
  - `feature/<descripcion>` — nuevas funcionalidades.
  - `bugfix/<descripcion>` — corrección de errores.
  - `refactor/<descripcion>` — refactorizaciones.
- Tras la aprobación humana (GATE 3), el agente commitea y fusiona a `develop`.
- El merge a `develop` se hace localmente; el humano ejecuta el push y decide
  cuándo promocionar a `main`.

### Sobre Gestión de Dependencias

- No hay stack de código ni gestor de dependencias definido todavía: no existe
  `package.json` ni fichero de bloqueo de dependencias en el repositorio.
- Cuando se introduzca un gestor de dependencias, se documentará aquí la CLI
  oficial y se prohibirá editar manualmente manifiestos o ficheros de bloqueo;
  las versiones y los hashes se resolverán siempre con esa CLI.

### Sobre la Documentación

- Toda la documentación se escribe en **español (España)**. Conserva términos
  técnicos y rutas tal cual.
- Los issues, investigaciones, ADRs y planes se almacenan en `docs/`, con las
  convenciones `ISSUE-NNN-`, `RESEARCH-NNN-`, `ADR-NNN-` y
  `PLAN-NNN-descripcion-corta.md`.
- Las features se especifican en Gherkin (**español**, `# language: es`), si
  llegan a existir.
- La wiki usa archivos planos `.md` en `docs/wiki/`. La expresión «formato
  GitLab Wiki» describe únicamente ese estilo de archivos planos: **no implica
  dependencia de GitLab ni del proveedor remoto** (en este repo, GitHub).

### Sobre la Coordinación

- El agente `software-architect` es el coordinador por defecto.
- Los agentes especializados reportan al coordinador.
- Ante ambigüedad, el coordinador pregunta al humano antes de continuar.
- Si un agente encuentra un problema imprevisto, detiene la ejecución y reporta.

---

*Última actualización: 2026-12-01*
