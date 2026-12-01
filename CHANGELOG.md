# Registro de cambios

Todos los cambios notables de este proyecto se documentan en este fichero.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es/1.0.0/) con
los encabezados en español. Todavía no hay versiones publicadas: cuando se
haga el primer release se aplicará [Semantic Versioning](https://semver.org/lang/es/).

## [Sin publicar]

### Añadido

- Estructura documental propia de `carallo` (issues, investigaciones, ADRs,
  planes y prompt de commit) adaptada a la demo/regalo para Adrián.
- `.gitignore` para artefactos del sistema operativo, editores y temporales;
  `mock/` no se ignora porque el HTML de la demo se versiona.
- `docs/wiki/README.md`: aclara que «formato GitLab Wiki» significa archivos
  planos `.md`, independientes del proveedor remoto.
- `mock/sorpresa_seis_meses_adrian_rojo_azul_dorado.html` como parte de la demo
  (contenido sin modificar; requiere Google Fonts para verse igual).

### Cambiado

- `AGENTS.md`: propósito real del repositorio, `develop` como rama base,
  `main` reservada a releases, `software-architect` como coordinador, sin stack
  definido todavía y regla absoluta de que los agentes no hacen `push`.
- Plantillas e índices: convención `PLAN-NNN-descripcion-corta.md` unificada y
  registro de `ISSUE-001`, `RESEARCH-001`, `ADR-001` y `PLAN-001`.
- `commit.prompt.md`: commitear solo archivos verificados tras GATE 3, sin
  exigir un árbol limpio prematuramente.

### Obsoleto

- Sin elementos obsoletos.

### Eliminado

- Reglas y ejemplos heredados de otros proyectos (componentes, stack y fases
  de MVP ajenas a `carallo`) que no eran aplicables en este repositorio.

### Corregido

- Incoherencia entre el workflow documentado y las ramas existentes: `develop`
  ya está creada desde `main`.
- Encabezados del registro de cambios y textos de documentación en inglés.

### Seguridad

- Sin cambios de seguridad. El HTML de `mock/` contiene datos personales; su
  versionado fue decidido explícitamente por el humano en `ADR-001`.

---

<!--
INSTRUCCIONES DE USO:
- Tipos de cambio:
    Añadido    → nueva funcionalidad o contenido
    Cambiado   → cambio en algo existente
    Obsoleto   → funcionalidad que se eliminará en el futuro
    Eliminado  → funcionalidad eliminada
    Corregido  → corrección de un error
    Seguridad  → parche de seguridad o vulnerabilidad corregida
- Reglas del repositorio:
    - Documentación en español (España); conserva términos técnicos y rutas.
    - No inventes versiones: crea una sección versionada solo en el release,
      y solo por decisión humana (develop → main).
-->
