# Roadmap: QA Control Center — Estabilización de cobertura

## Overview

El milestone hace que la cobertura completa sea una propiedad durable y verificable del sistema, no una inferencia por intento. El orden es no negociable: primero se persiste qué unidades se esperaban revisar y se hace fail-closed el estado terminal; después se reparan solo los huecos (incluido `too_large`) bajo semánticas acotadas de reintento, timeout y presupuesto; luego se asegura la cola (leases, fencing, reconciliación, concurrencia y recuperación tras crash); a continuación se hace idempotente la publicación y se habilita el reencolado auditado; y al final se expone la cobertura en el dashboard QA existente y se prueba el invariante bajo fallos y a 200 PRs/día. El scheduling por defecto es un job `review_run` con ledger durable y job `review_repair`; la cola `review_unit` se define desde el inicio, pero solo promueve chunks `too_large` tras medir que dominan la p95.

## Phases

- [ ] **Phase 1: Verdad de cobertura** - Ledger durable por archivo/parte, invariante fail-closed y ledger de intake de PRs asignados.
- [ ] **Phase 2: Reparación dirigida y recuperación acotada** - Reparación solo de unidades faltantes, partición completa de `too_large`, clasificación y topes de reintento/timeout/presupuesto.
- [ ] **Phase 3: Cola, capacidad y recuperación** - Leases con fencing, reconciliación de PRs asignados, checkpoints crash-safe y concurrencia con backpressure.
- [ ] **Phase 4: Publicación idempotente y reencolado operativo** - Re-ejecuciones sin duplicar artefactos en GitHub y reencolado auditado sin tocar la base de datos.
- [ ] **Phase 5: Observabilidad y prueba de carga** - Cobertura visible en el dashboard QA existente e invariante probado bajo fallos y a 200 PRs/día.

## Phase Details

### Phase 1: Verdad de cobertura — Ledger durable e invariante fail-closed
**Goal**: Que cada run tenga un registro durable y explícito de qué archivos/partes se esperaban revisar y en qué estado terminal quedaron, y que `succeeded` sea imposible mientras exista un archivo requerido recuperable no terminal.
**Depends on**: Nothing (first phase)
**Requirements**: COV-01, COV-02, COV-04
**Success Criteria** (what must be TRUE):
  1. Tras cualquier run existe una fila de ledger por archivo/parte revisable con clasificación required/optional, estado terminal y reason code, consultable desde el store y los tests.
  2. Un run con un archivo requerido en estado recuperable no terminal nunca termina `succeeded`; el hueco queda visible en el ledger y en el resumen QA.
  3. Un archivo que hoy se excluye como `too_large` aparece como unidad requerida no terminal, nunca como éxito del run.
  4. Todo PR asignado/head SHA genera una fila de intake con un motivo estable cuando no se revisa (draft, fork, sin equipo, sin política, perfil deshabilitado, CI gate, cerrado, bot, sin archivos revisables).
  5. La proyección `review_runs.coverage` y `GET /api/qa/summary` siguen sirviendo el contrato actual, con cambios solo aditivos.
**Plans**: TBD

### Phase 2: Reparación dirigida y recuperación acotada
**Goal**: Cerrar cualquier hueco recuperable reparando únicamente las unidades faltantes, incluida la partición completa de archivos `too_large`, bajo una única autoridad de reintento con topes de intentos, deadline y presupuesto.
**Depends on**: Phase 1
**Requirements**: COV-03, REC-01, REC-02, REC-04
**Success Criteria** (what must be TRUE):
  1. Reparar un run con unidades faltantes re-ejecuta solo esas filas del ledger y no reinicia unidades ya terminales (evidencia en attempts/units).
  2. Todo archivo requerido `too_large` se parte en hunks completos; cada parte llega a estado terminal, los hallazgos se reúnen y deduplican, y el archivo queda `reviewed_by_parts` solo si todas sus partes son terminales.
  3. Cada fallo se clasifica como transiente, capacidad, presupuesto o permanente y se reintenta con backoff+jitter acotados; un fallo permanente no se reintenta.
  4. Cada llamada, archivo y run tiene deadline y cancelación propagada; un timeout se clasifica como transiente.
  5. Tras la reparación, un run sin unidades requeridas pendientes puede liquidar `succeeded`; con huecos irrecuperables liquida de forma veraz, nunca como éxito.
**Plans**: TBD

### Phase 3: Cola, capacidad y recuperación
**Goal**: Que la cola no descarte ni abandone trabajo: leases y fencing correctos, reconciliación de PRs asignados, progreso crash-safe y concurrencia acotada con trabajo diferido en vez de perdido.
**Depends on**: Phase 2
**Requirements**: QUE-01, QUE-02, QUE-04, REC-03
**Success Criteria** (what must be TRUE):
  1. Un lease expirado se reclama de forma determinista y un worker zombi no puede escribir el estado terminal (fencing), cubierto por test.
  2. Un barrido de reconciliación detecta un PR/head SHA asignado sin run completo o con run stale y lo reencola.
  3. El progreso por archivo/parte queda persistido; tras SIGKILL/OOM un reintento reanuda desde el último checkpoint sin repetir unidades completadas.
  4. La concurrencia está acotada por proveedor y repo; el exceso se difiere (nunca se descarta) y se respeta `Retry-After`.
  5. Bajo una simulación/soak al volumen objetivo, la cola no acumula runs `pending`/stale y los runs reclamados son visibles.
**Plans**: TBD

### Phase 4: Publicación idempotente y reencolado operativo
**Goal**: Que re-ejecutar o reparar una revisión nunca duplique artefactos en GitHub y que un operador pueda reencolar el mismo head de forma auditada sin cirugía de base de datos.
**Depends on**: Phase 2
**Requirements**: QUE-03, OPS-02
**Success Criteria** (what must be TRUE):
  1. Re-ejecutar o reparar el mismo run/head no duplica comentarios, reviews ni check runs (markers, `external_id` y HMAC).
  2. Una publicación interrumpida entre pasos reanuda sin recrear artefactos ya publicados.
  3. Tras un número acotado de ciclos, una publicación fallida termina en `publish_failed` terminal en lugar de reencolarse indefinidamente.
  4. Un operador puede reencolar el mismo head de forma auditada desde la API/panel existente, sin acceder a la base de datos, y la re-publicación es segura.
**Plans**: TBD

### Phase 5: Observabilidad y prueba de carga
**Goal**: Que el dashboard QA existente sea la señal operativa fiable de cobertura completa y que el invariante quede probado bajo fallos inyectados y a 200 PRs/día.
**Depends on**: Phase 3, Phase 4
**Requirements**: OPS-01
**Success Criteria** (what must be TRUE):
  1. El dashboard QA y `GET /api/qa/summary` muestran porcentaje de cobertura completa, incompletos por motivo, PR más antiguo sin revisar, edad de la cola, tasa de reintentos y runs reclamados.
  2. Cada run incompleto en el dashboard permite identificar los archivos/partes faltantes y su reason code desde el ledger, sin recomputar desde el motor.
  3. La matriz de inyección de fallos (proveedor 429/timeout antes y después de salida parcial, JSONL malformado, manifiesto/usage ausente, GitHub 403/429/422, crash entre pasos de publicación, webhook duplicado, kill mid-unit) no deja ningún archivo requerido sin revisar.
  4. Un soak de 200 PRs/día con PRs p95, reintentos, chunking y objeciones sostiene la cobertura completa, con el sizing de workers y pool registrado a partir de la medición.
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Verdad de cobertura | 0/TBD | Not started | - |
| 2. Reparación dirigida y recuperación acotada | 0/TBD | Not started | - |
| 3. Cola, capacidad y recuperación | 0/TBD | Not started | - |
| 4. Publicación idempotente y reencolado operativo | 0/TBD | Not started | - |
| 5. Observabilidad y prueba de carga | 0/TBD | Not started | - |
