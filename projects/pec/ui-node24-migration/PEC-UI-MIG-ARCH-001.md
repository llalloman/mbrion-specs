# PEC-UI-MIG-ARCH-001 — Arquitectura y estrategia técnica

| Campo | Valor |
|---|---|
| ID | PEC-UI-MIG-ARCH-001 |
| Estado | DRAFT |
| Versión | 0.3 |
| Fecha | 2026-12-12 |
| Referencia funcional | [PEC-UI-MIG-FOUND-001](PEC-UI-MIG-FOUND-001.md) |

## 1. Línea base verificada en el checkout

| Área | Estado observado | Fuente |
|---|---|---|
| Angular | `@angular/core` 17.3.12; CLI y build-angular 17.3.14; Material/CDK 17.3.10 | `pec-ui/package.json` |
| TypeScript / RxJS | `>=5.2.0 <5.4.0` / `7.8.0` | `pec-ui/package.json` |
| Node local | `20` | `pec-ui/.node-version` |
| Docker principal | `node:20-alpine` para instalación y build; Nginx 1.24.0 sirve `dist/fuse` | `pec-ui/Dockerfile` |
| Docker CI | `node:18.19.0`, `npm i --legacy-peer-deps` | `pec-ui/ci/docker/DockerfileCI` |
| Jenkins | `buildType = 'node20'`, `buildActive = false`; librería compartida externa | `pec-ui/Jenkinsfile` |
| Paquetes | `packageManager` declara pnpm 9.13.2; existen `pnpm-lock.yaml` y `package-lock.json`; Docker principal copia el lock de pnpm pero ejecuta `npm install --frozen-lockfile` | `pec-ui/package.json`, Dockerfile y archivos de lock |
| Build | `browser-esbuild`, proyecto `fuse`, salida `dist/fuse`; configuraciones `development`, `pre`, `production` | `pec-ui/angular.json` |
| Pruebas | Jest 29, `jest-preset-angular` 14.4.2 y configuración Karma en `angular.json` | `pec-ui/package.json`, `angular.json` |

La tabla es la línea base anterior a los cambios, verificada en archivos del checkout. Los resultados actuales están en el [plan](PEC-UI-MIG-PLAN-001.md) y la [matriz de pruebas](PEC-UI-MIG-TEST-001.md). No se ha construido una imagen ni observado el pipeline efectivo.

## 2. Compatibilidad objetivo

La [matriz oficial de Angular](https://angular.dev/reference/versions) indica que Angular 22.x acepta Node `^24.15.0`, TypeScript `>=6.0.0 <6.1.0` y RxJS `^7.4.0` (también acepta RxJS 6.5.3). Node 24.22.1 está dentro de ese rango. Angular 17.3 acepta Node 18 o 20, no Node 24.

**Decisión de alcance:** el resultado requerido es Angular 22 y Node 24.22.1 para `pec-ui`. Solo se actualizarán o adaptarán bibliotecas de terceros cuando sea necesario para instalar, compilar o preservar los flujos existentes. Las versiones exactas se fijarán después de verificar sus rangos y comportamiento.

## 3. Estrategia de migración propuesta

1. Crear inventario reproducible: versión local de Node/pnpm, lockfile efectivo, dependencias directas con `peerDependencies`, comandos de instalación y builds actuales, y pruebas que ya fallan en la línea base.
2. Actualizar Angular **17 → 18 → 19 → 20 → 21 → 22** con migraciones oficiales por salto mayor. Registrar cambios automáticos y correcciones manuales por etapa. Mantener Node 20.19.5 para la línea base y los saltos que lo admitan; pasar a Node 24.22.1 antes de instalar Angular 22 y ejecutar la validación final. No cambiar la versión global de Node para las comprobaciones locales.
3. Actualizar en conjunto Angular core/CLI/compiler, Material/CDK/adaptadores, TypeScript, RxJS, Zone.js y herramientas de pruebas según las restricciones de cada versión.
4. Resolver incompatibilidades comprobadas de bibliotecas de terceros: Keycloak, SurveyJS, Fuse, gráficos, selectores y utilidades. Evitar sustituciones o refactorizaciones que no sean necesarias para la migración.
5. Alinear `.node-version`, `package.json` (`engines` si se adopta), lockfile, Dockerfiles y pipeline activo en Node 24.22.1. Elegir un único administrador de paquetes y comandos de instalación reproducibles; no asumir que `buildActive = false` significa que Jenkins no se usa.
6. Verificar el contenido y la ruta real del artefacto construido antes de ajustar la copia hacia Nginx. Mantener `pre`, `production` y enrutamiento de SPA.
7. Completar la matriz de pruebas, comparar resultados con la línea base y preparar una entrega revisable. La publicación/despliegue es una etapa separada.

La [política oficial de actualización](https://angular.dev/reference/releases) recomienda avanzar una versión mayor cada vez. La secuencia es un plan de trabajo, no evidencia de que los saltos ya funcionen.

## 4. Límites arquitectónicos

- La aplicación sigue siendo un UI Angular servido por Nginx; Node 24.22.1 pertenece al toolchain y a la construcción, no al runtime del navegador.
- Mantener los contratos y controles vigentes con `pec-api` y Keycloak. Cualquier cambio de inicialización/autenticación requiere revisión específica y pruebas.
- No modificar BD, datos, cron, integraciones de correo ni módulos de backend como parte de esta migración.
- Evitar introducir una nueva infraestructura o dependencia relevante sin registrar la necesidad y obtener autorización cuando corresponda.

## 5. Decisiones pendientes para el plan ejecutable

| ID | Decisión o dato necesario | Evidencia requerida |
|---|---|---|
| D-01 | Administrador de paquetes y lockfile canónico | Instalación limpia y comparación de los Dockerfiles y CI activos. |
| D-02 | Versiones compatibles de las dependencias Angular de terceros | Metadatos de paquetes y pruebas de los flujos que las usan. |
| D-03 | Tubería que realmente construye y publica el UI | Configuración efectiva de Jenkins/librería compartida y ambientes. |
| D-04 | Ubicación de salida y configuración Nginx tras actualizar CLI | Build real e imagen servida. |

## 6. Siguiente artefacto SDD

El [plan de ejecución](PEC-UI-MIG-PLAN-001.md) registra las etapas y resultados. D-01 a D-04 deben resolverse con evidencia durante la ejecución; no convertir supuestos en tareas cerradas.

**Decisiones implementadas:** pnpm 9.13.2 y `pnpm-lock.yaml` como ruta de instalación del UI; conservar el builder `browser-esbuild` y la salida `dist/fuse`; usar Node 24.22.1 en configuración local y Docker. `package-lock.json` permanece en el checkout, pero los Dockerfiles del UI ya no lo consumen. La compatibilidad real de la librería Jenkins y la entrega Nginx siguen pendientes de ejecución. Los cambios de TypeScript 6 y bibliotecas de terceros constan en el plan.

| Versión | Fecha | Cambio |
|---|---|---|
| 0.1 | 2026-12-12 | Línea base y estrategia técnica iniciales. |
| 0.2 | 2026-12-12 | Secuencia por versión mayor y transición de Node registradas. |
| 0.3 | 2026-12-12 | Decisiones implementadas y referencias a evidencias locales. |
