# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-12-03)

**Core value:** Todo PR asignado termina en `succeeded` con cobertura completa de sus archivos revisables; ningún archivo requerido queda sin revisar por un fallo operativo del sistema.
**Current focus:** Phase 1 — Verdad de cobertura (ledger durable e invariante fail-closed)

## Current Position

Phase: 1 of 5 (Verdad de cobertura)
Plan: 0 of TBD in current phase
Status: Ready to plan
Last activity: 2026-12-03 — Roadmap created; 14/14 requisitos mapeados

Progress: [░░░░░░░░░░] 0%

## Performance Metrics

**Velocity:**
- Total plans completed: 0
- Average duration: -
- Total execution time: 0 min

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| - | - | - | - |

**Recent Trend:**
- Last 5 plans: -
- Trend: -

*Updated after each plan completion*

## Accumulated Context

### Decisions

- Roadmap: granularidad coarse, 5 fases; verdad de cobertura → reparación → cola/capacidad → publicación → observabilidad.
- Scheduling: job `review_run` por defecto con ledger durable, invariante fail-closed y job `review_repair`; `ReviewUnitArgs`/cola `review_unit` se definen desde el inicio pero solo promueven chunks `too_large` tras medir que dominan la p95.
- Compatibilidad: migraciones aditivas, contrato de API/panel intacto, `review_runs.coverage` pasa a ser proyección del ledger.
- Autoridad de reintento única por run; nada de reintentos infinitos ni reintento del run completo por un archivo.

### Pending Todos

None yet.

### Blockers/Concerns

- Capacidad no medida: p95 de run/unit y límites RPM/TPM del proveedor desconocidos; el sizing de workers se decide en Phase 3/5 con soak, no por constante.
- Si los chunks `too_large` justifican jobs `review_unit` es una pregunta abierta; se instrumenta en Phase 2/3 y se promueve solo si dominan la p95.
- OCR 1.14.8 no documenta del todo chunking y omisiones de manifiesto; validar con contract tests del binario real en la imagen del worker.
- Los DTO de `web/src/api.ts` son manuales; los campos aditivos pueden aparecer como `undefined` (Phase 5).

## Deferred Items

| Category | Item | Status | Deferred At |
|----------|------|--------|-------------|
| v2 | DIF-01..DIF-10 (retry por unidad, escalado por presupuesto, SLO, provenance, fairness, check con cobertura, etc.) | Deferred | 2026-12-03 |

## Session Continuity

Last session: 2026-12-03
Stopped at: Roadmap y STATE creados; requisitos trazados.
Resume file: None
