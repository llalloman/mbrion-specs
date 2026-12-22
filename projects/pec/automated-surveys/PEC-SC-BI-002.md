# PEC-SC-BI-002 — Integración BI y audiencia por campaña

**Estado: DRAFT. Actualización técnica: 2026-12-21.** Implementado en la rama de desarrollo; no acredita validación ni despliegue en producción.

Este documento establece las decisiones vigentes de fuentes, persistencia y reutilización de audiencia. Sustituye las descripciones históricas de la réplica sintética como fuente activa, las seis tablas de filtros, sus vistas de compatibilidad y la recarga de BigQuery por cada fecha de ejecución.

## 1. Fuentes y correspondencias

| Información | Fuente actual |
|---|---|
| Departamento | Servicio comercial CF, POST, `level: 2` |
| Clasificación | Mismo servicio, `level: 3`, por departamento seleccionado |
| Subclasificación | BigQuery, por fechas de compra, departamento y clasificación |
| Empresa, Formato y Local | Catálogos activos existentes de PEC |
| Compras y datos de contacto | `lafavorita-182519.EDWH_REP.MQT_VENTA_AFILIADO_MES` |
| Vista previa y candidatos de envío | Audiencia publicada en PostgreSQL |

El servicio comercial es `BASE_API_URL` + `/maxArtDifWs/preDifArtLocMas/obtenerEstructuraComercial`. Usa `codeCompany`, `level` y, para clasificación, `codeClassificationParent`. El padre se envía con el formato de cuatro dígitos requerido por el servicio. Las clasificaciones se solicitan por departamento para evitar traer el catálogo completo. El proveedor mantiene caché comercial durante cinco minutos.

Las relaciones del lugar de compra son Empresa → Formato → Local. Prevalece el nivel más específico seleccionado: locales mediante `sspectestablishment.code` contra `COD_REF`; formatos mediante sus nombres contra `FORMATO`; empresas mediante los nombres de todos sus formatos activos. Los IDs PEC de empresa y formato no se comparan como códigos numéricos con la vista. Varias opciones del mismo nivel se combinan con OR; los criterios de producto, lugar y fechas se combinan con AND.

Se conserva el nombre de origen `COD_DEPARTAMENTE`. Los códigos pueden contener ceros iniciales y `COD_DIVISION` puede llegar con código y descripción; el adaptador normaliza los valores para compararlos con la jerarquía guardada. No se infiere particionamiento, costo o vigencia real de la fuente desde sus nombres.

## 2. Configuración y filtros guardados

Guardar exige nombre, encuesta válida, rango completo de compra, Departamento, Clasificación y programación completa. Subclasificación, Empresa, Formato y Local son opcionales. Crear conserva DRAFT: guardar no programa ni envía.

La tabla `sspectcampaignfilter` guarda las selecciones múltiples, nombres y padres. Los grupos internos históricos corresponden a:

| Grupo interno | Campo visible |
|---|---|
| `divisions` | Departamento |
| `departments` | Clasificación |
| `auxiliaryClassifications` | Subclasificación |
| `companies`, `formats`, `stores` | Empresa, Formato, Local |

Las PK y FK internas son INTEGER; las PK son autoincrementales. `external_id` y `parent_external_id` son texto porque representan códigos externos, no PK de campaña. Ejemplo: `DEP:4:42:CLS:4245` conserva la jerarquía de la selección. No convertir facturas, códigos compuestos ni códigos con ceros significativos a enteros indiscriminadamente.

**Decisión vigente:** conservar los códigos jerárquicos. Mover los filtros a JSONB dentro de `sspectcampaign` fue una alternativa discutida; no está implementada ni sustituye la tabla actual.

## 3. Preparación y reutilización de audiencia

1. Al crear una campaña se guarda su configuración y se encola una carga en la misma transacción PostgreSQL.
2. El worker consulta BigQuery, carga las compras en PostgreSQL y publica la carga como READY solo al completarla. No mantiene una transacción PostgreSQL abierta mientras espera la consulta externa.
3. Abrir el detalle, paginar, actualizar la vista previa y preparar el envío consultan la carga local. Una audiencia válida con cero filas también es READY.
4. Cambiar y guardar fechas de compra, Departamento, Clasificación, Subclasificación, Empresa, Formato o Local elimina la carga anterior de esa campaña y sus líneas por cascada, y encola su reemplazo. Mientras está pendiente o fallida no se utiliza una audiencia anterior.
5. Cambiar otros datos conserva la audiencia; no dispara una nueva extracción de compras.
6. La frecuencia de envío no exige una audiencia con una nueva fecha de extracción. El scheduler reutiliza READY y no inicia recargas por antigüedad ni por un simple cambio de versión de campaña.
7. Si falta audiencia o su carga falló, existe reintento explícito. Una audiencia READY/PENDING/LOADING no vuelve a encolarse al solicitar recarga.

El rango de compra es fijo e inclusivo. El envío aplica elegibilidad temporal y excluye compras ya invitadas en la campaña. La restricción de deduplicación es campaña + origen + factura; un mismo cliente puede tener distintas compras elegibles y participar en otras campañas.

**Limitación que debe conocer negocio:** una carga fija no incorpora automáticamente ventas tardías, correcciones ni compras futuras que no existían al extraerla. No prometer actualización continua desde BI. Si se necesita esa capacidad, requiere una decisión adicional; actualmente la actualización depende de cambiar la segmentación o reintentar una carga ausente/fallida.

## 4. Persistencia y ciclo de vida

Todas las tablas activas del módulo están en `public`:

| Tabla | Función |
|---|---|
| `sspectcampaign` | Configuración, encuesta, calendario y estado |
| `sspectcampaignfilter` | Selecciones de segmentación |
| `sspectcampaignaudiencesnapshot` | Control de carga, versión, estado, conteos, fechas y error |
| `sspectcampaignaudienceline` | Compras y contactos de la carga temporal |
| `sspectcampaignexecution` | Ejecuciones manuales/programadas y resultados |
| `sspectcampaignrecipient` | Invitaciones únicas por campaña y compra |
| `sspectcampaignrecipientattempt` | Intentos, resultado del proveedor y reintentos |
| `sspectresponsecorrelation` | Enlace individual, consumo y vínculo con el resultado PEC |

La carga usa estados PENDING, LOADING, READY y FAILED; puede haber estados internos de descarte durante concurrencia. No se envía sobre una carga incompleta. `snapshotId` se transporta como cadena decimal opaca aunque la PK y `snapshot_id` sean INTEGER.

Cancelar solicita limpieza de audiencia al terminar la cancelación. Las campañas COMPLETED/CANCELLED se limpian en el siguiente ciclo del worker (cada 60 segundos), si no tienen ejecuciones PENDING/PROCESSING. Se eliminan las cabeceras temporales y sus líneas por cascada. No se conservan siete días por la regla anterior. Una falla del worker puede retrasar esta limpieza; el ciclo permite reintentar.

Las invitaciones, intentos y correlaciones de respuesta se conservan para reportes. Eliminar staging no borra los resultados de encuesta ni el historial de envío. La finalización del envío no equivale a una respuesta ni demuestra entrega al buzón.

## 5. API y pantalla

| Operación | Comportamiento |
|---|---|
| `GET /survey-campaigns/:campaignId/audience-load` | Lee el estado de la carga local |
| `GET /survey-campaigns/:campaignId/audience-preview` | Lee y pagina la audiencia PostgreSQL |
| `POST /survey-campaigns/:campaignId/audience-reload` | Reintenta carga ausente/fallida; devuelve `queued: false` si ya existe READY/PENDING/LOADING |
| Guardar creación/cambio de segmentación | Encola extracción asíncrona para la configuración guardada |
| Enviar | Lee candidatos PostgreSQL y valida las precondiciones existentes |

Con READY, la acción visible es **Actualizar vista previa** y consulta PostgreSQL. **Reintentar carga** corresponde a la recuperación de una carga fallida o ausente. Los errores visibles se expresan en términos de destinatarios y compras; no requieren explicar BigQuery ni límites técnicos al usuario final.

Consultar el catálogo de subclasificaciones es una operación distinta de refrescar la audiencia: ese catálogo todavía se obtiene de BigQuery con sus filtros y controles de costo.

## 6. Credenciales y costos

La cuenta de servicio se construye en memoria con `GCP_BIGQUERY_PROJECT_ID`, `GCP_BIGQUERY_PRIVATE_KEY_ID`, `GCP_BIGQUERY_PRIVATE_KEY`, `GCP_BIGQUERY_CLIENT_EMAIL`, `GCP_BIGQUERY_CLIENT_ID`, `GCP_BIGQUERY_AUTH_URI`, `GCP_BIGQUERY_TOKEN_URI`, `GCP_BIGQUERY_AUTH_PROVIDER_X509_CERT_URL`, `GCP_BIGQUERY_CLIENT_X509_CERT_URL` y `GCP_BIGQUERY_UNIVERSE_DOMAIN`. No se guarda el JSON de credenciales en Git. La clave acepta saltos reales o `\n`. El tipo es `service_account`.

`GCP_BIGQUERY_JOB_PROJECT_ID` permite separar proyecto de credencial y proyecto del job; por defecto se usa el de la credencial. Se mantienen límites configurables mediante `GCP_BIGQUERY_MAX_BYTES_BILLED`, `GCP_BIGQUERY_MAX_ROWS` y ubicación opcional `GCP_BIGQUERY_LOCATION`. Se estima con dry run, se parametrizan filtros y se proyectan las columnas requeridas. LIMIT no garantiza menor lectura. Verificar permisos, partición, clustering, volumen y facturación real en el entorno autorizado. No registrar claves ni datos personales en logs.

## 7. Evidencia y despliegue

- Revisado en código: proveedores comercial/BigQuery, persistencia unificada, lector de staging y contratos anteriores.
- Verificado en desarrollo: transición inicial de 676 filtros de 14 campañas; después se retiraron las seis vistas de compatibilidad, preservando los datos en ese momento.
- Operación posterior autorizada: reinicio de las ocho tablas e identidades y eliminación de `bi_integration.mqt_venta_afiliado_mes`. Se comprobó que las tablas quedaron vacías y que las encuestas/resultados generales se conservaron. Esto describe un evento histórico: no afirma que sigan vacías después de nuevas pruebas.
- Verificación local: compilaciones API/UI y pruebas de guardado, mapeo de filtros, ciclo de vida, scheduler y staging. Se añadieron casos de reutilización READY, no recarga por scheduler, sustitución y limpieza sin retención por días.
- Pendiente: validación funcional de extremo a extremo del último cambio en pantalla, revisión del despliegue SQL/productivo, costos reales y operación bajo carga. Un build o una prueba unitaria no demuestra envío real ni entrega.

Los SQL son manuales en `pec-api/prisma/manual-sql/`: `campaign_unified_filters.sql` es la transición histórica desde las seis tablas; `campaign_remove_filter_views.sql` completa su retiro. `campaign_reset_development.sql` es destructivo y solo corresponde al reinicio de desarrollo autorizado; **no es un paso de instalación productiva**. Las tablas generales de encuestas, resultados, usuarios, empresas, formatos y locales ya existen en PEC.

No ejecutar migraciones, reseteos, envíos reales ni habilitar automatización como parte de actualizar estos documentos.
