# Registro de Issues

Este directorio contiene el registro de problemas y mejoras de `carallo`, la
demo/regalo para Adrián. El workflow completo está descrito en `AGENTS.md`.

## Cómo Reportar un Issue

1. Copiar `ISSUE-TEMPLATE.md` a un nuevo archivo: `ISSUE-<numero>-<descripcion-corta>.md`.
2. Rellenar la sección **Información General** y **Descripción**.
3. Incluir **pasos para reproducir** y **evidencia** cuando aplique.
4. El coordinador (`software-architect`) investiga y completa análisis y
   resolución; el humano revisa en **GATE 1** antes de pasar a un ADR o plan.

## Convención de Nombres

```
ISSUE-001-adaptar-estructura-inicial.md
ISSUE-002-demo-fuentes.md
```

## Estados

| Estado | Descripción |
|--------|-------------|
| **Nuevo** | Issue reportado, pendiente de triage |
| **En investigación** | Analizando causa raíz (entrada al GATE 1) |
| **En progreso** | Solución en implementación (plan aprobado en GATE 2) |
| **Resuelto** | Solución aplicada; el commit se registra tras el GATE 3 |
| **Cerrado** | Verificado y commiteado; el humano ha decidido el cierre |

## Prioridades

| Prioridad | Criterio |
|-----------|----------|
| **Alta** | Bloquea la documentación, el workflow o la demo |
| **Media** | Afecta a una parte concreta, con alternativa temporal |
| **Baja** | Cosmético o mejora menor |

## Issues Registrados

| ID | Descripción | Estado | Fecha |
|----|-------------|--------|-------|
| `ISSUE-001` | Adaptar la estructura inicial a `carallo` | Resuelto — commit de cierre creado tras GATE 3 | 2026-12-01 |
| `ISSUE-002` | Despliegue estático de la demo en Cloudflare Pages | Resuelto en local; publicación pendiente | 2026-12-01 |
| `ISSUE-003` | La demo arranca en la sección 6 y la numeración no coincide con la navegación | Resuelto — commit de cierre tras GATE 3 | 2026-12-02 |
