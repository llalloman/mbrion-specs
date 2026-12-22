# PEC-SC-BI-002 — Integración BI y audiencia por campaña

**Estado:** DRAFT · Diseño funcional y técnico pendiente de implementación y validación.

Este documento registra las decisiones recientes sobre la fuente de compras y la audiencia temporal. Prevalece sobre los planteamientos históricos que exigen consultar toda la audiencia sin persistirla o describen la réplica sintética como fuente definitiva. Las reglas de seguridad, autorización e historial siguen aplicando. No acredita que exista una integración productiva.

## 1. Objetivo y fuentes

PEC debe obtener las compras elegibles desde la vista materializada `lafavorita-182519.EDWH_REP.MQT_VENTA_AFILIADO_MES` en BigQuery y mantener una copia temporal asociada a cada campaña en PostgreSQL, esquema `public`. La vista previa, sus páginas y el procesamiento del envío consultan la carga local, sin ejecutar consultas a BigQuery al abrir el detalle ni al pulsar el botón que refresca la vista local.

| Dato | Fuente prevista | Condición pendiente |
|---|---|---|
| Departamento y Clasificación | Servicio CF `BASE_API_URL` + `/maxArtDifWs/preDifArtLocMas/obtenerEstructuraComercial` | Confirmar método, autenticación, parámetros, respuesta, vigencia y correspondencia exacta de códigos y jerarquía con BI. |
| Subclasificación | Vista materializada, por rango de compras y clasificación | Definir cómo presentar opciones antes de la primera carga y actualizar el catálogo al cambiar fechas o clasificación; no depender circularmente de una selección todavía inexistente. |
| Empresa, Formato y Local | Catálogos PEC existentes | Validar que `COD_REF` identifica un local PEC único y permite resolver formato y empresa, incluidos códigos sin correspondencia. |
| Compras y clientes | Vista materializada | Verificar esquema y definición actuales, granularidad, fechas, claves y datos de contacto autorizados. |

**Decisión vigente de lugar de compra (2026-12-21):** las selecciones forman una jerarquía Empresa → Formato → Local. Si se eligen locales, la consulta usa sus `sspectestablishment.code` contra `COD_REF`; si no hay locales pero sí formatos, usa los nombres de esos formatos PEC contra `FORMATO`; si solo hay empresas, resuelve todos sus formatos activos mediante `sspectformat.enterpriseId` y usa sus nombres contra `FORMATO`. Las selecciones de niveles superiores validan la pertenencia de las opciones inferiores. Se combinan varias opciones del mismo nivel, sin ampliar el alcance fuera de la selección más específica. Los códigos PEC de empresa y formato no se comparan directamente con la vista. Los filtros se parametrizan y se aplican junto al rango de compra y la jerarquía de producto. Una carga publicada con cero filas puede reconsultarse explícitamente desde el detalle, sin enviar correos.

El servicio comercial se consulta con `POST`. Para departamentos usa `level: 2`; para clasificaciones usa `level: 3` y `codeClassificationParent` con el código de cuatro dígitos del departamento. La respuesta incluye `codigoEstructura`, `codigoClasificacionPadre`, `descripcionClasificacion`, `nivelClasificacion` y `estadoClasificacion`. El ejemplo de departamentos entregado contiene 78 entradas; el archivo de clasificaciones recibido está truncado, por lo que solo permite comprobar la estructura de sus primeras entradas. La carga del catálogo de clasificaciones debe hacerse por departamento seleccionado para evitar una respuesta masiva. Debe verificarse la correspondencia de `codeCompany` y de estos códigos con `COD_DEPARTAMENTE` y `COD_CLASIFICACION` de BigQuery antes de activar el proveedor.

`BASE_API_URL` sustituye la parte del URL anterior al segmento `/maxArtDifWs`; la credencial y configuración GCP permanecen en el servidor o gestor de secretos del entorno. No registrar secretos, URL de sesión, correos o identificadores personales en logs ni enviarlos al navegador fuera de los datos autorizados para la vista de audiencia.

La cuenta de servicio de Campaign se construye en memoria con las variables `GCP_BIGQUERY_PROJECT_ID`, `GCP_BIGQUERY_PRIVATE_KEY_ID`, `GCP_BIGQUERY_PRIVATE_KEY` (PEM con saltos reales o `\n`), `GCP_BIGQUERY_CLIENT_EMAIL`, `GCP_BIGQUERY_CLIENT_ID`, `GCP_BIGQUERY_AUTH_URI`, `GCP_BIGQUERY_TOKEN_URI`, `GCP_BIGQUERY_AUTH_PROVIDER_X509_CERT_URL`, `GCP_BIGQUERY_CLIENT_X509_CERT_URL` y `GCP_BIGQUERY_UNIVERSE_DOMAIN`. El campo `type` es `service_account`. `GCP_BIGQUERY_JOB_PROJECT_ID` permite usar un proyecto distinto para ejecutar y facturar consultas; si falta, se usa el proyecto de la cuenta. Estas variables son independientes de las credenciales `*_GCS` existentes. No se guarda un JSON de credenciales en el repositorio ni se exponen estas variables en la UI. La configuración está preparada en el API; el cliente BigQuery y la carga por campaña siguen pendientes.

La lectura aislada de BigQuery también exige `GCP_BIGQUERY_MAX_BYTES_BILLED` y `GCP_BIGQUERY_MAX_ROWS`, ambos enteros positivos; `GCP_BIGQUERY_LOCATION` es opcional según la ubicación del conjunto de datos. Ejecuta un `dry run` antes del job, usa parámetros para las fechas y solo proyecta columnas necesarias. Esta lectura aún no está enlazada al proveedor Campaign ni a la interfaz.

## 2. Configuración y lectura de audiencia

- El borrador requiere nombre, encuesta válida, rango completo de compra, Departamento, Clasificación y calendario completo. Subclasificación, Empresa, Formato y Local son opcionales. Guardar no programa ni envía.
- El rango de compra es fijo e inclusivo para una campaña, también para campañas recurrentes. Se conserva el desfase existente al editar campañas antiguas; para nuevas campañas el valor por defecto es cero.
- Las fechas de compra pueden ser futuras. El límite superior del rango no supera la fecha de envío único o la fecha de fin de la programación recurrente. Cada ejecución solo considera compras elegibles hasta su fecha de evaluación; la incorporación de compras futuras depende de actualizar la carga desde BI.
- Después de guardar, PEC prepara una carga de audiencia desde BigQuery para los filtros guardados. La carga es asíncrona respecto de la respuesta de guardado y muestra estado de carga, fecha de actualización, resultado vacío o fallo con opción de reintento. La campaña guardada no se pierde si falla BigQuery.
- Cambiar y guardar fechas o filtros que afecten a la audiencia solicita una nueva carga; guardar cambios que no la afecten debe poder reutilizar la carga vigente. El botón de actualizar en pantalla vuelve a leer el resultado local. Una actualización explícita desde BI, si se ofrece, debe identificarse como tal.
- La vista previa incluye conteos y un extracto limitado con datos protegidos. La ausencia de carga vigente o una carga correspondiente a otra configuración bloquea el envío; no se muestra una carga anterior como si correspondiera a la configuración nueva.
- Una factura es elegible cuando alguna de sus líneas cumple los filtros aplicables: OR dentro de un mismo filtro y AND entre filtros. Consolidar líneas por identidad estable de factura; una invitación por campaña y factura. El mismo cliente puede recibir campañas distintas y tener varias facturas elegibles. Excluir registros sin contacto válido según reglas vigentes y respetar consentimiento y exclusiones de origen.

## 3. Versiones, concurrencia y limpieza

- Cada carga debe identificar campaña, versión de configuración y versión de datos, fecha de corte, filtros, estado, tiempos y conteos; debe poder representar una carga válida vacía.
- La cabecera `public.sspectcampaignaudiencesnapshot` y las líneas `public.sspectcampaignaudienceline` usan claves primarias `INTEGER` autoincrementales, homologadas con Campaign; `snapshot_id` es una clave foránea `INTEGER`. El contrato externo conserva `snapshotId` como cadena decimal opaca para las confirmaciones y los cursores. La conversión de cargas UUID existentes debe preservar las líneas y requiere coordinar el cambio de esquema con el reinicio del API.
- Publicar solo cargas completas y validadas. La carga anterior se reemplaza lógicamente mediante publicación atómica; una carga fallida o parcial no se hace visible. No mantener abierta una transacción PostgreSQL mientras se espera BigQuery o se envían correos.
- El envío manual confirma fuente, versión de audiencia, fecha de evaluación y total; el backend los comprueba antes de enviar. Cada ejecución conserva la versión que utiliza durante todas sus páginas. Cargas simultáneas y guardados posteriores no deben sobrescribir una versión vigente de otra configuración ni alterar una ejecución activa.
- Al finalizar o cancelar la campaña, eliminar la audiencia temporal cuando ya no haya ejecuciones, recuperaciones o reintentos que la necesiten. La limpieza debe ser reintentable y no interferir con envíos. La cancelación actualmente disponible está limitada al borrador; no ampliar transiciones sin decisión adicional.
- Conservar Campaign, Execution, Recipient, intentos, invitaciones, respuestas y lo necesario para reportes y deduplicación. Finalizar los envíos no invalida por sí solo una invitación ni impide responder dentro de la vigencia de la encuesta. Definir retención y acceso para datos personales con los responsables correspondientes.
- Envío manual: desde borrador la campaña sigue en borrador; en programada o activa conserva su calendario mientras exista próxima ejecución. La confirmación informa la próxima fecha y la omisión de compras procesadas. Si no queda próxima ejecución, se aplica la regla existente de finalización cuando no quedan trabajos pendientes.

## 4. Campañas recurrentes y vigencia de datos

La segmentación y el rango de compra permanecen fijos; pueden aparecer compras tardías o correcciones dentro de ese rango. **Propuesta pendiente de decisión:** actualizar la carga desde BI antes de cada ejecución programada, con límites de costo, y no enviar si no se puede garantizar la vigencia requerida. Definir política de antigüedad admisible, reintentos y qué hacer ante una carga fallida; no reutilizar silenciosamente datos antiguos. La actualización periódica de la pantalla consulta solo PostgreSQL.

## 5. Costos y operación

- Medir las consultas representativas con `dry run` y registrar bytes estimados y facturados, frecuencia, latencia y proyecto de facturación. Establecer `maximumBytesBilled` y límites operativos; no asumir que `LIMIT` reduce bytes leídos.
- Verificar partición, clustering, política de refresco y uso efectivo de la vista materializada. La poda por fecha y el costo real dependen de su configuración y del acceso a tablas base. Seleccionar columnas necesarias y usar parámetros de consulta.
- Evitar consultas repetidas por página, refresco visual o por destinatario; reutilizar la carga publicada. Considerar concurrencia, volumen de datos duplicados entre campañas, índices y tamaño de lotes para no saturar PostgreSQL ni su pool.
- El servicio comercial puede usar caché con vencimiento y tratamiento explícito de errores; TTL, comportamiento ante datos vencidos y sincronización son decisiones pendientes.
- Confirmar `bigquery.jobs.create`, lectura efectiva de la vista y dependencias, proyecto facturable y forma de autenticación; no almacenar claves en Git. La cuota, políticas de costos y despliegue deben validarse en el entorno autorizado.

## 6. Contratos y verificaciones previas

1. Obtener método, body y ejemplo de respuesta del servicio comercial; comprobar relación y códigos para Departamento y Clasificación, incluidos ceros iniciales y repetición entre padres.
2. Leer metadatos y definición vigentes de la vista. Confirmar que `FECHA` es día real de venta y no mes truncado; verificar el encabezado que incluye `NUMERODOCUMENTO`, `COD_REF`, jerarquía y correo. Confirmar unicidad y tipo de factura, relación local/formato/empresa, consentimiento, estados, datos tardíos y correcciones.
3. Medir `dry run` y costos de rangos y filtros reales representativos; acordar límites y frecuencia. No inferir particionamiento desde el nombre de una columna.
4. Diseñar tablas/índices y ciclo de carga con manejo de vacíos, errores, publicación atómica, concurrencia, limpieza y versiones; revisar la réplica sintética existente antes de decidir si se adapta o se migra. No ejecutar DDL ni modificar datos sin autorización explícita.
5. Probar sin enviar correos: creación y edición, carga vacía/fallida, sustitución, concurrencia, audiencia paginada, factura con varias líneas, exclusiones, histórico de campañas, finalización y limpieza. Probar reportes y respuestas posteriores a la limpieza; pruebas de envío solo con autorización y destinatarios controlados.

## 7. Estado actual y alcance

En el código revisado, `CampaignRawBiTestProvider` usa `bi_integration.mqt_venta_afiliado_mes` con cinco facturas sintéticas, con controles de destino de prueba; no es una conexión a BigQuery. No se encontró integración con el servicio comercial indicado ni cliente BigQuery para Campaign. Las nuevas cargas por campaña en `public`, el refresco, la limpieza y sus indicadores son requisitos de diseño, no funciones implementadas.
