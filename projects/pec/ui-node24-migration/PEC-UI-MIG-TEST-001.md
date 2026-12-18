# PEC-UI-MIG-TEST-001 — Estrategia de pruebas

| Campo | Valor |
|---|---|
| ID | PEC-UI-MIG-TEST-001 |
| Estado | DRAFT |
| Versión | 1.1 |
| Fecha | 2026-12-12 |
| Referencia funcional | [PEC-UI-MIG-FOUND-001](PEC-UI-MIG-FOUND-001.md) |

## 1. Objetivo y límites

Demostrar que `pec-ui` utiliza Angular 22, se instala, compila y prueba con Node 24.22.1, y conserva los flujos principales. La verificación funcional busca detectar regresiones de la migración; no agrega nuevas capacidades. Los resultados locales y los pendientes se registran abajo.

Las pruebas con escritura usarán un entorno aislado y autorizado y datos sintéticos. Las simulaciones de Campaign no enviarán comunicaciones ni alterarán datos reales.

## 2. Matriz de verificación

| ID | Escenario | Evidencia mínima | Cubre |
|---|---|---|---|
| T-01 | Registrar línea base de versiones, instalación, builds y pruebas antes de actualizar | Comandos, versiones, salida resumida y fallos preexistentes | CA-01, CA-04 |
| T-02 | Instalar desde cero con Node 24.22.1 y lockfile decidido | Versión Node/pnpm o npm, instalación reproducible, sin pares ignorados | CA-01 |
| T-03 | Comprobar versiones resueltas y pares Angular/TypeScript/RxJS | Árbol instalado y tabla de compatibilidad | CA-02 |
| T-04 | Construir `development`, `pre` y `production` | Resultado por configuración y ruta real de salida | CA-03 |
| T-05 | Ejecutar pruebas unitarias aplicables, especialmente guardas, interceptores, formularios y encuestas | Resultado de Jest; fallos nuevos separados de los preexistentes | CA-04 |
| T-06 | Construir y servir la imagen efectiva de UI; abrir una ruta profunda y recargarla | Build de imagen, respuesta HTTP y comprobación en navegador | CA-03, CA-07 |
| T-07 | Autenticación Keycloak: iniciar/cerrar sesión, expiración, renovación y rutas protegidas con roles de prueba | Evidencia funcional sin tokens ni datos personales | CA-05 |
| T-08 | SurveyJS: listar, abrir, editar o responder en un entorno aislado según permisos | Resultado funcional y errores de consola sanitizados | CA-06 |
| T-09 | Campaign: crear/recuperar borrador, seleccionar encuesta, segmentar, previsualizar audiencia y simular sin envío | Resultado funcional sin correo real ni escritura en datos productivos | CA-06 |
| T-10 | Navegación, administración, formularios, fechas, gráficos, archivos y PDF representativos | Lista de pantallas y acciones probadas; capturas sin datos reales | CA-06 |
| T-11 | Construcción en la tubería CI efectiva con Node 24.22.1 | Identificador y salida de ejecución CI; versión Node observada | CA-07 |
| T-12 | Revisión final de diff y regresiones conocidas | Matriz CA → evidencia → estado, limitaciones y reversión | CA-08 |

## 3. Puertas por salto mayor

Para cada transición 17→18, 18→19, 19→20, 20→21 y 21→22: registrar versiones resueltas, migraciones aplicadas, instalación, compilación y pruebas unitarias relevantes. Un salto no se considera validado si solo cambia `package.json` o si la instalación depende de ignorar conflictos de pares. La prueba funcional completa y CI se ejecutan sobre el objetivo final, con comprobaciones adicionales donde una etapa cambie una integración crítica.

## 4. Registro de resultados

| ID | Estado | Evidencia / observación |
|---|---|---|
| T-01 | Parcial | Build `production` de Angular 17 con Node 20.19.5 pasó en una salida independiente. La suite Jest ya mostró fallos (`rootElement.setAttribute`, jsdom/SweetAlert2, entre otros), pero se interrumpió antes de un conteo final. |
| T-02 | Pasó local | Node 24.22.1 + Corepack/pnpm 9.13.2: `pnpm install --frozen-lockfile` pasó en un directorio limpio con solo `package.json` y `pnpm-lock.yaml` (1m 41.5s). También pasó sobre el árbol de trabajo. No se usaron `--force` ni `--legacy-peer-deps`; pnpm avisó de dos pares transitivos de `@emnapi` en una dependencia de build. |
| T-03 | Pasó local | `ng version` reportó Angular 22.3.3, CLI 22.3.1, Node 24.22.1, TypeScript 6.0.3 y RxJS 7.8.0. |
| T-04 | Pasó local | Builds `production`, `pre` y `development` con Node 24.22.1 finalizaron y generaron `index.html` en las salidas configuradas. Hay avisos de CommonJS y dos hojas de estilo no localizadas que también aparecían en la línea base; revisar visualmente sus efectos. |
| T-05 | Parcial | Interceptor Keycloak: 6/6 pasó en Angular 18, 19, 20, 21 y 22. Suite completa Angular 22: inicialmente 65/145 archivos y 1151/1332 pruebas pasaron; tras migrar 41 imports de `async`, 95/145 archivos y 1441/1676 pruebas pasaron. Persisten fallos de fixtures, mocks y expectativas; la comparación exacta con Angular 17 está pendiente. |
| T-06 | Pendiente | No se construyó ni sirvió una imagen; el daemon Docker local no está disponible. |
| T-07 | Bloqueado en navegador | Se reprodujo `Cannot read properties of undefined (reading 'resourceAccess')` durante `KeycloakAuthGuard.canActivate`: `KeycloakService.getUserRoles()` se ejecutó sin instancia inicializada. Un diagnóstico temporal en navegador indicó `initializerStarted: false` al ejecutar el guard, incluso con `APP_INITIALIZER` registrado en el bundle servido. Se eliminó la dependencia de ese inicializador: `main.ts` espera `KeycloakService.init()` antes de `bootstrapModule` y `AppModule` proporciona esa misma instancia; se conserva `KeycloakAngularModule` y el flujo `login-required`. El build `development` con Node 24.22.1 pasó. Falta repetir el login real; las pruebas del interceptor usan mocks y no acreditan el arranque de Keycloak. |
| T-08 | En revisión | Al editar una encuesta persistieron `NG0200` de `PopupService`, `Object.hasOwn` sobre valor indefinido y `nativeElement` indefinido pese a cargar el JSON antes de publicar el modelo. Se reprodujo `Object.hasOwn` con el componente real de `survey-creator-angular` 2.3.6 en Jest: `PopupService` inyectaba `ComponentFactoryResolver`, ausente en Angular 22. Las seis librerías SurveyJS se alinearon en la versión oficial 2.5.46, cuyo `PopupService` ya no usa esa dependencia. Una prueba de integración con una encuesta existente ahora monta el creador real; pasaron 49/49 pruebas del creador e integración, 39/39 del reporte y el build `development` con Node 24.22.1. Falta repetir la edición real en navegador tras reiniciar el UI; el error `nativeElement` no se atribuye todavía con certeza a la misma causa. |
| T-09 | Pendiente | No hay prueba de navegador de Campaign en ambiente aislado. |
| T-10 | Parcial con revisión de usuario | Tras corregir el orden de arranque de Keycloak, la selección llegó a `api/common/navigation`, pero Angular recibió HTTP 200 con HTML del dev server y falló al parsear JSON. Esa ruta pertenece a `NavigationMockApi`. `FuseMockApiModule.forRoot` registraba sus servicios mediante `APP_INITIALIZER`; se sustituyó el registro síncrono por `provideEnvironmentInitializer`. El usuario reportó pérdida general de colores y que al pulsar la flecha de paginación los registros no cambiaban en varios módulos. El Sass reconstruía el tema M2 y descartaba metadatos internos requeridos por Material 22: el CSS migrado carecía de variables de color de paginador y botones que sí estaban en la línea base. Se conservó el mapa de tema y se restituyeron el fondo y texto del diseño PEC; el build `development` con Node 24.22.1 pasó y el CSS volvió a generar variables de paginadores y botones con la paleta rosa. La prueba de Pilares pasó 9/9 con Node 24.22.1. En la revisión posterior el usuario indicó que Pilares y los demás módulos paginan y confirmó que Resumen de encuestas y una pantalla de Administración volvieron a mostrar los colores anteriores. El fallo inicial de paginación no quedó reproducido ni atribuido a una causa concreta; no se cambió su lógica. Faltan otras pantallas representativas y evidencia explícita de la respuesta JSON de navegación para cerrar T-10. |
| T-11 | Pendiente | No se ejecutó Jenkins; solo se verificó la configuración estática. |
| T-12 | En curso | Diff revisado por errores de whitespace (`git diff --check` pasa); falta revisar regresiones funcionales y completar la matriz de aceptación. |

Para cerrar cada criterio se adjuntará el comando o procedimiento, entorno, versión observada, resultado y enlace al artefacto de evidencia. Un build local no equivale a CI, navegador o despliegue comprobado.

## 5. Preguntas abiertas

- Confirmar la tubería CI activa y los ambientes disponibles para T-06 a T-11.
- Definir usuarios/roles de prueba y datos sintéticos para autenticación, SurveyJS y Campaign.
- Definir el conjunto representativo de rutas y pantallas después del inventario de módulos del UI.

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-12 | Matriz de validación inicial. |
| 0.2 | 2026-12-12 | Primer resultado de línea base registrado. |
| 0.3 | 2026-12-12 | Evidencia local Angular 22 y límites de validación. |
| 0.4 | 2026-12-12 | Instalación limpia con lockfile y prueba final del interceptor registradas. |
| 0.5 | 2026-12-12 | Fallo de inicialización Keycloak reportado en navegador y corrección pendiente de comprobación funcional. |
| 0.6 | 2026-12-12 | Reproducción del fallo, descarte del primer intento y configuración de NgModule de la documentación oficial. |
| 0.7 | 2026-12-12 | Diagnóstico de inicializador no iniciado y arranque explícito de Keycloak antes del router. |
| 0.8 | 2026-12-12 | Error de navegación simulada y corrección de registro de manejadores Fuse. |
| 0.9 | 2026-12-12 | Error al editar encuestas y prueba de publicación del modelo después de cargar JSON. |
| 1.0 | 2026-12-12 | Regresión de temas Material 22, corrección Sass y paginación pendiente de prueba funcional. |
| 1.1 | 2026-12-12 | Reproducción de NG0200 en SurveyJS 2.3.6, actualización alineada a 2.5.46 y prueba de montaje real. |
