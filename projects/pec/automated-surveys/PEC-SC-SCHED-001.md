# PEC-SC-SCHED-001 — Diseño de Scheduling y Ejecución

## Decisiones vigentes — 2026-12-21

**Estado DRAFT conservado.** El scheduler reutiliza READY sin exigir asOfDate reciente por fecha de ejecución; no encola recargas automáticas desde BigQuery. La deduplicación de compras invitadas se mantiene. Al finalizar, el worker elimina staging en su siguiente revisión sin la antigua retención de siete días, cuando no existen ejecuciones pendientes/en curso.

Fuente consolidada: [PEC-SC-BI-002](PEC-SC-BI-002.md). Esta actualización prevalece sobre las reglas históricas incompatibles de este documento; esas reglas quedan **SUPERSEDIDAS**. Las propuestas no implementadas y las verificaciones pendientes se identifican en el documento consolidado.


## Automated Survey Campaigns

| Campo | Valor |
|---|---|
| Documento | PEC-SC-SCHED-001 |
| Título | Diseño de Scheduling y Ejecución - Automated Survey Campaigns |
| Estado | DRAFT |
| Versión | 0.5 |
| Fecha | 2026-10-20 |
| Idioma | Español; nombres técnicos en inglés |

> Este documento define el diseño propuesto para planificar y ejecutar campañas. Los requisitos funcionales provienen de FOUND-001; las entidades y restricciones conceptuales, de DATA-001. Las decisiones aún no aprobadas se marcan como **OPEN**. El pseudocódigo y los diagramas son ilustrativos, no código productivo.

## 1. Objetivo y principios

Definir un `Central Scheduler` compatible con NestJS y PostgreSQL para detectar campañas vencidas, reclamar trabajo de manera segura entre instancias, procesar audiencias incrementales y registrar ejecuciones recuperables sin generar envíos repetidos.

Principios:

1. Existe un único tick global de scheduler compartido por todas las Campaigns; no se crea un cron por Campaign.
2. El cron de NestJS dispara el sondeo, pero no ofrece exclusión distribuida ni persistencia del trabajo por sí mismo.
3. La base de datos es la autoridad para reclamar una ejecución y para evitar duplicados entre réplicas.
4. Una ejecución congela el instante técnico `eligibilityCutoffAt` y la fecha de negocio `evaluationDate` usados al iniciar la resolución; no se usa el avance del calendario como prueba de que la audiencia fue procesada.
5. Solo se procesan compras que cumplen simultáneamente segmentación, offset y deduplicación.
6. Llamadas a CF/Analytics y Emblue ocurren fuera de la transacción breve de claim; el progreso y las referencias necesarias se persisten por lote/recipient.
7. Los estados finales de `CampaignExecution` son históricos; retries y recuperaciones no reescriben ejecuciones cerradas.
8. Un fallo total no marca compras pendientes como procesadas ni permite avanzar un cutoff exitoso. Un cutoff global exitoso de Campaign, si se adopta, es una propuesta OPEN y nunca sustituye la deduplicación por compra.

## 2. Fuentes y límites de certeza

### 2.3 Presentación en español

Los estados y modalidades conservan sus valores técnicos en inglés durante la ejecución. La interfaz Angular muestra sus equivalencias en español conforme al mapeo centralizado documentado en FOUND-001. `COMPLETED` se presenta como **Finalizada** para Campaign y Execution; `ONE_TIME`, como **Una sola vez**. Esta regla de presentación no habilita ni implementa el scheduler.

### 2.1 Verificado en código del checkout

- `@nestjs/schedule` está instalado; `ScheduleModule.forRoot()` se registra en `pec-api/src/app.module.ts`.
- `SchedulerService` tiene un cron global cada cinco minutos que calcula/actualiza campos de quejas en páginas de 200 y usa `$transaction` para grupos de updates.
- `CaseLocksScheduler` ejecuta limpieza cada minuto. `SyncService` registra sincronización diaria a las 08:00 mediante `@Cron`.
- El scheduler existente llama servicios Nest dentro del API. No se verificó una cola persistente de jobs ni un mecanismo compartido de claim específico para ejecuciones.
- Helm `pec-api/ci/helm/values.yaml` configura `replicaCount: 1` como default. El chart renderiza un Kubernetes `Deployment` y contiene plantilla de HPA con `minReplicas`/`maxReplicas` configurables cuando `autoscaling.enabled` está activo. Esto no demuestra la cantidad de pods desplegados en ningún ambiente.
- El esquema contiene `case_locks`, campos de vencimiento e índice único `(case_id, is_active)`. El servicio de locks administra edición de casos. No es un claim distribuido reutilizable comprobado para campañas ni se verificó una transacción atómica que cubra su flujo completo.
- Existen usos de Prisma `$transaction`; no se encontró en el código inspeccionado un patrón de `FOR UPDATE SKIP LOCKED`, advisory lock ni lease de ejecuciones de campañas.

### 2.2 Decisiones de baseline

- Scheduler centralizado; sin cron por Campaign.
- Tipos: `ONE_TIME` y `FREQUENCY`.
- Frecuencias: `DAILY`, `WEEKLY`, `BIWEEKLY`, `MONTHLY`, `QUARTERLY`, calculadas por calendario como +1 día, +7 días, +14 días, +1 mes calendario y +3 meses calendario.
- `FREQUENCY` requiere `Start Date`, `End Date`, `Send Time` y `Frequency`; `ONE_TIME` requiere `Send Date` y `Send Time`.
- Campaign queda `SCHEDULED` antes de su primera ejecución; pasa a `ACTIVE` después de ejecutar si todavía existen ocurrencias futuras. Cuando la siguiente ejecución supera `End Date`, la Campaign termina `COMPLETED`.
- Para Campaigns de Ecuador, la zona predeterminada aprobada es `America/Guayaquil`; cada Campaign debe persistir explícitamente `timeZone` antes de Schedule/Resume efectivos. No se infiere la zona del navegador.
- `EndDate` es inclusiva como fecha local de negocio: una ocurrencia exactamente en `EndDate` a `SendTime` es válida; no se generan ocurrencias con fecha local posterior.
- Execution: `PENDING → PROCESSING → COMPLETED | COMPLETED_WITH_ERRORS | FAILED`.
- Una Campaign recurrente obtiene audiencia incremental; no reenvía una compra ya procesada en esa Campaign.
- Compras elegibles por fecha cumplen `PurchaseDate + PostPurchaseOffset <= evaluationDate` (fecha de negocio; no el timestamp técnico de evaluación).
- Deduplicación: `campaignId + purchaseId/transactionId`.
- Historial final de Execution se conserva; no hay eliminación física de Campaign con historial.

### 2.3 Propuestas y OPENs

El claim transaccional/lease, la semántica ante caída a mitad de envío, el cálculo exacto de catch-up, timezone/DST, definición de éxito del cutoff, retry de destinatarios y límites de lotes requieren decisión técnica/operativa. La política de recurrencia al fin de mes está aprobada y se detalla en la sección 4.2. Este documento propone opciones seguras sin etiquetarlas como comportamiento implementado.

## 2.4 Estado de Sprint 2.5 y límites aprobados

Los estados y frecuencias permanecen en inglés dentro de datos, eventos y lógica de scheduling. Si se muestran en interfaz, se usan las etiquetas españolas centralizadas de FOUND-001. La localización no transforma el payload ni cambia fechas técnicas, calendario, enums o transiciones.

- **APPROVED:** Division, Department y Company son obligatorios para programar; filtros opcionales no bloquean DRAFT.
- **MOCK:** el proveedor temporal solo contiene catálogos sintéticos y relaciones de demostración. No representa compras, clientes ni contratos reales CF/Analytics.
- **DEFERRED:** no activar scheduler, resolver audiencia, crear recipients ni enviar correo cuando los catálogos MOCK sean el proveedor configurado. Este documento describe el diseño futuro y no autoriza su ejecución.
- **APPROVED para Campaign:** la Survey requiere status=1, isPublic=true y archived=false; la ventana inclusiva debe cubrir todo el calendario local. status=1 aislado no basta; los blockers restantes siguen impidiendo activacion.
- **OPEN:** la validación PostgreSQL del Sprint 2.4 sigue pendiente; ninguna sección de diseño constituye evidencia de migración/relaciones probadas en Neon.
- **DEFERRED/BLOCKED:** Schedule y Resume no se habilitan mientras falten el estado técnico de publicación, contratos de audiencia real y las demás precondiciones; el catálogo MOCK no puede autorizar audiencia ni ejecución.

## 3. Modelo temporal

### 3.1 Tres tiempos que no deben confundirse

| Concepto | Campo conceptual | Significado |
|---|---|---|
| Próxima ocurrencia de calendario | `Campaign.nextExecutionAt` | Instante planificado para el siguiente disparo. Se calcula desde la configuración de scheduling; no indica que se procesó toda compra elegible. |
| Última ejecución procesada | `Campaign.lastExecutionAt` | Instante operativo asociado a la última Execution concluida según semántica que apruebe producto. Su significado exacto está OPEN en DATA-001. |
| Instante técnico de evaluación | `CampaignExecution.eligibilityCutoffAt` (propuesto) | Timestamp técnico en que empieza la resolución de audiencia; se congela y conserva en snapshot. No es por sí mismo la fecha de negocio usada en la comparación. |
| Fecha de negocio de elegibilidad | `CampaignExecution.evaluationDate` (propuesto) | Fecha de negocio congelada que participa en `PurchaseDate + PostPurchaseOffset <= evaluationDate`. Zona, conversiones y regla exacta de fecha permanecen OPEN. |

`eligibilityCutoffAt` y `evaluationDate` se congelan juntos al inicio de la resolución y se conservan en el snapshot. Ninguno debe inferirse automáticamente de `nextExecutionAt` o `lastExecutionAt`; tampoco se recalculan entre páginas ni al reiniciar el worker. Persistir un cutoff exitoso global en Campaign sería una optimización propuesta y OPEN, no un watermark obligatorio ni sustituto del ledger `campaignId + purchaseId/transactionId`.

### 3.2 Instante de evaluación y zona horaria

Para una ejecución ordinaria, `eligibilityCutoffAt` es el instante técnico capturado al iniciar la resolución y `evaluationDate` es la fecha de negocio derivada/aprobada para aplicar la regla `PurchaseDate + PostPurchaseOffset <= evaluationDate`. Ambos valores efectivos se persisten antes de leer la primera página y se reutilizan tras reinicio. La programación usa el `timeZone` explícito y persistido de Campaign; para Ecuador, su default es `America/Guayaquil`. La conversión de cutoff/evaluationDate para elegibilidad de audiencia, otros mercados, DST y la regla exacta de corte permanecen **OPEN**.

En recuperación tras downtime, `scheduledAt` original y valores efectivos de evaluación pueden diferir. Se propone congelar el instante técnico y `evaluationDate` al iniciar la resolución de la recuperación, registrar el slot original y conservar ambos en el snapshot. Así se pueden considerar compras cuyo offset ya sea elegible en esa fecha de negocio consolidada. La conversión y semántica exactas deben confirmarse antes de implementación.

## 4. Cálculo de ocurrencias

### 4.1 `ONE_TIME`

1. `nextExecutionAt` corresponde a `SendDate + SendTime` interpretados en la zona horaria acordada.
2. Si `nextExecutionAt > now`, el tick no crea Execution.
3. Si está vencida y Campaign está `SCHEDULED` (o en estado elegible según transición aprobada), se genera una unidad de trabajo idempotente.
4. Tras resultado final, Campaign no vuelve a programarse; la siguiente ejecución es nula y la campaña pasa al estado final funcional aprobado. Baseline establece `COMPLETED` para el fin de una campaña, pero las reglas de estados para falla total/una vez requieren confirmar la transición.

Una Execution `FAILED` es terminal e inmutable y no cuenta como audiencia procesada exitosamente. Campaign no se cierra como `COMPLETED` mientras exista trabajo pendiente, en curso o recuperable. Retry crea una nueva Execution relacionada y no reabre la fallida.

### 4.2 `FREQUENCY`

La primera ocurrencia es `StartDate + SendTime`. Cada ocurrencia se calcula desde la fecha original `StartDate` y su índice de recurrencia, usando aritmética sobre fechas locales de calendario antes de convertirla a UTC:

| Frequency | Avance conceptual |
|---|---|
| `DAILY` | 1 día calendario |
| `WEEKLY` | 7 días calendario |
| `BIWEEKLY` | 14 días calendario |
| `MONTHLY` | 1 mes calendario |
| `QUARTERLY` | 3 meses calendario |

En `MONTHLY` y `QUARTERLY` se conserva el día de `StartDate` como ancla. Si el mes de destino no contiene ese día, la ocurrencia usa el último día disponible de ese mes; la normalización no reemplaza ni desplaza el ancla para ocurrencias posteriores. Aplica a años bisiestos. Ejemplo: `2026-01-31` mensual produce `2026-02-28`, `2026-03-31`, `2026-04-30`. No sustituir meses/trimestres por un número fijo de días.

La frecuencia permitida también valida la duración inclusiva entre Start y End conforme a FOUND-001: `durationDays = calendarDayDifference(endDate, startDate) + 1`. Ambas fechas cuentan como fechas de calendario, sin diferencias horarias, timestamps ni conversiones UTC. 1–6 días admite DAILY; 7–13 DAILY/WEEKLY; 14–29 DAILY/WEEKLY/BIWEEKLY; 30–89 añade MONTHLY; 90 o más admite todas, incluida QUARTERLY. La ocurrencia se interpreta con el `timeZone` persistido de Campaign.

### 4.3 `EndDate`

- `EndDate` limita ocurrencias de calendario y no filtra compras ni sus fechas.
- `EndDate` es una fecha local inclusiva de negocio evaluada en `Campaign.timeZone`.
- Una ocurrencia programada exactamente en `EndDate` a `SendTime` es válida.
- No se generan ocurrencias cuya fecha local sea posterior a `EndDate`.
- En operación ordinaria, la recurrencia termina cuando no existe una próxima ocurrencia dentro de la ventana; la transición a `COMPLETED` no debe ignorar trabajo de recuperación pendiente.
- **OPEN:** si una ejecución iniciada antes del límite termina después; qué hacer ante downtime o suspensión que atraviese EndDate; catch-up/reanudación tras expiración; conversión local a timestamp y DST. Estos OPENs no cambian la regla de no crear ocurrencias posteriores.

### 4.4 Avance seguro de `nextExecutionAt`

`nextExecutionAt` se calcula desde el slot programado, no desde la hora de finalización del envío. Nunca se deben crear varios slots y varias invitaciones de catch-up solo para alcanzar la fecha actual.

Regla propuesta:

1. Al reclamar el slot debido, conservar su instante como `scheduledAt`.
2. No fijar todavía `Campaign.nextExecutionAt` al futuro como si el trabajo hubiera sido exitoso, salvo que se use un campo separado de claim/cursor y la recuperación pueda probar pendientes.
3. Tras cierre `COMPLETED` o `COMPLETED_WITH_ERRORS` con ledger completo y política de retries aplicada, calcular la primera ocurrencia programada estrictamente posterior al slot procesado que no requiera una ejecución atrasada separada.
4. Si se detectaron slots omitidos por downtime, consolidarlos según estrategia de catch-up en una unidad de recuperación y saltar los slots intermedios, sin múltiples envíos atrasados.
5. Ante fallo total de extracción/envío, no marcar como procesadas compras elegibles pendientes ni avanzar cutoff exitoso. No cerrar Campaign recurrente como `COMPLETED` mientras haya trabajo pendiente de recuperación con política no resuelta. La Campaign puede mantener vencida la programación o pasar a tratamiento operativo según política OPEN.

**OPEN:** persistencia de `nextExecutionAt` mientras el slot está `PROCESSING`, clave de ocurrencia tras una recuperación consolidada y política de avance luego de fallo total/parcial.

## 5. Central Scheduler

### 5.1 Responsabilidades

El `CampaignScheduler` es un coordinador global con un tick configurable. Cada tick:

1. Lee una cantidad limitada de Campaigns vencidas, activas para ejecución y no finalizadas (`SCHEDULED` o `ACTIVE`, `nextExecutionAt <= now`).
2. Ordena candidatos de forma determinista por `nextExecutionAt`, luego ID estable.
3. Reclama cada candidato atómicamente en base de datos y crea/recupera un `CampaignExecution` con clave idempotente.
4. Encola o invoca un worker acotado sin sostener la transacción de claim.
5. Finaliza rápidamente para que el tick no tenga una duración proporcional a toda la audiencia.

No se crea una tarea `@Cron` por Campaign. La frecuencia de sondeo puede ser más corta que una recurrencia de negocio, pero no cambia el calendario de Campaign. Intervalo, `batchSize`, concurrencia máxima y mecanismo de despacho son **OPEN**.

### 5.2 Búsqueda de due Campaigns

Consulta conceptual:

```text
Campaign.status IN (SCHEDULED, ACTIVE)
AND Campaign.nextExecutionAt <= databaseNow
AND (no active claim OR claim expired and safely recoverable)
ORDER BY nextExecutionAt, campaignId
LIMIT configuredBatchSize
```

La lectura de candidatos no constituye un claim: varias instancias pueden observar la misma fila. Cada candidato debe pasar por operación atómica de claim/creación idempotente. La consulta debe usar el índice recomendado `(status, nextExecutionAt)` y limitarse para evitar cargar todas las Campaigns en memoria.

### 5.3 Cadencia y límites de trabajo

- `pollInterval`: configurable, global; no representa frecuencia de negocio.
- `campaignBatchSize`: máximo de campañas reclamadas por tick.
- `workerConcurrency`: límite de ejecuciones concurrentes por pod y/o sistema.
- `audienceBatchSize`: tamaño de página/lote que determine el contrato de CF/Analytics.
- `providerBatchSize`: límite que determine Emblue.

Los valores permanecen **OPEN** hasta medir volumen y obtener SLAs/cuotas externos. Evitar mantener la respuesta HTTP o el request de Angular abierto durante una ejecución completa.

## 6. Claim transaccional y multi-instance idempotency

### 6.1 Riesgo

`@nestjs/schedule` dispara el cron en cada instancia de la aplicación. Si hay más de un pod, cada uno puede leer la misma Campaign vencida. `replicaCount: 1` de Helm es solo un default del chart; HPA puede configurarse, y la cantidad efectiva desplegada no se verificó. Por ello el diseño no puede depender de singleton en memoria.

### 6.2 Unidad idempotente

Cada ocurrencia ordinaria usa una identidad determinista de slot derivada conceptualmente de `campaignId + scheduledAt/slot`, protegida por `UNIQUE(campaignId, executionKey)`. Un tick repetido del mismo slot reutiliza/encuentra el trabajo existente y no crea una nueva Execution. Una recuperación consolidada o retry que requiera nueva Execution utiliza una nueva `executionKey` y referencia explícita a la ejecución original mediante `recoveryOfExecutionId` o equivalente. Algoritmos definitivos de clave y recuperación permanecen OPEN.

### 6.3 Claim corto y compartido

Opciones a decidir en ADR:

- selección de filas con bloqueo transaccional (`FOR UPDATE SKIP LOCKED`) y creación de Execution en la misma transacción;
- transición condicional/compare-and-set sobre Campaign o una fila de lease más unique constraint;
- advisory lock PostgreSQL con protección durable adicional por unique key.

Requisitos mínimos de cualquiera de las opciones:

1. Una sola instancia gana un slot; perdedores continúan sin procesar esa Campaign.
2. La creación de `CampaignExecution(PENDING)` y claim lógico quedan atómicos o protegidos por unicidad; un slot ya registrado no origina otra Execution por cada tick.
3. El lease incluye owner técnico, `claimedAt` y vencimiento; permite recuperar una instancia muerta.
4. La renovación del lease ocurre mientras el worker progresa, sin bloquear otros slots.
5. El claim/lease no se considera prueba de envío ni de audiencia procesada.
6. Las transacciones son breves y finalizan antes de llamadas a fuente externa/Emblue.
7. El sistema protege también la unicidad de `CampaignRecipient` por Campaign + ID de compra.

No usar `case_locks` como substituto automático: ese lock es para edición de casos y su modelo/semántica no definen claims de ejecución de campañas.

## 7. Lifecycle de Campaign y Execution

### 7.1 Campaign

| Situación | Transición funcional |
|---|---|
| Programación válida antes de primer envío | `DRAFT → SCHEDULED`, guardar `nextExecutionAt`. |
| Tiene ejecución concluida y quedan slots dentro de EndDate | `SCHEDULED → ACTIVE`; continuar como ACTIVE. |
| No existe próxima ocurrencia dentro de EndDate o ONE_TIME finalizó según regla | `→ COMPLETED` solo si no hay trabajo pendiente de recuperación cuya política esté sin resolver. |
| Operador suspende | `SCHEDULED/ACTIVE → SUSPENDED`; scheduler no reclama slots nuevos. |
| Suspensión y reanudación | `SUSPENDED → SCHEDULED/ACTIVE` y recalcular próximo slot según regla aprobada. |
| Operador cancela | `→ CANCELLED`; no reclamar ocurrencias futuras. |
| Falla de una Execution | No cambia automáticamente Campaign a un estado no definido. Retención de `nextExecutionAt` y retry requieren política OPEN. |

Una suspensión/cancelación que ocurre mientras Execution ya está `PROCESSING` no cancela mágicamente la llamada externa en vuelo. La política de stop/drain/finish para trabajo en curso es OPEN en FOUND-001.

### 7.2 Execution

| Estado | Significado operativo |
|---|---|
| `PENDING` | Slot vencido y registrado, aún no comenzó el procesamiento. |
| `PROCESSING` | Worker obtuvo/renovó el claim y procesa snapshot, audiencia y lotes. |
| `COMPLETED` | Proceso concluyó sin errores según semántica de resultado aprobada. |
| `COMPLETED_WITH_ERRORS` | Procesamiento concluyó y conserva resultados individuales, con fallos parciales. |
| `FAILED` | Falla total que impide completar la Execution; detalle sanitizado. Es terminal, inmutable y no representa procesamiento exitoso de la audiencia. |

Transición normal: `PENDING → PROCESSING → terminal`. Los estados terminales no se regresan a PROCESSING ni se sobrescriben. Una recuperación de worker con Execution aún `PROCESSING` puede reasumir el claim vencido sobre esa misma Execution únicamente tras verificar progreso durable y fencing vigente. Una Execution terminal no se reabre; retry de recipients elegibles crea nueva Execution con nueva `executionKey` y `recoveryOfExecutionId` o equivalente.

### 7.3 Creación idempotente

Al vencer una ocurrencia, el ganador de claim crea `CampaignExecution` en `PENDING`, snapshot de configuración, valores de evaluación cuando comience la resolución y clave única del slot. La transición a `PROCESSING` se realiza al iniciar worker. Un tick que vuelve a ver el mismo `nextExecutionAt` encuentra la Execution ya asociada al mismo `executionKey`; no registra otra. Si existe una Execution terminal FAILED, no se reabre ni se reemplaza silenciosamente bajo el mismo key.

## 8. Audience incremental, offset y cutoff

### 8.1 Regla obligatoria por ejecución

Cada ejecución procesa únicamente compras que cumplen **todas** estas condiciones:

1. Coinciden con la segmentación efectiva congelada en el snapshot de esa Execution:
   - Division y Department obligatorios;
   - Auxiliary Classification opcional;
   - Company obligatoria;
   - Format y Store opcionales;
   - OR dentro del mismo grupo de multiselect y AND entre grupos.
2. Son elegibles por fecha de negocio congelada para la Execution: `PurchaseDate + PostPurchaseOffset <= evaluationDate`. El timestamp técnico `eligibilityCutoffAt` se registra por separado y no sustituye a `evaluationDate`.
3. No han sido procesadas previamente por esa Campaign, deduplicando con clave lógica `campaignId + purchaseId/transactionId`.
4. Tienen los datos requeridos para intentar envío según políticas de calidad/privacidad acordadas; los inválidos se contabilizan conforme regla OPEN y no se envían.

`PostPurchaseOffset` permanece en el esquema para campañas existentes. Las campañas nuevas usan 0 y el formulario no lo expone. Se prepara un rango opcional de fechas de compra (`purchaseDateFrom` / `purchaseDateTo`), inclusivo y con extremos independientes. El proveedor PostgreSQL provisional lo aplica sobre `invoice_business_date` junto con la fecha de evaluación. La migración está preparada pero no aplicada; el contrato equivalente con CF/BI sigue pendiente. El backend calcula la audiencia; Angular no recibe el universo de destinatarios.

### 8.2 Incrementalidad

En cada ocurrencia, la fuente devuelve compras que cumplen filtros y offset en ese momento. PEC consulta contra su ledger y no reenvía compras ya registradas para la Campaign. Una misma persona puede recibir otra invitación si existe otra compra elegible distinta y el negocio no define una regla adicional de frecuencia por cliente.

La ventana incremental no se calcula como `PurchaseDate > lastExecutionAt`: eso perdería compras antiguas que cumplen offset o compras que llegaron tarde a la fuente. El ledger por purchase ID es la protección de duplicados; cutoff gobierna elegibilidad temporal, no es sustituto de deduplicación.

### 8.3 Registro antes del envío

Para evitar dos workers que procesen la misma compra:

1. Recuperar una página de resultados fuente.
2. Validar/normalizar identidad de compra sin loggear email.
3. Intentar reservar/crear `CampaignRecipient` con uniqueness Campaign + purchase usando reserva temporal.
4. Si conflicto: marcar conteo `duplicateCount`/resultado `SKIPPED_DUPLICATE` asociado al outcome apropiado, sin modificar el Recipient original ni enviar otra solicitud por ese duplicado.
5. Si obtiene reserva, inspeccionar ledger y `CampaignRecipientAttempt`; registrar/retomar outcome pendiente y enviar solo si no existe envío confirmado ni solicitud ambigua sin reconciliar.
6. Persistir aceptación técnica, resultado operativo y referencia disponibles por separado antes de avanzar al siguiente lote; no equiparar aceptación con entrega.

La operación de reserva y el dispatch externo nunca forman una transacción distribuida. Resultado ambiguo por timeout requiere reconciliación o idempotencia externa; no repetir ciegamente.

### 8.4 Actualización segura del cutoff

- Congelar `eligibilityCutoffAt` (instante técnico), `evaluationDate` (fecha de negocio) y criterios en snapshot al inicio de la resolución para que todas las páginas/lotes usen los mismos valores.
- No recalcular ninguno de esos valores entre páginas ni al reiniciar el worker.
- No marcar exitoso ningún cutoff al crear la Execution ni al emitir la primera página.
- Confirmar completitud de lectura y persistencia de recipients/outcomes antes de considerar exitoso el procesamiento de una Execution.
- Un fallo total de fuente o despacho no marca compras pendientes como procesadas ni avanza un cutoff exitoso. La unicidad del ledger evita crear otro Recipient, pero una reserva no equivale a envío; la recuperación debe revisar Attempts antes de continuar.
- Cualquier cutoff exitoso global de Campaign es una propuesta **OPEN**, no un watermark obligatorio, y nunca sustituye la deduplicación por compra.
- Si la ejecución se completa con errores, conservar cutoff de la ejecución pero mantener fallidos en flujo de retry separado; no reinsertarlos como nuevos recipients de la siguiente ejecución ordinaria.

**OPEN:** si se requiere persistir un cutoff exitoso global de Campaign aparte de `lastExecutionAt`; criterio de completitud ante fuente parcialmente paginada; corrección tardía de compras; transición de Recipient FAILED y criterio de éxito tras `COMPLETED_WITH_ERRORS`. No se establece watermark/lookback obligatorio.

## 9. Catch-up y downtime recovery

### 9.1 Objetivo

Tras una caída, recuperar compras que cumplen los filtros y el offset sin crear una Execution por cada tick/slot perdido ni lanzar una ráfaga de envíos atrasados innecesarios.

### 9.2 Estrategia propuesta: recuperación consolidada

Cuando `nextExecutionAt` quedó atrás en varias ocurrencias:

1. Crear/reclamar una sola unidad de recuperación por Campaign para el backlog vencido.
2. Conservar en snapshot la ocurrencia más antigua pendiente o el rango consolidado de slots (regla exacta OPEN), `recovery=true`, hora real de inicio, `eligibilityCutoffAt` y `evaluationDate` congelados.
3. Resolver una sola audiencia incremental usando `PurchaseDate + Offset <= evaluationDate` y excluir compras presentes en el ledger.
4. No reenviar las mismas compras por cada slot perdido.
5. Al completar según política acordada, avanzar `nextExecutionAt` al siguiente slot futuro de calendario, saltando slots ya absorbidos por recovery.
6. Si falla toda la recuperación, conservar compras pendientes sin marcarlas procesadas y no avanzar cutoff exitoso. No reabrir una Execution terminal `FAILED`; si un retry requiere nueva Execution, usar nueva `executionKey` y relación `recoveryOfExecutionId` o equivalente.

Así se consolida cantidad de ciclos, pero puede cambiar el número/calendario de invitaciones que habría ocurrido en operación normal. El negocio debe aprobar que una compra genere máximo una invitación por Campaign aunque haya slots omitidos; esto se alinea con dedupe Campaign+purchase, pero la política de recuperación como tal sigue OPEN.

### 9.3 No catch-up ilimitado

No ejecutar un bucle que envíe una campaña atrasada repetidamente hasta que `nextExecutionAt > now`. No materializar todas las ocurrencias vencidas como mensajes separados sin decisión de negocio. Si existe ventana máxima de recuperación o backlog demasiado antiguo, pausar/alertar y requerir intervención en vez de crear una ráfaga.

**OPEN:** retención de datos fuente y procedimiento operativo para desbloquear backlog mayor a 30 días. La consolidación, límite inicial configurable de 30 días, comportamiento al superar el límite y regla post-EndDate están APPROVED en §17.1.

## 10. Fallos, estado final y retry separation

### 10.1 Clasificación de resultado

- `COMPLETED`: audiencia y lotes terminan; no hay errores por recipient de acuerdo con la respuesta comprobable del proveedor.
- `COMPLETED_WITH_ERRORS`: parte del trabajo terminó correctamente y parte falló; se conservan outcomes por recipient y conteos.
- `FAILED`: fallo total o condición que imposibilita completar la unidad de trabajo. Es terminal, inmutable, no acredita audiencia procesada exitosamente y la causa queda sanitizada.

El significado de éxito (`Emblue accepted` frente a email delivered) depende del contrato Emblue y está OPEN. Una Execution `FAILED` no marca como procesadas las compras pendientes ni avanza cutoff exitoso. Webhooks no deben cambiar retroactivamente una Execution terminal sin una política explícita de reconciliación. Una Campaign recurrente no se cierra `COMPLETED` mientras existan trabajos pendientes de recuperación cuya política no esté resuelta.

### 10.2 Reintentos separados

El retry de fallidos no debe ser una nueva ejecución periódica que vuelva a enviar todos los recipients. Propuesta:

- mantener `CampaignRecipient` y su clave por Campaign + purchase;
- registrar cada retry como `CampaignRecipientAttempt` o entidad/evento histórico vinculada al recipient;
- reintentar solo recipients cuyo último resultado lo permita y para los que exista resultado no ambiguo o reconciliación segura;
- una reserva vencida solo permite recuperar ownership; antes de reenviar, revisar ledger, `CampaignRecipientAttempt` y resultado conocido del proveedor. No reenviar envíos confirmados; los resultados ambiguos requieren reconciliación o idempotencia externa confirmada;
- reutilizar clave interna Campaign + purchase y, si Emblue confirma soporte, su idempotency key;
- aplicar backoff acotado, máximo de intentos y ventana acordados;
- preservar `CampaignExecution` final; una nueva Execution de retry usa nueva `executionKey` y relación `recoveryOfExecutionId` o equivalente conforme DATA/API.

DATA-001 propone tabla de intentos, pero transición tras `FAILED`, permisos de retry y efecto en estado agregado permanecen OPEN. No crear un estado `RETRYING` sin aprobación del enum funcional.

## 11. Batch processing y límites de concurrencia

### 11.1 Por Campaign

El worker consume CF/Analytics paginando; no carga una audiencia completa en memoria ni en Angular. Para cada página registra progreso durable suficiente para retomar. `pageSize`/cursor se define al conocer el contrato fuente.

### 11.2 Hacia Emblue

Agrupar mensajes solo dentro del límite real de Emblue. Si la respuesta es por elemento, actualizar recipient/attempt individualmente. Si es únicamente por lote, la clasificación de fallos parciales depende del contrato. No declarar `SENT` por éxito de un lote si no se puede determinar qué elementos fueron aceptados según la regla aprobada.

### 11.3 Control de carga

- límite de Campaigns en proceso por réplica y global;
- límite de requests de lectura concurrentes a CF/Analytics;
- límite de lotes de envío concurrentes a Emblue;
- pausa/circuito ante rate limits o fallas sostenidas;
- fairness para que una audiencia muy grande no monopolice el worker;
- backpressure cuando el origen o proveedor no puede consumir al ritmo de PEC.

Valores, orden de prioridades, concurrencia máxima, mecanismo de cola y manejo de cuotas son OPEN hasta conocer audiencia máxima, ventana de envío y límites de proveedor.

## 12. Concurrencia con acciones administrativas

- La edición de Campaign activa requiere suspender primero conforme FOUND-001.
- El worker utiliza snapshot inmutable: una edición posterior no cambia filtros ni calendario de la ejecución en curso.
- Si operador suspende/cancela después del claim, el worker verifica el estado en puntos seguros antes de iniciar nuevos batches; el comportamiento de los batches ya enviados/en vuelo está OPEN.
- La operación Resume debe recalcular próximo slot sin duplicar el `executionKey` de un slot ya reclamado.
- Control optimista de versión/actualización condicional para Campaign y suspensión/claim concurrentes se recomienda; mecanismo concreto OPEN.
- Una Campaign que pasa a COMPLETED/CANCELLED nunca debe volver al conjunto de candidatos por un `nextExecutionAt` residual.

## 13. Pseudocódigo técnico ilustrativo

### 13.1 Tick global y claim

```text
onGlobalSchedulerTick(now):
    candidates = findDueCampaigns(
        status in [SCHEDULED, ACTIVE],
        nextExecutionAt <= now,
        order by nextExecutionAt, campaignId,
        take = configuredBatchSize
    )

    for candidate in candidates:
        claim = database.transaction:
            lock/recheck candidate state and due slot
            if another unexpired claim owns candidate:
                return NOT_CLAIMED

            slotKey = deterministicKey(candidate.id, candidate.nextExecutionAt)
            execution = insert PENDING with unique(campaignId, slotKey)
                or load existing execution for same slot
            if existing execution is PROCESSING with expired lease and safe durable progress:
                recover that same execution
            if existing execution is terminal:
                do not reopen or create another execution for this slot on this tick
            persist short lease(owner, claimedAt, expiresAt)
            return execution and lease

        if claim acquired:
            dispatch bounded worker(execution.id)
```

El método concreto para bloquear filas y ejecutar `insert-if-absent` debe seleccionarse con el motor/version PostgreSQL disponible. El pseudocódigo no afirma que Prisma tenga un helper específico para `SKIP LOCKED`.

### 13.2 Worker por Execution

```text
processExecution(executionId):
    execution = load nonterminal execution and immutable campaign snapshot
    acquireOrRenewLease(execution)
    transition PENDING -> PROCESSING once
    if execution has no frozen evaluation values:
        eligibilityCutoffAt = capture technical evaluation timestamp once
        evaluationDate = derive business evaluation date under approved rules
        persist both values in immutable snapshot before source query
    else:
        reuse stored eligibilityCutoffAt and evaluationDate

    sourceCursor = resume durable cursor, if supported
    while source has next bounded page:
        assert lease is valid
        page = source.read(snapshot.filters, evaluationDate, snapshot.offset, sourceCursor)

        for purchase in page:
            if not matches segmentation: continue
            if purchase.purchaseDate + offset > evaluationDate: continue
            if missing/invalid required identity: record sanitized exclusion outcome; continue

            recipient, reservation = reserveOrLoad unique(campaignId, purchaseId/transactionId)
            if reservation is owned by another live worker:
                continue
            if ledger/attempts show purchase already processed or send confirmed:
                record duplicate count/outcome
                continue
            if reservation expired:
                take ownership and inspect attempts/provider result before continuing
            if provider result is ambiguous:
                reconcile or use confirmed external idempotency; do not resend blindly

            persist reservation and PENDING attempt before external send
            reservation is not proof of successful send or processed purchase
            add recipient to bounded provider batch

        persist source cursor and recipient reservations
        send batch through provider outside database transaction
        persist technical acceptance, operational recipient outcomes and external references distinctly
        never resend confirmed sends; ambiguous outcomes require confirmed reconciliation/idempotency
        stop/continue only according to transient/permanent/ambiguous classification

    if all work completed without recipient errors:
        finalize execution COMPLETED
    else if work completed with per-recipient failures:
        finalize execution COMPLETED_WITH_ERRORS
    else if work cannot complete:
        finalize execution FAILED with sanitized summary

    in short database transaction:
        persist final counts and lastExecutionAt semantics
        advance scheduling only under approved rule; FAILED never advances successful cutoff
        keep Campaign non-COMPLETED while unresolved pending recovery work exists
        set nextExecutionAt or Campaign COMPLETED if next slot exceeds EndDate and no unresolved recovery remains
        release lease
```

No external HTTP call debe ocurrir dentro de los bloques de transacción descritos. La respuesta incierta del proveedor queda en estado reconciliable y no se trata automáticamente como fallo reintentable.

### 13.3 Recovery de lease vencido

```text
recoverStaleWork(now):
    stale = find PROCESSING executions with expired lease (bounded)
    for execution in stale:
        transaction:
            atomically claim expired lease for this same execution
            keep immutable snapshot, eligibilityCutoffAt, evaluationDate, cursor and recipient keys
        for each reserved recipient:
            inspect CampaignRecipient ledger, CampaignRecipientAttempt history and known provider result
            expired reservation grants ownership recovery only; it does not authorize resend
            never resend a confirmed send
            reconcile ambiguous result or use only confirmed external idempotency before any resend
        resume only unfinished work whose outcome is known and not already confirmed
    if a later retry requires a new execution:
        create a new executionKey and link recoveryOfExecutionId to the original
```

Si no es seguro continuar, la ejecución se finaliza `FAILED` con razón sanitizada y se requiere retry explícito según política. No se resetea una Execution terminal.

## 14. Diagramas de secuencia textuales

### 14.1 Sondeo, claim y envío

```text
Nest Scheduler (cada intervalo global)
  -> CampaignScheduler: tick(now)
  -> PostgreSQL: listar due Campaigns en páginas pequeñas
  -> PostgreSQL: transacción breve, revalidar slot + claim + crear Execution única PENDING
  <- PostgreSQL: claim ganado / ya reclamado
  -> CampaignExecutionWorker: procesar Execution
  -> PostgreSQL: marcar PROCESSING y congelar eligibilityCutoffAt + evaluationDate en snapshot
  -> CF/Analytics: leer página según filtros + offset + evaluationDate
  <- CF/Analytics: purchases candidatas
  -> PostgreSQL: reservar ledger único Campaign + Purchase; revisar Attempts antes de continuar
  -> Emblue: solicitud transaccional individual o agrupada solo si el contrato lo permite
  <- Emblue: aceptación técnica/resultado operativo según contrato OPEN
  -> PostgreSQL: guardar aceptación, outcome del Attempt y eventos de entrega por separado
  -> Worker: no repetir envíos confirmados; reconciliar resultados ambiguos antes de cualquier resend
  -> PostgreSQL: finalizar Execution y actualizar estado/calendario con regla aprobada
```

### 14.2 Dos réplicas compiten por el mismo slot

```text
Replica A                      PostgreSQL                       Replica B
   |-- lee Campaign due --------->|<-------- lee Campaign due --|
   |-- intenta claim en tx ------>|<------ intenta claim en tx --|
   |                              | serializa/unique constraint  |
   |<-- claim ganado -------------|------------ claim perdido -->|
   |-- crea/usa única Execution   |               no envía       |
   |-- procesa fuera de lock      |                               |
```

El aislamiento efectivo debe probarse bajo la configuración de producción. La lectura duplicada es admisible; la doble ejecución y doble recipient no.

### 14.3 Caída y catch-up consolidado

```text
Downtime: pasan varios slots de FREQUENCY sin worker
Al volver:
  Scheduler -> detecta Campaign due y slots omitidos
  -> crea/reclama una sola Execution recovery (no una por slot atrasado)
  -> congela eligibilityCutoffAt técnico y evaluationDate de negocio
  -> consulta compras elegibles contra evaluationDate y filtra ledger Campaign + purchase
  -> recupera reservas inspeccionando Attempts/resultados del proveedor; guarda progreso durable
  -> si termina según política: avanza nextExecutionAt a siguiente slot futuro
  -> si falla totalmente: FAILED queda terminal, no procesa compras pendientes ni avanza cutoff exitoso
  -> Campaign no queda COMPLETED mientras haya recuperación pendiente sin política resuelta
  -> no crea una ejecución por tick/slot perdido ni una ráfaga de envíos
```

La consolidación no define si se usa el primer slot omitido, el último o un rango en la idempotency key: OPEN.

## 15. Observabilidad, métricas y logs

### 15.1 Métricas operativas sugeridas

- `campaign_scheduler_tick_total`, duración del tick y candidatos examinados/reclamados/omitidos;
- ejecuciones por estado, edad de la Execution `PROCESSING` más antigua y leases vencidos;
- tiempo de resolución de audiencia, páginas leídas, compras elegibles, duplicadas y excluidas agregadas;
- recipients pendientes, aceptados/rechazados por proveedor cuando comprobables y fallidos;
- latencia/error rate de CF/Analytics y Emblue, retries/ambiguous outcomes y backlog de recuperación;
- diferencia entre `now` y `nextExecutionAt` para medir retraso operativo;
- duración desde `PENDING` a `PROCESSING` y tiempo total de Execution.

No son métricas aprobadas de producto ni garantizadas por el stack actual. Stack de métricas, nombres/exportadores, dashboards, alertas y umbrales quedan OPEN.

### 15.2 Logs sanitizados

Registrar `campaignId`, `executionId`, `executionKey` opaca/no sensible, `requestId`/correlation ID, pod/versión, etapa, duración, status, conteos, código normalizado y número de intento. No registrar email, nombre, payload fuente/proveedor, token de atribución, token/API key, URL completa con correlación ni `purchaseId`/`transactionId` en texto de log.

El checkout cuenta con `requestDiagnostics` y sanitización de logger para valores sensibles; son apoyo, no autorización para volcar payloads completos. Los jobs deben emitir su propio contexto técnico aunque no nazcan de una request HTTP. El identificador de correlación de job no debe reutilizar ni exponer secretos.

Alertar por executions atascadas, lease expirado recurrente, crecimiento de backlog, errores sostenidos de fuente/proveedor, recuperación cercana a EndDate y resultados ambiguos que requieran conciliación. Retención y umbrales OPEN.

## 16. Riesgos y mitigaciones

| Riesgo | Mitigación propuesta |
|---|---|
| Cada pod ejecuta el cron | Claim durable compartido, unique execution key y unique Campaign + purchase. |
| Worker muere después de llamar Emblue, antes de guardar outcome | La reserva expirada solo permite recuperar ownership; inspeccionar Attempt y resultado del proveedor. Nunca repetir envío confirmado; resultado ambiguo requiere reconciliación o idempotencia externa confirmada. |
| Fuente cambia entre páginas | Snapshot de filtros, `eligibilityCutoffAt` y `evaluationDate`, cursor consistente si contrato lo ofrece; de lo contrario documentar limitación y regla de relectura. |
| Downtime crea avalancha de campañas o envíos | Batch global, límites de concurrencia, una recuperación consolidada por Campaign y backpressure. |
| Retry usa nueva identidad y duplica compra | Reutilizar Recipient por Campaign + purchase; guardar nuevo Attempt. |
| nextExecutionAt avanza aunque fuente falló totalmente | No marcar compras pendientes como procesadas ni avanzar un cutoff exitoso. Un cutoff global de Campaign es opcional y OPEN; no sustituye deduplicación por compra. |
| Campaign editada mientras corre worker | Snapshot inmutable y suspensión obligatoria antes de editar ACTIVE. |
| EndDate pasó durante downtime | Respetar ocurrencias válidas hasta el límite local inclusivo si esa representación se confirma; timezone, conversión y recuperación tras expiración OPEN; no fabricar múltiples ejecuciones. |
| Métricas/logs revelan PII | Agregación, sanitización, allowlist de campos y acceso/retención limitados. |

## 16.1 Cierre de políticas v1 de scheduler y recovery (APPROVED)

Esta sección sustituye los OPEN operativos anteriores que contradigan estas reglas. No habilita Schedule/Resume ni activa un scheduler.

### Máquina de estados

| Entidad | Transición/regla |
|---|---|
| Campaign | `DRAFT → SCHEDULED` al Schedule válido; `SCHEDULED/ACTIVE → SUSPENDED` al Suspend; `SUSPENDED → SCHEDULED` antes de primera Execution o `ACTIVE` si ya hubo procesamiento al Resume; calendario vencido no crea slots nuevos. `COMPLETED` solo al terminar calendario y quedar sin trabajo pendiente/en curso/recuperable. `CANCELLED` y `COMPLETED` terminales según reglas vigentes. |
| Execution | `PENDING → PROCESSING → COMPLETED / COMPLETED_WITH_ERRORS / FAILED`. Una PROCESSING con lease expirado solo se retoma con progreso durable y fencing vigente. Las tres terminales son inmutables. Fallo terminal recuperable genera una Execution nueva relacionada. |
| Recipient / Attempt | Un Recipient conserva identidad única Campaign + Purchase. Los retries usan nuevos Attempts asociados a nueva Execution y solo incluyen recipients elegibles. No se reenvía automáticamente un resultado ambiguo. |

### Slots, recovery y avance de calendario

1. Normalizar cada slot local aprobado (incluyendo timezone persistida, EndDate inclusiva y regla month-end ya aprobada) a un instante UTC determinista. `nextExecutionAt` es el próximo slot ordinario no procesado y válido, no un puntero para eliminar backlog.
2. En tick o Resume, adquirir claim antes de iniciar trabajo. Slots vencidos elegibles se condensan en una única Execution `recovery=true` por Campaign, con primer/último slot, `slotKeys` cubiertos y snapshot inmutable. No crear una Execution ni enviar por cada slot omitido.
3. Backlog máximo automático inicial: 30 días, configurable. Si el slot elegible más antiguo excede la ventana, no dispatch ni avance como procesado; emitir alerta y requerir intervención. No descartar los slots ni compras fuente.
4. Recovery procesa la audiencia pendiente una vez para el rango congelado, con deduplicación Campaign + purchase. Si concluye de forma válida, avanzar `nextExecutionAt` al primer slot ordinario futuro válido, nunca posterior a EndDate. Si falla, terminal FAILED inmutable, preservar pendientes y crear retry separado solo conforme a política.
5. Resume antes de EndDate evalúa una recovery consolidada cuando haya slots vencidos y calcula el siguiente slot futuro. Después de EndDate omite nuevos slots ordinarios, pero permite recovery de trabajo perteneciente a slots originalmente válidos. Cuando no exista calendario futuro ni trabajo pendiente/en curso/recuperable, Campaign puede pasar a COMPLETED.
6. `lastExecutionAt` se actualiza con `finishedAt` de la Execution terminal más reciente, también en FAILED. No representa inicio, aceptación del proveedor ni solo el último éxito.

### Identidad, claims y concurrencia

- Formatos propuestos deterministas/versionados: slot ordinario `v1:slot:<scheduledAtUtc>`; recovery `v1:recovery:<firstSlotUtc>:<lastSlotUtc>`; retry `v1:retry:<sourceExecutionId>:<retryOrdinal>`. El unique actual `(campaignId, executionKey)` evita duplicar la misma unidad; snapshot conserva zona/slot local y lista de slots cubiertos.
- Claim se realiza en transacción corta mediante bloqueo de fila o compare-and-set atómico que revalida estado, `nextExecutionAt`, lease y ausencia de claim vigente. La creación de Execution usa la clave única como segunda barrera. No sostener transacción/lock durante Analytics o Emblue.
- Cada propietario recibe lease y generación monotónica de fencing. Antes de cada dispatch y cada escritura persistente el worker verifica owner, expiración y generación; worker atrasado que perdió fencing no puede escribir ni comenzar otro lote.
- Suspend serializa con el claim: después de confirmar `SUSPENDED` no se aceptan claims/lotes nuevos. El batch ya iniciado se drena y persiste. Resume y tick revalidan estado bajo el mismo mecanismo para evitar carreras.
- El mecanismo exacto (row lock/`SKIP LOCKED` vs CAS) debe validarse para Prisma/PostgreSQL y con prueba concurrente. En Sprint 3.1A se agregó localmente `claimGeneration` y se implementó CAS en el servicio; la carrera todavía no se verificó contra PostgreSQL.

### Reintentos y emBlue

- Hasta 3 intentos automáticos de retry además del envío inicial, solo para fallos transitorios confirmados, con backoff exponencial y jitter. Permanentemente rechazado y outcome ambiguo no generan retry automático.
- Un retry es nueva Execution relacionada, nueva clave determinista y subset de recipients elegibles; terminales y outcomes previos permanecen inmutables. No marcar compra procesada al reservar ni tras fallo total.
- Registrar por separado: request aceptada por API, procesamiento asíncrono del proveedor y entrega efectiva. Una aceptación HTTP no prueba procesamiento ni entrega. Un timeout/caída después del dispatch es ambiguous; reconciliar por consulta/identificador o idempotency key documentada antes de cualquier repetición. No asumir que emBlue ofrece idempotencia.
- Los parámetros base/tope del backoff, jitter y clasificador concreto de error requieren política operacional/contrato confirmado. Evento de entrega solo actualiza una proyección cuando contrato y reconciliación lo permitan; no reescribe una Execution terminal.

## 17. OPENs

| ID | Pendiente |
|---|---|
| OPEN-SCHED-01 | Elección física entre row lock/`SKIP LOCKED` y CAS atómico, validada con versión PostgreSQL/Prisma y pruebas concurrentes. Invariante de claim atómico APPROVED. |
| OPEN-SCHED-02 | Duración/renovación del lease, alertas y operación de stale work. Lease + fencing/protección equivalente APPROVED; valor de configuración pendiente. |
| OPEN-SCHED-03 | Intervalo global, batch size, límites por pod/global, workers/cola y fairness. |
| OPEN-SCHED-04 | Default Ecuador `America/Guayaquil`, persistencia explícita en Campaign y no inferencia del navegador están aprobados. Siguen OPEN otras zonas de negocio, DST, horas inexistentes/repetidas y conversión de fechas locales a instantes. |
| OPEN-SCHED-05 | **Cerrado en Sprint 2.8.1:** `MONTHLY`/`QUARTERLY` conservan el día de `StartDate`; cuando no existe, usan el último día del mes sin cambiar el ancla. Las ocurrencias se calculan desde StartDate y el índice, incluidos años bisiestos. |
| OPEN-SCHED-06 | EndDate local inclusiva y recovery post-EndDate de slots originalmente válidos APPROVED. Siguen OPEN otras zonas, DST/horas ambiguas y entrega del trabajo que cruza límite operacional. |
| OPEN-SCHED-07 | Formato técnico exacto/versionado de keys y serialización/collation. Formatos propuestos `v1:slot`, `v1:recovery`, `v1:retry`; determinismo, unicidad Campaign+key y relación de retry APPROVED. |
| OPEN-SCHED-08 | Si se adopta cutoff exitoso global (propuesta opcional), su persistencia/criterio ante fuente parcial, `FAILED` y `COMPLETED_WITH_ERRORS`; nunca reemplaza ledger/deduplicación Campaign + Purchase. |
| OPEN-SCHED-09 | CLOSED para consolidación, ventana inicial de 30 días y Resume post-EndDate; queda OPEN la configuración operativa de alertas e intervención del backlog excedido. |
| OPEN-SCHED-10 | Semántica de avance/cutoff ante fallo parcial de fuente y criterios para datos de audiencia incompleta. Suspend/Resume y no completar con trabajo pendiente APPROVED. |
| OPEN-SCHED-11 | Mapeo implementable de outcomes/provider errors a transient/permanent/ambiguous; parámetros de backoff y scheduling de retry. Límites, nueva Execution relacionada, retry selectivo y no retry ambiguo/permanente APPROVED. |
| OPEN-SCHED-12 | CLOSED para Suspend: no claims/lotes nuevos y drenaje del batch iniciado. Cancel con batches en vuelo sigue OPEN. |
| OPEN-SCHED-13 | Paginación estable, consistencia y límite de lectura de CF/Analytics. |
| OPEN-SCHED-14 | Tamaño de lotes, límites, idempotencia, latencia y estado por destinatario de Emblue. |
| OPEN-SCHED-15 | CLOSED: `lastExecutionAt = finishedAt` de la última Execution terminal, incluso FAILED. |
| OPEN-SCHED-16 | Métricas, stack, alertas, SLOs, retención y acceso a logs/eventos. |

## 18. Criterios de cierre del diseño

Antes de implementar el scheduler productivo:

- seleccionar y probar un claim compartido que impida doble ejecución con múltiples réplicas;
- persistir `Campaign.timeZone` antes de programar (default Ecuador `America/Guayaquil`) y evaluar EndDate como fecha local inclusiva; definir y probar la conversión a instantes, otros mercados, DST y casos OPEN de recovery/reanudación;
- congelar `eligibilityCutoffAt` técnico y `evaluationDate` de negocio en el snapshot al iniciar audiencia y reutilizarlos tras reinicios;
- garantizar que `FAILED` sea terminal, no procese compras pendientes ni avance cutoff exitoso, y no cierre Campaign con recuperación pendiente sin política resuelta;
- garantizar `UNIQUE(campaignId, executionKey)`, identidad determinista del slot y que ticks repetidos no creen nuevas ejecuciones; recovery nuevo enlazado con nueva key cuando corresponda;
- recuperar reservas inspeccionando ledger, Attempts y resultados del proveedor; no repetir envíos confirmados ni reintentar resultados ambiguos sin reconciliación/idempotencia confirmada;
- documentar contratos CF/Analytics y Emblue que soportan paginación, límites, idempotencia y resultados ambiguos;
- definir recuperación y retry sin mutar estados históricos ni duplicar purchases;
- definir límites de carga, métricas, alertas y reglas de sanitización/retención;
- comprobar que una caída simulada entre reserva, dispatch y persistencia no produce reenvíos ciegos.

La existencia de `@nestjs/schedule`, transacciones Prisma en otros flujos o un `replicaCount` default de uno no satisface por sí sola estos criterios.

## 19. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.2 | 2026-10-18 | Aclaración de EndDate inclusivo y calendario; inmutabilidad de FAILED y recuperación pendiente; claves idempotentes y relación de retries; separación de `eligibilityCutoffAt`/`evaluationDate`; recuperación segura de reservas y resultados ambiguos; cutoff global opcional, no watermark obligatorio. |
| 0.3 | 2026-10-20 | Se aclara que diseño de scheduler queda DEFERRED con proveedor MOCK; catálogos sintéticos no crean audiencia ni recipients; `PUBLISHED` y validación PostgreSQL permanecen OPEN. El documento permanece DRAFT. |
| 0.4 | 2026-10-20 | Se agrega la regla de presentación en español de estados y modalidades; valores técnicos en inglés. El documento permanece DRAFT. |
| 0.4 | 2026-10-21 | Se cierra la duración inclusiva de recurrencias para validar la frecuencia permitida; el conteo usa fechas de calendario y no resuelve timezone, DST ni el límite de ocurrencia EndDate. Estado DRAFT conservado. |
| 0.4 | 2026-10-21 | Se aprueba timezone explícito por Campaign, default `America/Guayaquil` para Ecuador y EndDate local inclusiva, válida a SendTime y sin ocurrencias posteriores. Recovery, downtime, finalización al reanudar, DST y conversión permanecen OPEN; Schedule/Resume bloqueados por publicación y audiencia. Estado DRAFT conservado. |
| 0.4 | 2026-10-21 | Se aprueba la regla MONTHLY/QUARTERLY de anclaje a StartDate y ajuste al último día del mes sin desplazamiento acumulativo, también en años bisiestos; la operación se realiza sobre calendario local antes de UTC. Estado DRAFT conservado. |
| 0.5 | 2026-10-23 | Cierra políticas de scheduler/recovery: ventana 30 días, consolidación, Suspend/Resume, finalización, inmutabilidad, retry selectivo, `lastExecutionAt`, keys versionadas y fencing. Contrato de Emblue y detalles operativos configurables siguen OPEN. Estado DRAFT conservado. |
| 0.5 | 2026-10-23 | Registra adapter `sendEmail()` individual v2.3: respuesta `activityId` acredita aceptación API solamente; no reintenta resultados ambiguos ni activa scheduler. Consulta de actividad e integración persistida siguen OPEN. Estado DRAFT conservado. |

### Actualización Sprint 3.0 — alcance verificado del adapter

`EmblueService.sendEmail()` envía una solicitud individual por `POST /emails/send` con contrato v2.3 confirmado y devuelve `activityId` como aceptación de API. No confirma procesamiento asíncrono ni entrega. El servicio no reintenta; ante timeout, error de red, 5xx o response inesperado devuelve resultado ambiguo. No está conectado al scheduler ni persiste idempotencia/refs por Attempt. `POST /activities/find` no se usa hasta verificar su response. La prueba controlada NestJS está preparada pero no ejecutada; no habilita Schedule, Resume, scheduler o envíos de campaña. Estado DRAFT conservado.

### Actualización Sprint 3.1A — estado implementado localmente

`CampaignExecutionService` crea Execution ordinaria con key determinista/versionada, crea recovery con `coveredSlots` ordenados dentro del snapshot y crea retry relacionado con `recoveryOfExecutionId`. Los claims usan transacción breve, compare-and-set sobre estado/generación/lease y aumentan `claimGeneration`; la renovación, liberación y persistencia requieren owner, generación y lease vigentes. Las transiciones a estados terminales se condicionan a `PROCESSING`; no se reabre una Execution terminal.

`CampaignRecipientAttempt` tiene una clave interna única separada de cualquier `idempotencyKey` externo, enum de outcome, clasificación `TRANSIENT/PERMANENT` y `providerActivityId`. Se exige persistir `DISPATCHING` antes del outcome; `ACCEPTED` conserva el activity ID y no equivale a `SENT`. El retry crea otra Execution y solo incluye el último Attempt elegible con rechazo/fallo confirmado y clasificación transitoria. Outcomes `AMBIGUOUS`, accepted y permanentes quedan excluidos.

Esto es infraestructura interna: no hay rutas públicas nuevas, llamada al `EmblueService`, flujo de audiencia, scheduler, Schedule/Suspend/Resume ni envío automático. El instante retry se guarda en `CampaignExecution.scheduledAt`; no se añade `nextRetryAt`. La suite unitaria con mocks pasa, pero CAS/índices/transacciones requieren PostgreSQL aislado. La migración local no se aplicó; DRAFT se conserva.


### Convención Database-First (2026-10-23)

Las estructuras PostgreSQL que requiera scheduler/recovery deben especificarse en SQL revisable y ejecutarse manualmente. schema.prisma representa el esquema aplicado y Prisma Client se regenera con prisma generate; no se emplean comandos de migración Prisma. La migración Campaign se ejecutó manualmente en desarrollo según confirmación del usuario y el script está fuera de prisma/migrations. Las pruebas de concurrencia siguen pendientes de una base aislada. DRAFT conservado.

### Sprint 3.1B — motor local sin activación automática

`CampaignSchedulerService.runOnce()` consulta campañas vencidas en SCHEDULED/ACTIVE. Usa `CampaignTemporalService` para slots locales, conserva EndDate inclusiva y crea una Execution ordinaria o recovery consolidada con slots originales. El backlog máximo se controla con `CAMPAIGN_RECOVERY_MAX_BACKLOG_DAYS` (default 30; rango admitido 1–3650); si se excede genera warning y bloqueo sin avanzar cursor ni descartar slots. Materialización y avance de `nextExecutionAt` ocurren bajo transacción y lock Campaign; el key determinista incluye versión y slot/ventana. No hay Cron, activación en Helm ni envío. `runOnce` es dry-run por defecto. Recovery después de EndDate se limita a slots originalmente válidos; no genera slots posteriores. La concurrencia no se validó en PostgreSQL en esta sesión (suite omitida por entorno inaccesible). DRAFT conservado.

| 0.5 | 2026-10-23 | Registra el worker manual dry-run y recovery consolidada implementados; pruebas de concurrencia de Sprint 3.1B pendientes. DRAFT conservado. |

### Sprint 3.1B.1 — validación de slots y recuperación en PostgreSQL

La corrida aislada validó la serialización de ticks concurrentes, una sola Execution para el slot vencido, avance de `nextExecutionAt`, idempotencia ante un tick posterior (escenario de reinicio), Schedule y Suspend concurrentes con incrementos únicos de `version`, Resume después de EndDate con una única recovery y solo slots originalmente válidos, y rechazo de backlog mayor a 30 días sin modificar estado/cursor. No se materializaron envíos ni destinatarios. Resultado: 20/20 pruebas de integración PostgreSQL aprobadas; DRAFT conservado.
## Registro de validación Sprint 3.1C

Antes de Schedule/Resume se conserva el gate fail-closed. `GET /survey-campaigns/:campaignId/preflight` presenta las comprobaciones locales sin activar el scheduler. No existe resolución real de audiencia y el worker no debe invocar emBlue. Publicación, disponibilidad para el calendario completo, construcción de enlaces individuales y plantilla continúan bloqueos; no se crean ejecuciones ordinarias ni se altera estado como efecto del preflight.

| 0.5 | 2026-10-23 | Añade resultado de preflight y mantiene bloqueada la programación efectiva ante dependencias OPEN; scheduler automático y despacho continúan desactivados. DRAFT conservado. |
## Sprint 3.1C.1 — preflight y bloqueo de activación

El preflight reporta comprobaciones locales y evidencia disponible, incluyendo la regla Campaign status=1, isPublic=true, archived=false y la disponibilidad para el calendario completo. OPEN no se trata como aprobacion. El enlace individual generado/consumido por Surveys y su parametrizacion Campaign siguen OPEN.

No se añadió Cron ni conexión entre scheduler y emBlue. Ninguna página de audiencia se consulta ni se materializa en esta fase.

| 0.5 | 2026-10-23 | Aclara checks acotados del preflight y mantiene sin activación las rutas de ciclo de vida ante contratos OPEN. DRAFT conservado. |


## Sprint 3.1C.1 - publicacion de Survey para Campaign

Regla funcional aprobada para Automated Survey Campaigns: una Survey es elegible solo si `status = 1`, `isPublic = true` y `archived = false`. `status=1` aislado no demuestra publicacion ni cambia el significado global de Survey. La ruta publica existente conserva su comportamiento, incluido el fallback para Surveys genericas; Campaign exige `isPublic=true` y no utiliza ese fallback.

El gate lee `content.availableFrom` y `content.availableTo` si estan configurados. Valida formato e intervalo y verifica que el calendario Campaign completo, desde inicio local hasta fin local inclusivo, quede cubierto. Usa la zona IANA de Campaign para el calendario y el parser server-local ya usado por la ruta publica para interpretar los limites Survey. Mantener TZ consistente entre replicas del API es un requisito operativo; acceso a respuestas despues de `availableTo` y enlace individual Campaign siguen pendientes.

Preflight reporta `SURVEY_PUBLICATION=READY` unicamente con la conjuncion aprobada; `SURVEY_CALENDAR_AVAILABILITY` distingue READY, BLOCKED y OPEN. Schedule y Resume vuelven a validar antes de mutar estado. No se modifica Prisma, no se cambia la ruta Surveys, y audiencia real, catalogos reales, plantilla y enlace individual siguen bloqueando la activacion. Se conserva v0.5 / DRAFT.

## Sprint 3.1C.2 - gate de Survey antes de Schedule/Resume

El gate Campaign usa `SurveyPublicationValidator` en preflight y antes de Schedule/Resume. Publicación requiere `status === 1`, `isPublic === true`, `archived === false`; `availableFrom/availableTo`, cuando existan, deben cubrir el calendario inclusivo programado. Una encuesta no elegible bloquea; una ventana inválida o insuficiente también bloquea. La disponibilidad incompleta se informa OPEN. Ninguna de estas verificaciones elimina bloqueos de URL individual, audiencia, plantilla o catálogos MOCK. v0.5 / DRAFT.

## Adaptación emBlue masiva manual (2026-10-27)

Se conserva `POST /survey-campaigns/:campaignId/execute-now` para despacho individual mediante `POST /emails/send`. Se agrega `POST /survey-campaigns/:campaignId/execute-now-bulk`, que recorre la audiencia paginada, prepara contenido personalizado por invitación y agrupa hasta 1.000 mensajes por `POST /emails/send_bulk`, conforme al contrato v2.3 aportado. El API registra cada Attempt y su correlación con la actividad/batch; ante timeout, respuesta no reconocible o errores sin correlación individual, conserva outcomes ambiguos y no reintenta automáticamente para evitar duplicados.

Cada mensaje usa la plantilla visual aprobada, incorpora los recursos gráficos entregados y personaliza nombre/logo del formato de compra. Los recursos se referencian por URL pública para no multiplicar adjuntos o Base64 dentro de lotes de hasta 1.000 mensajes.

El endpoint masivo es una acción manual autenticada que puede enviar correos reales cuando se invoque; no se ejecutó durante esta implementación. No se conectó al scheduler, no se activaron cron jobs y no se afirma entrega final a partir de la aceptación de emBlue. La integración de despacho automático, reconciliación de actividad/entrega, límites de tasa/tamaño del cuerpo y el contrato de errores por destinatario permanecen pendientes de confirmación. La fuente de audiencia provisional sigue sin habilitar Schedule/Resume.

La invitación utiliza un diseño HTML responsive basado en el modelo visual entregado. El agradecimiento muestra el nombre del formato de compra solo cuando las líneas consolidadas de la factura apuntan a un único formato y este resuelve a un formato PEC activo por ID exacto. Si no hay correspondencia inequívoca, usa “nuestro local”; no inventa la marca. La plantilla se escapa antes de interpolar el nombre y enlace. Logo/mascota gráficos quedan pendientes de una URL de imagen pública aprobada para correo; los assets locales del UI no se asumen accesibles desde el destinatario.

| 0.5 | 2026-10-23 | Registra regla Campaign de Survey, gate temporal y cobertura de pruebas; DRAFT conservado. |

## Sprint 3.1C.3 - condición de fuente de audiencia

El gate de disponibilidad no puede evaluar destinatarios mientras `CampaignAudienceProvider` no tenga una fuente y semántica verificadas. No existe evidencia actual de cursor, snapshot/as-of, orden estable, cutoff de cambios tardíos ni confirmación de compra. La interfaz con cursor y `pageSize` solo describe una costura interna, no autoriza una política de paginación o recuperación. Una lectura fallida nunca debe interpretarse como audiencia vacía. Schedule/Resume/Cron/dispatch siguen deshabilitados por la dependencia de audiencia real y catálogos reales; MOCK no es fuente de ejecución. v0.5 / DRAFT.

| 0.5 | 2026-10-23 | Precisa que paginación/cutoff y audiencia son dependencias contractuales, no comportamiento del scheduler confirmado. DRAFT conservado. |
## Sprint 3.1C.4 - fuente de audiencia staging propuesta

No se cambia el calendario ni se habilita scheduler. Como diseno futuro, cada materializacion de audiencia debe fijar el `load_id` completo antes de paginar, mantenerlo constante durante la lectura y registrar en el snapshot de Execution la version usada, una vez que DATA/API definan el campo. Un batch publicado debe permanecer inmutable. La paginacion debe ser estable y una carga que cambia/no esta publicada debe fallar cerrada, no convertirse en pagina vacia ni en elegibilidad cero. No asumir que un batch nuevo cambia retrospectivamente una Execution existente.

Persisten OPEN el corte de elegibilidad, timezone de fecha de compra, retrasos/correcciones de fuente, retencion, politica de relectura durante recovery, unidad de destinatario y completitud de lote vacio. `bi_customer_purchases` y `bi_segmentation_catalog` son propuesta pendiente de BI; no se usa MOCK en ejecucion. Schedule/Resume/Cron/envios continuan bloqueados. v0.5 / DRAFT.

| 0.5 | 2026-10-23 | Registra dependencia de snapshot de audiencia estable para ejecuciones futuras; sin activar scheduler. DRAFT conservado. |
## Sprint 3.1C.4.1 - unidad de trabajo de audiencia

La unidad materializada de envio es factura por Campaign, no cliente ni linea de producto. Cuando una factura tenga varias lineas/productos/divisiones, el proveedor debe consolidar las filas y producir un Recipient si al menos una asignacion satisface filtros y elegibilidad. La identidad de deduplicacion es `(campaignId, invoice_source, invoice_external_id)`, que corresponde a la unicidad ya existente del Recipient. `load_id` debe fijarse para toda la Execution y persistirse en `configurationSnapshot` una vez integrado BI. No se activa scheduler ni despacho; elegibilidad, contacto y exclusion siguen siendo dependencias abiertas. v0.5 / DRAFT.
## Sprint 3.1D - limite de ejecucion con staging provisional

El proveedor PostgreSQL provisional aporta catalogos y candidatos sinteticos para validacion; no se usa para determinar destinatarios de una programacion efectiva. Preflight informa fuente/entorno y permite preview agregado, pero conserva `PROVISIONAL_DATA_SOURCE_NOT_APPROVED` y el bloqueo de audiencia real. Schedule/Resume siguen bloqueados mientras falten contrato BI validado, plantilla/enlace y demas condiciones vigentes.

No se activo Cron, scheduler automatico ni despacho a emBlue. La prueba de trazabilidad usa fixtures sinteticos y recorre provider → Execution → Recipient → Attempt sin transporte de envio. Las politicas de recovery aprobadas no cambian. DRAFT conservado.

| 0.5 | 2026-10-23 | Aclara que el staging local no habilita ejecucion ni envio real; DRAFT conservado. |

## Sprint 3.1E - límite de invitaciones (2026-10-23)

El servicio interno de correlación y el fixture de plantilla no se conectan a `CampaignSchedulerService`, `runOnce`, Schedule/Resume ni emBlue. Los bloqueos de audiencia, plantilla y enlace se mantienen. No se añade despacho ni reintento. La preparación de invitación futura deberá producir una sola relación por factura elegible y Campaign, conservar Campaign → Execution → Recipient → Attempt → ResponseCorrelation, y no procesar respuestas hasta acordar el enlace y el endpoint de submit.
## Sprint 3.1F - Límite con scheduler (2026-10-23)

El contrato de invitación y el guardado público no activan scheduler ni envíos. La emisión de token es un servicio interno para asociar a un Attempt y exige expiración explícita; ninguna tarea programada lo invoca en este cambio. Schedule/Resume y la elegibilidad real de audiencia mantienen sus bloqueos previos. v0.5 / DRAFT.
## Sprint 3.1F.1 - precondición de compatibilidad Survey (2026-10-24)

Schedule y Resume incluyen la elegibilidad de Survey de satisfacción como precondición: `version === 1` y `content.isQueja !== true`, además de publicación y disponibilidad vigentes. El incumplimiento mantiene la campaña bloqueada; no se agrega bypass ni se activa scheduler/Cron. No se ejecutaron pruebas de concurrencia con PostgreSQL en esta entrega; las reglas de ejecución permanecen sujetas a la validación aislada. v0.5 / DRAFT.
## Sprint 3.1G-A - límites del modo de simulación (2026-10-24)

`GET /survey-campaigns/:campaignId/execution-simulation` no crea Executions, no reclama leases, no avanza `nextExecutionAt`, no consume recovery y no es invocado por scheduler. Solo permite DRAFT y proveedores provisionales en no producción; retorna los blockers del preflight para dejar explícito que la audiencia provisional/plantilla no habilita Schedule ni Resume. No se agrega Cron ni cambio del calendario/recovery. v0.5 / DRAFT.


## Sprint 3.1G-B - simplificación de conexión Campaign (2026-10-25)

La simplificación del acceso PostgreSQL solo cambia la resolución interna de catálogos y audiencia. No altera precondiciones de publicación, audiencia BI aprobada, plantilla/enlace ni contactabilidad. El proveedor provisional no habilita Schedule, Resume, Cron ni envíos.

Para la validación independiente de rama se requieren solo Project ID, Branch ID, propietario esperado de la base y credencial de API Neon (`CAMPAIGN_PROVISIONAL_NEON_PROJECT_ID`, `CAMPAIGN_PROVISIONAL_NEON_BRANCH_ID`, `CAMPAIGN_PROVISIONAL_NEON_DATABASE_OWNER`, `CAMPAIGN_PROVISIONAL_NEON_API_KEY`). El endpoint se extrae del host de `DATABASE_URL`, y la base y el rol de esa misma URL; estos datos de identidad no seleccionan proveedor ni crean otra conexión. **Registro de revisión:** v0.5, 2026-10-25. Se registra la decisión de conexión única/esquemas separados y selección automática protegida. Estado formal `DRAFT` conservado.


## Sprint 3.1G-B.1 - auditoria de configuracion Campaign (2026-10-25)

Inspeccion local de nombres de variables, sin leer ni publicar valores: `pec-api/.env` y `.env.local` contienen `DATABASE_URL` y `ENV`. `AppModule` carga globalmente `.env.local`, `.env.preprod`, `.env.prod` y `.env`; el guard lee `process.env`. No se encontro `DIRECT_URL` ni una identidad Neon reutilizable en esos archivos. `PROJECT_ID_GCS` identifica GCP y `API_KEY_STAR` pertenece a otra integracion; no son sustitutos de identidad Neon. El inventario local no prueba variables inyectadas externamente al proceso desplegado.

En el checkout, `CampaignNeonTargetGuard` aun exige Project ID, Branch ID, propietario esperado y credencial API Neon. Ninguno aparece en los archivos locales. El error 503 se origina al faltar esa configuracion: el guard falla antes de llamar a la API de Neon y antes de leer el lote en `bi_integration`. Endpoint ID, base y rol se derivan del `DATABASE_URL`; no se requiere otra conexion ni un `DIRECT_URL`. No se modifico `DATABASE_URL`.

No se retiro la verificacion de rama: `ENV` distingue el entorno PEC, pero no identifica una rama Neon; el hostname solo permite derivar el endpoint. La verificacion API Project/Branch/Endpoint y la comprobacion SQL posterior (base, esquema, rol, propietario y primary) siguen siendo controles distintos. El mecanismo equivalente no puede configurarse con los datos que hoy existen en los archivos inspeccionados. Dato pendiente para una lectura segura: una fuente confiable, ya disponible para NestJS, que relacione la conexion actual con el Project ID y Branch ID de desarrollo y permita verificar esa relacion en Neon. Hasta resolverlo, la lectura funcional falla cerrada. Los SPECS permanecen v0.5 / DRAFT.
## Separación de lecturas y ejecución de campañas (2026-10-25)

La lectura de catálogos, preview o simulación desde el proveedor provisional no constituye autorización para Schedule, Resume, scheduler ni envíos. Estas operaciones permanecen sujetas a sus precondiciones funcionales independientes. Campaign accede a BI provisional mediante `DatabaseService` y `DATABASE_URL`; la API administrativa Neon no forma parte del contrato de lectura objetivo. La autorización confiable de destino se rige por ARCH/INTEG y no por la máquina de estados de campaña.

Schedule, Resume, ejecución automática y despacho siguen bloqueados mientras falten los contratos funcionales requeridos. Estado formal `DRAFT`; versión v0.5.

## Actualización funcional 2026-10-25 — Fuentes y correspondencia de segmentación

Fuentes implementadas: División, Departamento y Clasificación auxiliar se consultan desde `bi_integration.bi_segmentation_catalog`; Empresa, Formato y Local se consultan desde los modelos activos PEC `sspectenterprise`, `sspectformat` y `sspectestablishment`. Las relaciones PEC verificadas son Formato → Empresa mediante `enterpriseId` y Local → Formato mediante `formatId`. Las compras siguen en `bi_integration.bi_customer_purchases` y se consolidan por `(invoice_source, invoice_external_id)` antes de paginar.

El esquema PEC no contiene una columna de mapeo explícita a `company_external_id`, `format_external_id` o `store_external_id` de BI. La implementación solo acepta igualdad textual exacta entre IDs; no compara por nombre/código ni similitud. Si falta igualdad exacta, preview y operaciones dependientes deben bloquearse e informar la correspondencia faltante. Este estado no declara validado el mapeo BI.

`GET /survey-campaigns/:campaignId/audience-preview?page=N` devuelve conteos de clientes con identificador, facturas elegibles/contactables, registros excluidos por correo ausente/inválido y filas consolidadas. La página contiene etiquetas generadas para cliente/factura y fecha, sin correo, ID de cliente ni identificador real de factura. Preview es de solo lectura. Mantener el estado formal DRAFT y versión 0.5.

Los datos BI persistidos y el seed ya ejecutado no se modificaron. El reemplazo por ejemplos sintéticos representativos (taxonomía general de abarrotes/productos y clientes ficticios) requiere una operación de carga autorizada; no ejecutar ni modificar datos en esta entrega. OPEN: confirmar que los IDs externos BI coinciden con las PK PEC o entregar un mapeo autorizado, además de reglas de contactabilidad/exclusión.
