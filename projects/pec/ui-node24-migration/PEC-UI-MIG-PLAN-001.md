# PEC-UI-MIG-PLAN-001 — Plan y registro de ejecución

| Campo | Valor |
|---|---|
| ID | PEC-UI-MIG-PLAN-001 |
| Estado | DRAFT / EN EJECUCIÓN |
| Versión | 1.0 |
| Fecha | 2026-12-12 |
| Alcance | [PEC-UI-MIG-FOUND-001](PEC-UI-MIG-FOUND-001.md) |
| Arquitectura | [PEC-UI-MIG-ARCH-001](PEC-UI-MIG-ARCH-001.md) |
| Validación | [PEC-UI-MIG-TEST-001](PEC-UI-MIG-TEST-001.md) |

## 1. Resultado requerido

`pec-ui` en Angular 22 y Node 24.22.1, con build, pruebas y flujos principales verificados. Los saltos intermedios son etapas técnicas de la misma migración.

## 2. Etapas

| Etapa | Angular | Node para la etapa | Salida necesaria | Estado |
|---|---|---|---|---|
| E-00 | 17.3 | 20.19.5 | Línea base de build, pruebas, lockfile y dependencias | Parcial: build pasó; Jest ya fallaba y se interrumpió sin conteo final |
| E-01 | 18 | 20.19.5 | Migraciones CLI/core/Material, instalación, build y pruebas relevantes | Completada: build y 6 pruebas de interceptor pasaron |
| E-02 | 19 | 20.19.5 | Migraciones, instalación, build y pruebas relevantes | Completada: build y 6 pruebas de interceptor pasaron |
| E-03 | 20 | 20.19.5 | Migraciones, instalación, build y pruebas relevantes | Completada: build y 6 pruebas de interceptor pasaron |
| E-04 | 21 | 24.22.1 | Migraciones, instalación, build y pruebas relevantes | Completada: build y 6 pruebas de interceptor pasaron |
| E-05 | 22 | 24.22.1 | Angular y TypeScript compatibles, instalación y builds | Completada para build local: instalación limpia con pnpm 9.13.2, CLI 22.3.1, Angular/Material 22.3.3, TypeScript 6.0.3; tres builds y 6 pruebas del interceptor pasan |
| E-06 | 22 | 24.22.1 | Docker/CI, regresión funcional y matriz de aceptación | En curso; faltan navegador, Docker/CI y resolver/establecer línea base de Jest |

Se actualizó una versión mayor de Angular a la siguiente, sin `--force` ni `--legacy-peer-deps`. Una etapa local completada no acredita navegador, imagen Docker o CI. Se restauraron las tres carpetas `dist-campaign-*` a sus rutas y el directorio `dist` preexistente tras detectar que las migraciones de Material recorrieron artefactos generados. Los Campaign SPECS no se modificaron.

## 3. Línea base observada

- Checkout: `pec-ui` Angular 17.3.12, CLI 17.3.14, Material/CDK 17.3.10 y `pnpm-lock.yaml` 9.0; `packageManager` declara pnpm 9.13.2.
- Node activo al iniciar: 22.23.4; están instalados Node 20.19.5 y 24.22.1. Las verificaciones usan ejecutables de versión explícita para no cambiar la selección global.
- Build `production` de Angular 17 con Node 20.19.5: correcto con una ruta de salida independiente (`dist-node20-baseline`). El build inicial sobre `dist/fuse` falló por `EPERM` sobre un archivo previo; no se borró ese artefacto.
- Jest completo bajo Node 20.19.5: detectó fallos antes de actualizar dependencias, incluidos errores `rootElement.setAttribute is not a function` y errores de parseo CSS de jsdom/SweetAlert2. La ejecución se interrumpió por el volumen de salida; falta resumen reproducible.

## 4. Resoluciones durante la migración

- Angular 18: se retiraron `@mat-datetimepicker/core` y `moment`; sus pares estaban limitados a Angular 17 y no había referencias en `src` ni `angular.json`.
- Angular 19: `keycloak-angular` se actualizó junto con Angular; se corrigieron seis rutas `styleUrls` absolutas que el nuevo compilador no resolvía.
- Angular 20: se aplicaron migraciones oficiales y se mantuvo el builder `browser-esbuild` para conservar el artefacto `dist/fuse`.
- Angular 21: se actualizaron Keycloak, Jest y `jest-preset-angular`; se añadieron `jsdom` y `jest-environment-jsdom`. La migración automática de control de flujo advirtió dos referencias `#noProducts` duplicadas en Usuarios, pero el build pasa después de adaptar dos expresiones `track` y accesos de plantilla.
- Angular 22: se actualizó `ngx-mat-select-search` a 9 y se sustituyó `@ngneat/transloco` por `@jsverse/transloco`. TypeScript 6 activa `strict` por defecto; se fijó explícitamente `strict: false` para preservar el modo anterior y se mantuvo `strictTemplates: true`. `baseUrl` se conserva para los imports existentes y se reconoce su deprecación con `ignoreDeprecations: "6.0"`. La hoja de SurveyJS ya está incluida en `angular.json`, por lo que se eliminó un import CSS redundante.
- Toolchain: `.node-version`, `engines`, ambos Dockerfiles y `Jenkinsfile` apuntan a Node 24.22.1/`node24`; Docker utiliza pnpm 9.13.2 y `pnpm-lock.yaml`. El backend ya usaba `buildType = 'node24'`, pero no se ha observado la ejecución de la librería Jenkins compartida.
- Verificación en navegador: se reprodujo un fallo de `resourceAccess` en `KeycloakAuthGuard.canActivate`. El primer intento con `provideAppInitializer` y un proveedor explícito de `KeycloakService` no resolvió el login. Se reemplazó por la configuración oficial para NgModule: `KeycloakAngularModule` y `APP_INITIALIZER` en `AppModule`, con el proveedor de servicio del propio módulo. Build y pruebas del interceptor pasan, pero el login real sigue pendiente de comprobación. La API NgModule está documentada por `keycloak-angular` v22 y marcada como obsoleta; migrar completamente a `provideKeycloak` requiere adaptar guardas, interceptores y referencias al servicio en los módulos del UI.
- Diagnóstico posterior: el guard reportó `initializerStarted: false` y `sameServiceInstance: false`; el bundle servido sí contenía el registro de `APP_INITIALIZER`. Se sustituyó la dependencia del inicializador de Angular por una inicialización explícita de `KeycloakService` antes de `bootstrapModule`, siguiendo el orden recomendado para `keycloak-js` (inicializar antes del router). `AppModule` recibe esa misma instancia. El build local pasa; login real y demás flujos de sesión siguen pendientes. El diagnóstico temporal se retirará después de comprobar el acceso.
- Tras el acceso, la selección intentó `api/common/navigation`: HTTP 200 devolvió el HTML del dev server en lugar del JSON registrado por Fuse. El registro de manejadores de `FuseMockApiModule` dependía de `APP_INITIALIZER`; se cambió a `provideEnvironmentInitializer` porque la tarea es síncrona y debe completarse al crear el inyector. El build local pasa; la selección debe verificarse en navegador.
- Al editar encuestas, Survey Creator siguió fallando durante el montaje pese a cargar el JSON antes de publicar el modelo. Una prueba con el componente real reprodujo `Object.hasOwn` durante la inyección de `PopupService`: SurveyJS 2.3.6 usa `ComponentFactoryResolver`, ausente en Angular 22. Se alinearon las seis librerías SurveyJS en 2.5.46, que ya no inyecta ese servicio. El montaje real en Jest, 49 pruebas del creador, 39 del reporte y el build `development` con Node 24.22.1 pasan. La edición real en navegador sigue pendiente después de reiniciar el UI.
- El usuario observó pérdida de colores y que las flechas de paginación no cambiaban los registros en varios módulos. La comparación del CSS anterior y el migrado mostró que `themes.scss` descartaba metadatos del tema M2 exigidos por Material 22; faltaban variables de color de botones y paginadores. Se preservó el mapa de tema, se restituyeron fondo y texto PEC, y el build `development` con Node 24.22.1 volvió a generar las variables y la paleta rosa. En una comprobación posterior el usuario indicó que Pilares y los demás módulos paginan y confirmó que Resumen de encuestas y Administración muestran los colores anteriores. No se identificó una causa reproducible de la falla inicial de paginación, por lo que no se cambió esa lógica. La revisión de otras pantallas sigue en la matriz T-10.

## 5. Tareas de cierre

1. Construir la imagen Docker cuando haya un daemon disponible. La instalación limpia con lockfile ya pasó.
2. Revisar los fallos de Jest tras la migración y establecer cuáles ya estaban presentes en Angular 17. La primera suite completa de Angular 22 tuvo 80/145 archivos fallidos; después de actualizar 41 imports de `async` a `waitForAsync`, 50/145 siguen fallando. La línea base de Angular 17 no tiene conteo completo porque se interrumpió por salida excesiva.
3. Ejecutar las comprobaciones de navegador en un entorno aislado: Keycloak, SurveyJS, Campaign, Usuarios y temas/Material; registrar cualquier regresión y corregirla.
4. Ejecutar el pipeline CI efectivo y verificar la versión observada de Node. `buildActive = false` permanece en el `Jenkinsfile`; no se asume que la tubería esté activada.

## 6. Revisión funcional del usuario

Cuando una migración cambie un flujo observable o no pueda verificarse solo con pruebas locales, solicitar una comprobación concreta: pantalla, pasos, resultado esperado y entorno. La revisión no sustituye build ni pruebas técnicas. No declarar terminada una etapa de navegador o CI sin observarla.

En cuanto exista un ambiente aislado con la versión migrada, solicitar estas comprobaciones con usuarios de prueba y sin datos productivos:

| Flujo | Pasos de revisión | Resultado esperado |
|---|---|---|
| Acceso y permisos | Iniciar sesión, abrir una ruta protegida, esperar o forzar la expiración de una sesión de prueba, volver a iniciar sesión y cerrar sesión. Probar un usuario sin permiso para una ruta. | La navegación autorizada funciona; la renovación/expiración y el cierre de sesión conservan el comportamiento vigente; la ruta sin permiso permanece restringida. |
| Navegación y Material | Abrir módulos desde el menú, alternar tema si está disponible y recargar una ruta interna. | Menú, diálogos, tablas, estilos y ruta recargada se muestran y operan como antes. |
| Usuarios y formularios | Abrir un usuario de prueba, avanzar y retroceder en el formulario por pasos y validar campos obligatorios sin guardar cambios reales. | El botón de avance respeta el estado y validez del paso; no se pierden datos al retroceder. |
| Encuestas y Campaign | Abrir creador y reporte de encuestas; recuperar un borrador de campaña, revisar segmentación, audiencia y simulación sin enviar invitaciones. | Editores y reportes cargan; el borrador y la simulación conservan las reglas y no envían comunicaciones. |

Registrar ambiente, versión desplegada, rol de prueba, pasos, resultado y captura o error de consola sanitizado. Cualquier diferencia concreta se corrige antes de marcar CA-05/CA-06 como aceptados.

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-12 | Plan por versiones y primera línea base. |
| 0.2 | 2026-12-12 | Resultado de cada salto, resoluciones y pendientes de cierre. |
| 0.3 | 2026-12-12 | Instalación limpia y prueba final del interceptor registradas. |
| 0.4 | 2026-12-12 | Revisión funcional concreta para el usuario. |
| 0.5 | 2026-12-12 | Incidente de inicialización Keycloak y corrección local registrados. |
| 0.6 | 2026-12-12 | Primer intento fallido y ajuste a la configuración oficial de NgModule. |
| 0.7 | 2026-12-12 | Evidencia de inicializador no ejecutado y prearranque de Keycloak registrados. |
| 0.8 | 2026-12-12 | Registro de API simulada de Fuse adaptado y fallo de selección documentado. |
| 0.9 | 2026-12-12 | Orden de carga del modelo Survey Creator y verificación local registrados. |
| 1.0 | 2026-12-12 | Dependencia incompatible de PopupService identificada y SurveyJS 2.5.46 verificado localmente. |
