# PEC-UI-MIG-FOUND-001 — Migración del UI a Angular 22 y Node 24.22.1

| Campo | Valor |
|---|---|
| ID | PEC-UI-MIG-FOUND-001 |
| Estado | DRAFT |
| Versión | 0.1 |
| Fecha | 2026-12-12 |
| Proyecto | PEC / `pec-ui` |
| Documentos relacionados | [Arquitectura](PEC-UI-MIG-ARCH-001.md), [pruebas](PEC-UI-MIG-TEST-001.md) |
| Work item | Sin referencia |

## 1. Problema y objetivo

El UI se construye con Angular 17.3 y Node 20 en su Dockerfile; `.node-version` indica `20`. `Jenkinsfile` declara `buildType = 'node20'` y el Dockerfile de CI usa Node 18.19.0. El backend tiene Node 24.22.1 declarado en `.nvmrc`, `engines` y Dockerfiles, pero ese dato no demuestra la versión desplegada.

El objetivo de esta iniciativa es **migrar `pec-ui` a Angular 22 y Node 24.22.1**, conservando el comportamiento existente. Angular 17.3 no declara soporte para Node 24; Angular 22 sí es compatible con Node 24.22.1 según la [tabla oficial de compatibilidad](https://angular.dev/reference/versions). Los ajustes de herramientas y dependencias son medios necesarios para alcanzar ese objetivo, no funcionalidades nuevas.

## 2. Resultado esperado

`pec-ui` utiliza Angular 22 y se instala, compila y prueba con Node 24.22.1. Su artefacto conserva las rutas y funciones actuales, con autenticación, permisos y comunicación con `pec-api` operativos.

## 3. Alcance

### Incluye

- Actualización progresiva de Angular 17 a 22, Angular CLI, Material, CDK, adaptador de fechas, TypeScript y dependencias exigidas por sus rangos de compatibilidad.
- Alineación de versiones de Node y del administrador de paquetes en configuración local, Docker y CI que efectivamente construyan `pec-ui`.
- Adaptación del código del UI, configuración de Angular y pruebas cuando las migraciones o cambios de API lo requieran.
- Verificación de compilación para `development`, `pre` y `production`; entrega estática por Nginx y enrutamiento al recargar una ruta profunda.
- Verificación de regresión en flujos representativos afectados por dependencias compartidas: acceso, navegación, encuestas, Campaign y administración.

### Fuera de alcance

- Nuevas capacidades de negocio o rediseño visual.
- Cambios en contratos de `pec-api`, esquema PostgreSQL o datos reales.
- Despliegue productivo como parte del poblado de estos SPECS.
- Actualizar Node en el navegador: Node se usa para instalar, construir y probar; el UI desplegado se sirve como archivos estáticos.

## 4. Reglas y restricciones

- **RB-01:** El objetivo de ejecución para el toolchain del UI es Node 24.22.1; Angular y TypeScript deben quedar en versiones oficialmente compatibles.
- **RB-02:** La migración no debe alterar intencionalmente rutas, permisos, comportamiento funcional ni contratos HTTP existentes.
- **RB-03:** No se aceptan `--force` o `--legacy-peer-deps` como prueba de compatibilidad; cualquier excepción debe documentar dependencia, motivo, alcance y validación.
- **RB-04:** Cada salto de versión mayor de Angular debe tener registro de cambios, errores resueltos y verificación antes de continuar. La [guía oficial](https://angular.dev/reference/releases) indica actualizar de una versión mayor a la siguiente.
- **RB-05:** Los builds y pruebas deben evitar servicios productivos, datos reales y envíos de comunicaciones.

## 5. Criterios de aceptación

- **CA-01:** Con Node 24.22.1 y una instalación limpia desde el lockfile acordado, el UI instala dependencias sin conflictos de pares ignorados.
- **CA-02:** `@angular/core`, CLI, compilador, Material y CDK quedan alineados en Angular 22, con TypeScript y RxJS dentro de los rangos oficiales.
- **CA-03:** Los builds de `development`, `pre` y `production` finalizan y generan el artefacto en la ubicación que consume la imagen de Nginx.
- **CA-04:** La suite de pruebas aplicable pasa y documenta pruebas omitidas o preexistentes fallidas.
- **CA-05:** En un entorno aislado, inicio y cierre de sesión, renovación/expiración, guardas y permisos se comportan como antes.
- **CA-06:** En un entorno aislado, los flujos representativos de encuestas, Campaign, navegación, formularios y archivos conservan el comportamiento de la línea base.
- **CA-07:** La construcción real de Docker/CI con Node 24.22.1 se verifica; el `Jenkinsfile` y cualquier Dockerfile activo apuntan al toolchain decidido.
- **CA-08:** La revisión final identifica archivos cambiados, resultados de pruebas, regresiones conocidas y evidencia que aún requiere validación en un entorno desplegado.

## 6. Riesgos y preguntas abiertas

| ID | Riesgo o pregunta | Tratamiento |
|---|---|---|
| R-01 | `keycloak-angular` 15.2, `keycloak-js` 25 y código de inicialización/guardas podrían requerir cambios de API. | Confirmar versiones compatibles y probar autenticación completa. |
| R-02 | SurveyJS 2.3.6, Fuse, gráficos, fechas y otras dependencias podrían restringir Angular 22. | Levantar matriz de `peerDependencies` y validar cada sustitución antes de adoptarla. |
| R-03 | Jest 29 y `jest-preset-angular` 14.4.2 podrían requerir actualización y cambios de configuración. | Ejecutar suite y documentar adaptaciones. |
| R-04 | El builder `browser-esbuild` y el directorio `dist/fuse` podrían cambiar con migraciones de CLI. | Comprobar salida real y copia de Nginx. |
| P-01 | ¿Cuál de los Dockerfiles del UI se utiliza actualmente para cada ambiente y qué ejecuta `genericPipelineCD`? | Verificar con DevOps antes de declarar CI y despliegue cubiertos. |
| P-02 | ¿Qué navegador y ambientes aislados se usarán para pruebas de aceptación? | Definir en el plan de validación antes de la ejecución. |

## 7. Estado y trazabilidad

Este documento registra el alcance acordado y un diagnóstico estático inicial. No acredita compatibilidad de dependencias, builds bajo Node 24.22.1, pruebas funcionales ni despliegue. Las evidencias y pasos se detallan en [PEC-UI-MIG-ARCH-001](PEC-UI-MIG-ARCH-001.md) y [PEC-UI-MIG-TEST-001](PEC-UI-MIG-TEST-001.md).

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-12 | Especificación inicial de alcance y aceptación. |
