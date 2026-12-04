# QA Control Center — Estabilización de cobertura

## What This Is

QA Control Center es un revisor automático de pull requests auto-hospedado: recibe PRs de GitHub vía webhook o polling, los encola en PostgreSQL y los revisa con el motor nativo `ocr`, publicando hallazgos, comentarios y un check run en GitHub. Una misma instancia gestiona repositorios de varias cuentas y organizaciones, con políticas de revisión por equipo y un panel Vue en vivo.

Este milestone no añade producto nuevo: estabiliza el sistema para que OCR revise de forma eficaz **todos** los PRs que se le asignan, a un volumen objetivo de más de 200 PRs/día.

## Core Value

Todo PR asignado termina en `succeeded` con cobertura completa de sus archivos revisables; ningún archivo requerido queda sin revisar por un fallo operativo del sistema.

## Requirements

### Validated

<!-- Capacidades ya presentes y en uso en el código. -->

- ✓ Revisor automático de PRs con GitHub App propia, webhooks y reconciliación por polling — existente
- ✓ Cola persistente en PostgreSQL (River) con unicidad, reintentos y reconciliación — existente
- ✓ Motor OCR nativo con cobertura por archivo, estados `excluded`/`deleted`/`binary`/`submodule` y revisión por partes de archivos `too_large` — existente
- ✓ Revisión incremental `base_sha..head`, deduplicación de hallazgos y publicación idempotente/comentarios por marcador — existente
- ✓ Políticas por equipo: esfuerzo, techo de contexto, presupuesto de tokens y perfiles LLM — existente
- ✓ Panel Vue en vivo con SSE, dashboard QA y `GET /api/qa/summary` para cobertura, tokens y caché — existente
- ✓ Worker aislado sin clave de la GitHub App, secretos cifrados y clon con token de solo lectura — existente
- ✓ Monitor externo opcional con alertas por log y webhook — existente

### Active

<!-- Hipótesis de este milestone: se validan al enviarse y observarse en producción. -->

- [ ] Todo PR asignado termina en `succeeded` y no en `inconclusive`/`coverage_incomplete` por causas operativas
- [ ] Todo archivo revisable del diff queda `completed` (o `reviewed_by_parts`), incluidos los que hoy se excluyen como `too_large`
- [ ] Un fallo de proveedor, timeout o `token_budget` nunca deja un archivo requerido sin revisar: el sistema reintenta o reparte el trabajo hasta cubrirlo
- [ ] Ningún PR asignado se queda fuera de la cola sin un motivo explícito y visible (draft, fork, equipo, política, perfil deshabilitado)
- [ ] La cola no acumula runs `pending`/stale: el worker se recupera y las leases se liberan
- [ ] El sistema sostiene el objetivo de > 200 PRs/día sin degradar la cobertura
- [ ] El dashboard QA sirve como señal operativa de que la cobertura completa se cumple

### Out of Scope

- Nuevas capacidades de revisión (nuevos lenguajes, nuevos tipos de análisis) — el milestone es estabilización, no producto nuevo
- Rediseño del panel o cambios incompatibles de la API — se mantiene el contrato actual
- Cambios incompatibles de esquema o pérdida de datos existentes — la migración debe ser compatible
- Sustituir PostgreSQL, River o el modelo de despliegue por contenedores — el deploy actual se respeta
- Auto-escalado horizontal como objetivo — el foco es fiabilidad de cobertura, no infraestructura nueva

## Context

- Repositorio brownfield con mapa en `.planning/codebase/` (STACK, ARCHITECTURE, CONCERNS, etc.).
- El motor de revisión es `@alibaba-group/open-code-review` (`ocr`) 1.14.1, binario Node invocado por el worker; se puede actualizar o parchear.
- El worker actual es un único proceso; el objetivo de > 200 PRs/día es futuro, no el volumen actual.
- `CONCERNS.md` ya documenta los caminos de fallo relevantes: cobertura incompleta, partición de `too_large`, timeouts/`llm_error`, runs stale, secretos heredados por procesos hijos y tokens de clonado en workspaces huérfanos.
- La verificación de la mejora se hará con el dashboard QA existente y `GET /api/qa/summary`, no con una herramienta nueva.

## Constraints

- **Compatibilidad de datos**: migraciones compatibles hacia atrás; no romper datos existentes.
- **Deploy**: respetar el despliegue actual en contenedores (`app`, `worker`, `monitor`, `postgres`) y sus volúmenes.
- **API y panel**: el contrato actual no se rompe; cambios aditivos permitidos.
- **Motor OCR**: se permite actualizar o parchear `ocr` como parte del milestone.
- **Alcance de cobertura**: solo son aceptables huecos irrecuperables (binario, borrado, submódulo, sin soporte), nunca huecos por fallo del proveedor o del worker.
- **Observabilidad**: la señal de éxito es la existente (dashboard QA), sin depender de una plataforma nueva.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Priorizar estabilización sobre features nuevas | La deuda acumulada de fallos intermitentes erosiona la confianza en el revisor | — Pending |
| Cobertura como primera prioridad | Es la corrección del resultado: un review parcial no es un review | — Pending |
| Aceptar cambios en OCR (actualizar/parchear) | El cuello actual está en OCR y archivos grandes; tratarlo como caja negra no basta | — Pending |
| Solo huecos irrecuperables son aceptables | Un fallo de proveedor no puede convertirse en un archivo sin revisar | — Pending |
| Verificar con el dashboard QA existente | Ya expone cobertura y runs; evita construir observabilidad paralela | — Pending |
| Mantener contrato de API/panel y esquema | El milestone no debe romper a los usuarios actuales | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd:complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-03 after initialization*
