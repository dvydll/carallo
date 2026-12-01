# Planes de Implementación

Este directorio contiene los planes de implementación de `carallo`, la
demo/regalo para Adrián. Solo se crean tras un ADR aprobado (si procede) y se
ejecutan después de pasar **GATE 2**.

## Propósito

Cada plan describe de manera detallada:

- **Contexto**: problema o mejora a abordar.
- **Diagnóstico**: estado actual frente al estado deseado.
- **Solución propuesta**: archivos afectados y cambios concretos.
- **Checklist**: pasos granulares para implementar y verificar.
- **Tiempo estimado**: por tarea individual.
- **Riesgos**: identificados con sus mitigaciones.

La implementación se revisa en **GATE 3**; solo tras la aprobación humana se
commitean los archivos verificados.

## Convención de Nombres

```
PLAN-NNN-descripcion-corta.md
```

## Planes Registrados

| ID | Título | Fecha | Estado | Ref. Issue |
|----|--------|-------|--------|------------|
| `PLAN-001` | Adaptar la estructura inicial a `carallo` | 2026-12-01 | Aplicado — commit de cierre creado tras GATE 3 | `ISSUE-001` |
| `PLAN-002` | Desplegar la demo en Cloudflare Pages | 2026-12-01 | Aplicado en local (GATE 3 aprobado) | `ISSUE-002` |
| `PLAN-003` | Corregir el arranque y la numeración de la demo | 2026-12-02 | Aplicado — commit de cierre tras GATE 3 | `ISSUE-003` |
