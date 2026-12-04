# Requirements: QA Control Center — Estabilización de cobertura

**Defined:** 2026-12-03
**Core Value:** Todo PR asignado termina en `succeeded` con cobertura completa de sus archivos revisables; ningún archivo requerido queda sin revisar por un fallo operativo del sistema.

## v1 Requirements

Requisitos del milestone. Cada uno mapea a una fase del roadmap.

### Cobertura (COV)

- [ ] **COV-01**: El sistema registra un ledger durable por run con una fila por archivo/parte, estado terminal y reason code, clasificando cada archivo como requerido u opcional.
- [ ] **COV-02**: Ningún run se marca `succeeded` si el ledger tiene un archivo requerido en estado recuperable no terminal; solo se permite cuando todo archivo requerido está `reviewed` o `reviewed_by_parts`.
- [ ] **COV-03**: Todo archivo `too_large` se parte en hunks completos, cada parte se revisa y los hallazgos se reúnen y deduplican; el archivo queda `reviewed_by_parts` solo si todas sus partes son terminales.
- [ ] **COV-04**: Todo PR asignado tiene una fila de intake por (PR, head SHA) con un motivo estable cuando no se revisa (draft, fork, sin equipo, sin política, perfil deshabilitado, CI gate, cerrado, bot, sin archivos revisables).

### Recuperación (REC)

- [ ] **REC-01**: Cada fallo se clasifica como transiente (429/5xx/red/timeout), capacidad, presupuesto o permanente, y se reintenta con backoff y jitter acotados; un fallo permanente no se reintenta.
- [ ] **REC-02**: La selección de ruta (nativa, chunked, texto, perfil alternativo) consume los archivos faltantes del ledger y no reinicia el run completo.
- [ ] **REC-03**: El progreso por archivo/parte se persiste; tras SIGKILL/OOM o pérdida del worker, un reintento reanuda desde el último checkpoint sin repetir unidades completadas.
- [ ] **REC-04**: Cada llamada, archivo y run tiene deadline y cancelación propagada; un timeout se clasifica como transiente.

### Cola y publicación (QUE)

- [ ] **QUE-01**: Los leases tienen heartbeat y expiración; un run stale se reclama de forma determinista y un worker zombi no puede escribir el estado terminal (fencing).
- [ ] **QUE-02**: Un barrido de reconciliación compara cada PR/SHA asignado contra el último run completo y reencola lo que falta o está stale.
- [ ] **QUE-03**: Re-ejecutar o reparar un run no duplica comentarios, reviews ni checks en GitHub.
- [ ] **QUE-04**: La concurrencia está acotada por proveedor y repo; el trabajo en exceso se difiere (nunca se descarta) y se respeta `Retry-After`.

### Operación (OPS)

- [ ] **OPS-01**: El dashboard QA existente muestra el porcentaje de cobertura completa, los incompletos por motivo, el PR más antiguo sin revisar, la edad de la cola, la tasa de reintentos y los runs reclamados.
- [ ] **OPS-02**: Un operador puede reencolar el mismo head de forma auditada sin tocar la base de datos.

## v2 Requirements

Diferidos. Se rastrean pero no entran en el roadmap actual.

### v1.x (tras validar el ledger)

- **DIF-01**: Retry por archivo/parte en vez de por run completo.
- **DIF-02**: Escalado por presupuesto (modelo más capaz → partición más fina → petición humana).
- **DIF-03**: SLO de cobertura con error budget y alertas multi-ventana.
- **DIF-04**: Provenance por archivo (ruta, perfil, modelo, intentos, tokens, duración).
- **DIF-05**: Fairness y prioridad por antigüedad entre repos.
- **DIF-06**: Check run con cobertura explícita (`42/42 archivos revisados`).

### v2+

- **DIF-07**: Agrupación de incidentes y vista de blast radius.
- **DIF-08**: Backfill de cobertura entre runs incrementales.
- **DIF-09**: Replay determinista con captura de artefactos.
- **DIF-10**: Dry-run de política y simulación de cobertura.

## Out of Scope

| Feature | Reason |
|---------|--------|
| Reintentos infinitos o sin cota | Amplifican caídas, agotan cuota y ocultan la causa real |
| Success optimista o cobertura parcial silenciosa | Un check verde que omitió archivos destruye la confianza |
| Reintentar el run completo por un solo archivo | Multiplica tokens/latencia y puede repetir en el archivo envenenado |
| Concurrencia sin límite o autoscaling como solución | Provoca tormentas de rate limit y no corrige la semántica de cobertura |
| Serialización global | Un PR grande bloquea a todos los demás |
| Escalar automáticamente todo hueco a revisión humana | Fatiga de notificaciones; los huecos reales se pierden |
| Skips o exclusiones silenciosas | La deuda de cobertura se vuelve invisible |
| Reportar solo un porcentaje agregado | Oculta qué archivos faltan y por qué |
| Dead-letter queue sin workflow de operador | Un DLQ que nadie mira es un cementerio silencioso |
| Convertir una caída del proveedor en un check rojo del PR | Castiga al autor por un fallo de infraestructura |
| Reintentar contenido permanente o no soportado | Quema presupuesto en contenido que nunca será analizable |
| Re-review completo en cada push por defecto | Explota coste y latencia; la revisión incremental es el diseño |
| Replatforming (Redis/Kafka/Temporal/LLM gateway/OTel completo) | Añade dominios de fallo que este volumen no justifica |
| Cambios incompatibles de API, panel o esquema | Rompe a los usuarios actuales; solo cambios aditivos |

## Traceability

Qué fase cubre cada requisito. Se actualiza durante la creación del roadmap.

| Requirement | Phase | Status |
|-------------|-------|--------|
| COV-01 | Phase 1 | Pending |
| COV-02 | Phase 1 | Pending |
| COV-03 | Phase 2 | Pending |
| COV-04 | Phase 1 | Pending |
| REC-01 | Phase 2 | Pending |
| REC-02 | Phase 2 | Pending |
| REC-03 | Phase 3 | Pending |
| REC-04 | Phase 2 | Pending |
| QUE-01 | Phase 3 | Pending |
| QUE-02 | Phase 3 | Pending |
| QUE-03 | Phase 4 | Pending |
| QUE-04 | Phase 3 | Pending |
| OPS-01 | Phase 5 | Pending |
| OPS-02 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 14 total
- Mapped to phases: 14
- Unmapped: 0 ✓

---
*Requirements defined: 2026-12-03*
*Last updated: 2026-12-03 after roadmap creation*
