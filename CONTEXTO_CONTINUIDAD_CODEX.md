# Contexto de continuidad para Codex

Este archivo resume el estado recuperable del trabajo en el repositorio para retomar la tarea en otra sesión/cuenta. Escribe directamente a la próxima instancia de Codex. La ruta de trabajo observada es `C:\Users\joaqu\Desktop\tpFinalMeto\nexoNotarialBorrador` y la rama indicada por la matriz es `alumno/prototipo-requisitos`.

## Instrucción principal de continuidad

Continúa mejorando y verificando el proyecto académico Nexo Notarial según `docs/matriz-requisitos-entrega-final.md`. El último encargo técnico fue hacer que los flujos productivos usen el backend con `DEMO_MODE=false` y PostgreSQL, resolver el almacenamiento persistente de adjuntos, añadir E2E contra PostgreSQL real y actualizar la documentación, Render, Postman y la matriz. La última verificación reportada pasó. Antes de nuevos cambios, comprueba el estado del árbol de trabajo porque hay cambios locales sin commit.

Respeta siempre estas decisiones del usuario:

- El usuario confirmó posteriormente que el DER está hecho y pidió usar el enlace de Drive de la plantilla del prototipo en la entrega final. Incluye ese enlace; no inspecciones ni edites el archivo/diagrama.
- No mezclar ni sobrescribir la rama/prototipo original. Mantener el historial rastreable en la rama individual.
- No sincronizar/desplegar el Blueprint Render ni habilitar cargos sin que la persona titular de la cuenta revise y autorice los costos. La configuración actual utiliza planes/disco pagos.
- Cuando el usuario limite la tarea a crear/modificar un archivo, no toques ningún otro archivo ni ejecutes pendientes.
- Credenciales reales y `.env` no deben quedar versionados. Mantener `sample.env` como plantilla y `.env` ignorado.

## Proyecto y objetivo académico

Nexo Notarial es una aplicación de gestión documental para una escribanía. Tiene frontend web y API backend, con PostgreSQL como base persistente. La entrega final debe poder demostrarse y operar conectada al backend; las operaciones frontend no deben depender de una base simulada en producción.

La consigna académica entregada por el usuario (transcripción de `Entrega_Final_V2.pdf`) requiere:

1. **Arquitectura:** frontend conectado al backend; backend lee/escribe PostgreSQL y valida JWT y roles.
2. **Git:** `main`/`master` para producción y rama por alumno/ticket. Autores deben identificarse con nombres reales; los cambios globales e individuales deben poder rastrearse.
3. **Globales frontend:** login con reCAPTCHA; registro con reCAPTCHA y correo de verificación por código o enlace; recuperación de contraseña con correo y enlace/código; rutas protegidas por roles; deploy.
4. **Globales backend:** JWT, roles protegidos y migraciones de base.
5. **Por alumno:** tablas/entidades asignadas conectadas exclusivamente por backend, CRUD, búsqueda backend con debounce ~300 ms, exportación PDF y XLSX/CSV filtrada o completa, pruebas de componente/E2E asociadas a la entidad/pantalla.
6. **Deploy:** frontend y backend desde `main`, funcionales en producción y local. CORS restringido si corresponde.
7. **Estadísticas:** gráfico relevante en el inicio.
8. **Entregables:** repositorios documentados con README, `sample.env` y `.env` ignorado, usuarios de prueba (entrega segura), colección Postman JSON, enlace al tablero de tickets. El usuario confirma que el DER está realizado y que su enlace de Drive debe figurar en la plantilla final.
9. **Calendario y aprobación:** entrega indicada antes del 08/02/2027; corrección requiere mínimo 72 horas hábiles antes de solicitar fecha de defensa. Defensa presencial grupal de aprox. 30–45 minutos; puede coordinarse conexión remota justificadamente. Evaluación individual: Git, globales, requerimientos por alumno, deploy, estadísticas y defensa.

Docente y ayudante que aparecen en la consigna: Sebastián Gañán (`sganan81`) y Franco Juárez (`Franco-Juarez`). La identidad real/autores del repositorio deben ser confirmados por el grupo; no asumir que esos datos ya coinciden con las cuentas Git locales.

## Tecnologías y estructura

- **Backend:** Node.js, TypeScript, Express, Sequelize, PostgreSQL (`pg`), JWT, sesiones, middleware de roles/CSRF, `multer` para carga temporal en memoria antes de escribir el archivo.
- **Frontend:** React, TypeScript, Vite.
- **Pruebas:** Vitest y Supertest en `tests/`; Playwright en `e2e/`.
- **Servicios externos previstos:** Render para deploy/DB/disco, SMTP (README incluye configuración de Resend) y Google reCAPTCHA.
- **Migraciones:** `db/migrations/001_initial.sql` y `db/migrations/002_auth_roles.sql`; la API las ejecuta al iniciar en modo persistente.
- **Documentación/entrega:** `README.md`, `sample.env`, `postman/`, `docs/matriz-requisitos-entrega-final.md`.
- **Configuración E2E persistente:** `docker-compose.e2e.yml`, `playwright.persistent.config.ts`, `scripts/run-persistent-e2e.mjs`, `scripts/seed-persistent-e2e.ts`, `e2e/persistent.spec.ts`.

Comandos principales de `package.json`:

| Comando                       | Uso                                                                  |
| ----------------------------- | -------------------------------------------------------------------- |
| `npm run dev`                 | API local (`tsx watch src/server.ts`)                                |
| `npm run dev:web`             | Vite frontend                                                        |
| `npm run typecheck`           | TypeScript sin emitir                                                |
| `npm run lint`                | ESLint                                                               |
| `npm test`                    | Vitest                                                               |
| `npm run build`               | Build API                                                            |
| `npm run build:web`           | Build frontend                                                       |
| `npm run test:e2e`            | Playwright rápido del prototipo/demo                                 |
| `npm run test:e2e:persistent` | E2E usando PostgreSQL persistente aislado, API con `DEMO_MODE=false` |
| `npm run format:check`        | Prettier check de repo                                               |
| `npm run format:write`        | Formatear archivos listados en script                                |

## Decisiones técnicas vigentes

- `DEMO_MODE=false` es el modo para desarrollo normal/productivo con PostgreSQL. La suite `test:e2e` conserva su modo demo rápido; no la confundas con la suite persistente.
- `playwright.config.ts` limita la suite rápida a `**/prototype.spec.ts`; `playwright.persistent.config.ts` selecciona `**/persistent.spec.ts`. Mantenerlas separadas.
- La suite persistente crea/usa una base dedicada `nexo_e2e` (Docker PostgreSQL 16, local por puerto 5433, volumen dedicado). En CI usa servicio PostgreSQL y `E2E_DATABASE_URL`. No tocar ni borrar la base de desarrollo/local del usuario. El runner detiene el contenedor; el volumen E2E se conserva.
- En Render, adjuntos: `UPLOAD_DIR=/var/data/nexo-notarial-uploads`, montado en disco persistente del servicio API. Config actual fija planes pagos para API, disco y Postgres porque filesystem/base gratuitos pueden ser efímeros o caducar. **No sync/deploy sin aprobación/costos revisados por titular de la cuenta.**
- `src/config/index.ts` usa como `UPLOAD_DIR` predeterminado `uploads` salvo `NODE_ENV=production`, donde predetermina `/var/data/nexo-notarial-uploads`; Render también lo fija explícitamente.
- Throttling de login/autenticación sigue siendo 15 solicitudes por ventana de 15 minutos fuera de pruebas y sube a 100 en `NODE_ENV=test` para que E2E no bloquee logins consecutivos. No debilitar el límite de producción.
- Autenticación: JWT, roles `admin`, `operador`, `consulta`; consulta es de solo lectura, admin/operador escriben; escrituras validan CSRF. La prueba persistente valida una escritura rechazada para `consulta`.
- Mantener archivos de secretos fuera de Git; no inventar credenciales productivas.

## Trabajo ya realizado en el repositorio

Según los mensajes y el estado de Git observado, existen cambios locales todavía sin commit (no se ejecutó commit ni push en esta conversación). Cambios de la tarea anterior que quedaron presentes:

- Implementación/refuerzo de JWT, autenticación, middleware de roles/CSRF, rate limiting, rutas API y persistencia/migraciones.
- Flujos de registro con verificación por correo, recuperación/restablecimiento de contraseña, validación reCAPTCHA y gestión de roles en backend/frontend. Requieren SMTP y claves reales para validar con servicios externos.
- CRUD de documentos, legajos y personas desde API; búsqueda filtrada en backend y debounce; exportación PDF imprimible, CSV y XLSX; estadística mensual de documentos desde backend.
- Adjuntos validados por MIME/extensión/firma y guardados en `UPLOAD_DIR`; Blueprint Render monta un disco persistente.
- Postman contiene autenticación (login, sesión, CSRF, logout), registro/verificación, recuperación/restablecimiento, CRUD de documentos/legajos/personas y captura de variables JWT/CSRF.
- README contiene instrucciones locales, test, despliegue, variables, Resend/reCAPTCHA, persistencia y advertencia de costos.
- Matriz actualizada para reflejar lo implementado y separar pendientes de cuentas/hosting/grupo.
- CI `.github/workflows/quality.yml` ejecuta formato, typecheck, lint, unitarias, builds y suites E2E; la suite persistente recibe PostgreSQL como servicio.
- E2E persistente siembra datos aislados: admin `e2e-admin` y consulta `e2e-consulta`, una persona, un legajo, prioridad y documento de prueba. Credenciales de test están en scripts E2E; no reutilizarlas como credenciales productivas.

### Archivos tocados/creados según `git status` al preparar este contexto

Modificados:

`.env.example`, `.github/workflows/quality.yml`, `.gitignore`, `README.md`, `docker-compose.postgres.yml`, `e2e/prototype.spec.ts`, `eslint.config.mjs`, `package-lock.json`, `package.json`, `playwright.config.ts`, `postman/Nexo-Notarial.local.postman_environment.json`, `postman/Nexo-Notarial.postman_collection.json`, `render.yaml`, `sample.env`, `src/config/index.ts`, `src/database/migrate.ts`, `src/middleware/security.ts`, `src/models/index.ts`, `src/routes/api.routes.ts`, `src/routes/auth.routes.ts`, `src/server.ts`, `tests/auth.routes.test.ts`, `tests/middleware.test.ts`, `vitest.config.ts`, `web/src/App.tsx`, `web/src/styles/global.css`, `web/vite.config.ts`.

Nuevos sin trackear observados:

`db/migrations/002_auth_roles.sql`, `docker-compose.e2e.yml`, `docs/matriz-requisitos-entrega-final.md`, `e2e/persistent.spec.ts`, `playwright.persistent.config.ts`, `scripts/run-persistent-e2e.mjs`, `scripts/seed-persistent-e2e.ts`. También aparece `diagrama-entidad-relacion.ByO11ruT.png`; no inspeccionarlo ni modificarlo. El usuario confirmó que el DER está en el Drive enlazado en la plantilla.

No se reportaron commits/push ni eliminación de archivos en la última comprobación. Este estado puede cambiar; ejecutar `git status --short` al retomar antes de editar.

## Estado exacto al terminar la última verificación

### Terminado y verificado

Todos los comandos siguientes terminaron con código 0 en la última ronda informada:

- `npm run format:check`
- `npm run typecheck`
- `npm run lint`
- `npm run build`
- `npm run build:web`
- `npm test`: 7 archivos y 35 tests pasaron.
- `npm run test:e2e`: 5 tests del prototipo pasaron.
- `npm run test:e2e:persistent`: 3 tests pasaron contra PostgreSQL 16 real en Docker con `DEMO_MODE=false`.
- `docker compose -f docker-compose.e2e.yml config` validó la configuración del Compose E2E.
- `git diff --check` no reportó errores de whitespace; Git sí mostró advertencias LF→CRLF normales para varios archivos en Windows.

Los tres tests persistentes verifican: estadísticas/búsqueda y XLSX; CRUD de personas persistido tras reload y rechazo 403 para rol consulta; carga, vista previa y borrado de adjunto a través de backend. La base E2E usa ruta aislada y el test no valida un despliegue Render.

Hubo fallos intermedios ya corregidos:

1. Docker inicialmente no era accesible desde sandbox (`permission denied`); la ejecución persistente se aprobó y realizó con Docker Desktop.
2. PostgreSQL aceptaba TCP antes de estar saludable; el runner usa `docker compose up -d --wait db` y después pasa.
3. La suite demo inicialmente también recogía los tests persistentes; se restringió `playwright.config.ts` a `prototype.spec.ts`.
4. Tests persistentes consecutivos agotaban el limitador por entorno compartido; el límite especial 100 aplica solo a `NODE_ENV=test`. Producción conserva 15.
5. Prettier no cubría inicialmente `scripts/run-persistent-e2e.mjs`; se agregó `scripts/*.mjs` a `format:write` y el formato pasa.
6. Una invocación de E2E tuvo `spawn EPERM` transitorio; repetida aislada pasó.

### Implementado pero requiere configuración/validación externa

- SMTP y correos de registro/recuperación: sin credenciales reales de correo no se ha probado entrega externa.
- Google reCAPTCHA: necesita site key frontend, secret key backend y dominios autorizados.
- Render: Blueprint está escrito y Compose/config de test están validados; no se sincronizó ni desplegó. No se comprobó CORS, dominios, DB ni disco en un entorno live.
- Las rutas y migraciones se prueban contra DB de test local; no se ha inspeccionado una base productiva del usuario.

### Parcial / aún falta

- Confirmar cuál es la entidad individual asignada al alumno; los E2E cubren Personas/documentos y la suite demo también Legajos. La matriz pide confirmación grupal.
- Completar `INITIAL_USERNAME`, `INITIAL_EMAIL`, `INITIAL_PASSWORD`, SMTP, reCAPTCHA y dominios en el dashboard Render cuando la persona titular autorice los costos. Confirmar los dominios reales asignados y corregir los placeholders `nexo-notarial-frontend.onrender.com`/API si Render asigna otros.
- Compartir credenciales de demo por canal seguro, nunca guardarlas en el repositorio.
- Agregar enlace al tablero de tickets.
- Revisar nombres reales de autor/perfil y ramas individuales del equipo; proteger `main` y confirmar checks en el hosting Git. Esto no es verificable desde el repo local.
- Ejecutar deploy desde `main` cuando la cuenta y costos estén autorizados; probar login, registro/confirmación, recuperación, permisos, CRUD y adjuntos en ese deploy.
- Confirmar que los recursos externos usados respetan la configuración efectiva y que el disco Render quedó montado después del deploy.
- La defensa presencial/remota y fecha de entrega dependen del grupo/docencia.

### Decisión pendiente

Solo la autorización del titular sobre costos/sincronización de Render y la confirmación grupal de la entidad individual. No bloquean el trabajo local ya terminado. No hay autorización en el historial para incurrir en esos cargos ni para desplegar.

## Archivos que la próxima instancia debe leer primero

1. Este archivo para contexto.
2. `docs/matriz-requisitos-entrega-final.md` para estado requisito por requisito.
3. `README.md` para desarrollo, pruebas y advertencias de deploy.
4. `package.json`, `render.yaml`, `sample.env` y `.github/workflows/quality.yml` para comandos/configuración.
5. `scripts/run-persistent-e2e.mjs`, `scripts/seed-persistent-e2e.ts`, `docker-compose.e2e.yml`, `playwright.persistent.config.ts` y `e2e/persistent.spec.ts` para comprender la suite PostgreSQL.
6. `src/config/index.ts`, `src/server.ts`, `src/database/migrate.ts`, `src/middleware/security.ts`, `src/routes/auth.routes.ts`, `src/routes/api.routes.ts`, `src/routes/files.routes.ts` y `src/models/index.ts` para el backend.
7. `postman/Nexo-Notarial.postman_collection.json` y `postman/Nexo-Notarial.local.postman_environment.json` para la colección Postman.

## Cómo continuar

1. Ejecuta `git status --short` y conserva todos los cambios existentes; no limpies ni resetees el árbol.
2. No vuelvas a implementar lo ya descrito ni a repetir las verificaciones que pasaron, salvo que cambie algo relevante o el usuario lo pida.
3. Continúa primero con pendientes locales verificables que no requieren secretos/costos: revisar coherencia entre README/matriz/migraciones/Postman; comprobar la matriz contra los endpoints y pantallas actuales; corregir discrepancias reales.
4. Si haces cambios funcionales, ejecutar al menos las verificaciones pertinentes. Antes de cerrar una tarea amplia, ejecutar formato, typecheck, lint, ambos builds, Vitest, ambos E2E; para `test:e2e:persistent` se requiere Docker Desktop accesible y PostgreSQL.
5. No sincronices Render, no despliegues, no generes costos ni publiques datos sin autorización explícita del titular. Mientras tanto, deja la limitación anotada como pendiente externo.
6. No inventes datos de alumno, credenciales, enlaces de tablero, dominios, estado remoto de Git o resultado de producción. Pregunta solo cuando esos datos sean necesarios.
7. Conserva el enlace al DER que aportó el usuario en la plantilla final; no inspecciones ni modifiques el archivo del diagrama.

## Precisión y límites del contexto

Este documento se basa en los mensajes disponibles y en el árbol local inspeccionado al crearlo. En su actualización más reciente ya se confirmaron por el usuario los integrantes del grupo, el repositorio, la URL final declarada, la rama `dev`, el acceso compartido al tablero y el enlace al DER. Siguen sin constar la entidad/ticket individual de cada alumno, credenciales para servicios externos ni una verificación técnica independiente del despliegue.

## Continuidad de la sesión del 10/12/2026

### Pedido y alcance

El usuario pidió revisar `docs/matriz-requisitos-entrega-final.md` y el código en `alumno/prototipo-requisitos` (ignorando el DER), cerrar lo que faltara para cumplir requisitos funcionales/técnicos con una solución simple, y asegurar persistencia con `DEMO_MODE=false`, almacenamiento de archivos fuera de `/tmp`, al menos una prueba funcional contra backend persistente y typecheck, lint, builds y tests en verde. Indicó actualizar solo lo necesario en README, `sample.env`, `render.yaml`, Postman y la matriz.

### Estado observado al inicio

- Rama activa: `alumno/prototipo-requisitos`.
- El árbol ya contenía un conjunto amplio de cambios locales sin commit, incluidos backend, frontend, CI, pruebas, configuración, documentación y Postman. Se conservaron todos; no se hizo reset, commit ni push.
- `diagrama-entidad-relacion.ByO11ruT.png` estaba sin trackear. Se ignoró por la instrucción explícita de no inspeccionar ni tocar el DER.
- La matriz y el código ya describían/implementaban `DEMO_MODE=false` con PostgreSQL, almacenamiento local configurable mediante `UPLOAD_DIR` y en Render bajo el disco persistente `/var/data/nexo-notarial-uploads`, además de una suite Playwright persistente contra PostgreSQL aislado.
- La suite persistente incluye flujos funcionales de estadísticas/búsqueda/exportación XLSX, CRUD persistido y restricción de rol consulta, y carga/vista previa/borrado de adjunto.

### Trabajo y cambios

Se contrastaron matriz, README, `sample.env`, `render.yaml`, Postman, configuración, rutas de archivos y el runner/spec E2E persistente. No se encontró una discrepancia concreta que requiriera modificar los archivos permitidos. No se hicieron cambios de código ni documentación en esta sesión.

### Verificaciones ejecutadas el 10/12/2026

Pasaron con código 0:

- `npm run typecheck`
- `npm run lint`
- `npm run build`
- `npm run build:web`
- `npm test`: 7 archivos y 35 tests pasaron.
- `npm run test:e2e`: 5 pruebas del prototipo pasaron.
- `npm run format:check`
- `git diff --check` (solo advertencias esperables de conversión LF/CRLF en Windows, sin errores de whitespace).
- `docker compose -f docker-compose.e2e.yml config`

No pudo ejecutarse `npm run test:e2e:persistent`: Docker informó que no encuentra el motor de Docker Desktop en `npipe:////./pipe/dockerDesktopLinuxEngine` (el daemon no estaba disponible). Por ello, la prueba PostgreSQL persistente está implementada según la inspección, pero no se revalidó en esta sesión. Para completar la verificación, iniciar Docker Desktop y volver a ejecutar `npm run test:e2e:persistent`; el runner usa la base aislada `nexo_e2e`/puerto 5433 y no la base de desarrollo.

### Estado al cerrar esta sesión

- No hubo modificaciones adicionales; todos los cambios locales anteriores siguen preservados.
- Requisitos locales de persistencia, almacenamiento de archivos y prueba funcional ya estaban cubiertos por el código presente.
- La limitación de verificación pendiente es únicamente volver a ejecutar el E2E persistente cuando Docker Desktop esté disponible.
- No se sincronizó ni desplegó Render, ni se habilitaron recursos pagos. Siguen vigentes las restricciones y pendientes externos ya documentados en este archivo.

## Continuidad de la sesión del 12/12/2026

### Verificaciones ejecutadas

En esta sesión, sin modificar archivos de aplicación, se ejecutaron nuevamente las verificaciones locales:

- `npm run format:check`, `npm run typecheck`, `npm run lint`, `npm test` (7 archivos y 35 tests), `npm run build`, `npm run build:web` y `npm run test:e2e` (5 tests): pasaron.
- `npm run test:e2e:persistent`: pasaron 3 tests contra PostgreSQL 16 aislado con `DEMO_MODE=false`, incluyendo estadísticas/exportación, CRUD y permisos, y adjuntos.
- `docker compose -f docker-compose.e2e.yml config`: pasó.
- `git diff --check`: pasó; Git solo mostró advertencias de conversión LF/CRLF.
- `.env` no está trackeado y `git check-ignore .env` confirma que está ignorado.

El runner E2E retiró su propio contenedor y red al finalizar. Se observaron contenedores de otro proyecto Compose activos; no se detuvieron ni modificaron.

### Estado del trabajo

No se hicieron cambios de código ni se alteraron los cambios locales que ya existían. No se encontró una discrepancia local concreta que justificara cambios adicionales. El árbol continúa con los cambios previos sin commit en `alumno/prototipo-requisitos`; el DER sigue ignorado.

### Pendientes externos o del grupo

Siguen pendientes la confirmación de la entidad individual y el enlace al tablero; revisar autores/ramas y protección de `main`; configurar SMTP, reCAPTCHA, dominios y variables de Render; y ejecutar el despliegue y las pruebas funcionales en producción. Render requiere recursos pagos según el Blueprint y no se sincronizó ni desplegó. Las credenciales de prueba deben compartirse por un canal seguro.

## Actualización de pendientes del 12/12/2026

El usuario indicó expresamente que no se suban cambios a repositorios remotos. No hacer `git push` ni publicar cambios. Tampoco se hizo commit en esta continuación.

### Datos confirmados desde la plantilla del prototipo

- Grupo 11: Joaquin Pelizza (23131), Augusto Fedigatti (22525), Iñaki Urdampilleta (23074) y Andy Moore (21887).
- Repositorio único: `https://github.com/joacopelizza/nexoNotarial`.
- Tablero Jira: `https://joaquinpelizzayt.atlassian.net/jira/software/projects/NEX/boards/1` (el acceso para docentes aún debe verificarse/compartirse por el grupo).
- La plantilla del prototipo indicaba `dev`; la plantilla final se actualizó con ese dato contrastado con Git.
- Las cuentas `admin-demo`, `operador-demo` y `escribano-demo` son simuladas y pertenecen al prototipo anterior; no usar como credenciales reales de la versión final.
- Las URLs Render del prototipo aparecen con sincronización pendiente en esa plantilla y no se consideran endpoints verificados de la entrega final.

### Estado Git comprobado

- `origin/dev` apunta al commit `9a814dc`, el mismo HEAD de la rama local `alumno/prototipo-requisitos`.
- La rama individual `alumno/prototipo-requisitos` no aparece publicada en `origin`.
- `main` local figura 58 commits detrás de `origin/main`; no integrar ni actualizar automáticamente debido a los cambios locales existentes.
- `git config user.name` se actualizó localmente a `Joaquin Pelizza`; el email local ya era `joaquinpelizzayt@gmail.com`. Esto solo afecta futuros commits; no se reescribieron autores del historial.
- El árbol conserva numerosos cambios previos sin commit. El archivo DER sin trackear sigue excluido y no debe agregarse.

### Pendientes del usuario/grupo

Confirmar entidad/ticket individual por integrante; decidir cómo publicar la rama individual (sin que Codex la suba); completar URLs/secretos y usuarios reales de producción, revisar costos y sincronización Render con el titular, hacer la prueba funcional desplegada, y compartir acceso a repositorio/tablero. No exponer credenciales en el repositorio.

## Confirmaciones del usuario posteriores a la actualización del 12/12/2026

Esta sección supersede datos previos sobre la entrega final:

- La rama que presentará el grupo es `dev`.
- Las URLs finales son las mismas de la plantilla del prototipo: API `https://nexo-notarial-prototipo.onrender.com`, frontend `https://nexo-notarial-frontend.onrender.com`. El usuario las confirmó; Codex no comprobó el estado de los servicios ni hizo requests de salud.
- El usuario confirma que el tablero Jira ya fue compartido con los docentes.
- El usuario confirma que el DER está completo y que se entrega en la carpeta de Drive enlazada en `docs/plantilla_entrega_final.md`. Ya no debe figurar como excluido. No inspeccionar ni modificar el DER.
- El usuario indicó explícitamente no subir cambios a repositorios remotos. No ejecutar `git push`.

La plantilla final y la matriz se actualizaron con estas confirmaciones. Aún faltan las cuentas reales para entregar, confirmar qué entidad/ticket corresponde a cada integrante y validar en las URLs el deploy funcional, los correos, reCAPTCHA, roles, CRUD y persistencia. Las modificaciones del proyecto siguen locales y sin commit.

## Nuevo repositorio para la entrega final

El usuario compartió `https://github.com/joaquinpelizzadelaorden/nexoNotarialFinal.git` como repositorio nuevo. `git ls-remote --heads` mostró únicamente `main` en `330f3ad`, el mismo commit del prototipo. Por lo tanto, el repo nuevo todavía no contiene los cambios locales sin commit ni la rama `dev-final-version`.

Para preservar el prototipo y su despliegue actual, la plantilla final se actualizó para apuntar al repo nuevo y dejar pendientes las URLs de Render de la versión final; las URLs anteriores se conservan para el prototipo. La rama `dev-final-version` se anotó como propuesta aún no creada. No se creó ninguna rama ni se publicó código.

## Continuidad adicional del chat: repositorio final y plan de commits

### Decisiones confirmadas por el usuario

- El grupo creó un repositorio separado para la entrega final: `https://github.com/joaquinpelizzadelaorden/nexoNotarialFinal.git`. Se hizo un fork del repositorio del prototipo para conservar el prototipo y su despliegue.
- La rama de integración que se presentará es `dev`; no usar `dev-final-version`. La entrega productiva se integraría a `main` después de revisar `dev`.
- No publicar los cambios desde Codex ni hacer push remoto. El usuario había autorizado considerar el upload antes, pero su instrucción explícita posterior fue no subir cambios; respetarla hasta que la cambie.
- Las URLs finales indicadas por el usuario son las mismas del prototipo. El tablero ya fue compartido con los docentes. El DER ya está hecho y su enlace está en la plantilla del prototipo/final.
- El trabajo se hizo entre todos. El reparto de commits es una propuesta para dejar un historial trazable, no una afirmación de autoría exclusiva. Cada commit debe usar la identidad Git real de quien lo realiza.
- El usuario aclaró que no necesita subir ninguno de los documentos que están en `docs/`. Mantener `docs/` fuera de los commits de entrega. El plan y este contexto son archivos internos de continuidad, no entregables.
- El usuario pidió un plan con una parte funcional por commit, referencias a archivos y líneas en vez de copiar el código dentro del plan, commits ordenados en bloques consecutivos por persona, y la asignación explícita de cada commit a una rama funcional.

### Convención de ramas acordada

Usar el patrón que existe en el repositorio del prototipo: `feature/<funcionalidad>`, creadas desde `dev` y fusionadas a `dev` por PR. No crear ramas por nombres de alumnos. Ramas propuestas para la versión final:

- `feature/database-domain`
- `feature/server-composition`
- `feature/auth-session-security`
- `feature/document-api`
- `feature/web-interface`
- `feature/e2e-testing`
- `feature/deployment`
- `feature/project-tooling`

La propuesta de plan distribuye 37 commits en bloques consecutivos: Andy Moore (1–9), Augusto Fedigatti (10–18), Iñaki Urdampilleta (19–28), Joaquin Pelizza (29–37). Los últimos nueve commits son de Joaquin, de modo que él cierra la secuencia. La autoría se registra en los commits; las ramas se distinguen por funcionalidad.

Mapa funcional de commits del plan:

- `feature/database-domain`: 1, 2, 10, 19, 29.
- `feature/server-composition`: 11.
- `feature/auth-session-security`: 3, 12, 13, 14, 15, 30, 31.
- `feature/document-api`: 8, 9, 20, 21, 22.
- `feature/web-interface`: 23, 24, 25.
- `feature/e2e-testing`: 4, 16, 17, 18, 26, 27, 28.
- `feature/deployment`: 5, 6, 7.
- `feature/project-tooling`: 32, 33, 34, 35, 36, 37.

### Documento de plan y estado local

- El detalle actualizado está en `docs/plan_commits_NO_SUBIR.md`. Aunque reside en `docs/`, el usuario pidió que no se suba ningún documento de esa carpeta. No agregarlo al staging ni al remoto.
- El plan no contiene código pegado; identifica rutas y líneas de los cambios, e indica el uso de `git add -p` para separar hunks cuando un archivo participa en commits distintos.
- La última revisión encontró que el plan pasa `npx prettier --check` y está sin trackear junto con otros archivos locales. No se hicieron commits ni pushes durante esta secuencia.
- El árbol de trabajo contiene cambios de aplicación y archivos nuevos pendientes; no usar `git add .`. Excluir `.env`, secretos, el DER, `CONTEXTO_CONTINUIDAD_CODEX.md`, la plantilla de prototipo y todos los documentos de `docs/` de los commits de entrega.
- El plan atribuye cambios puntuales de API a los endpoints de roles, estadísticas mensuales y actualización de etiquetas. No atribuir como aporte nuevo el CRUD que ya existía en la base del prototipo.

### Datos de Render comentados en el chat

El usuario compartió que administra Render y mostró el Static Site `nexo-notarial-frontend`, servicio `srv-dc6ttaom7kps73apm3k0`, conectado al repositorio/servicio `joacopelizza/nexoNotarial`, rama `main`, commit `330f3ad`, estado Live y URL `https://nexo-notarial-frontend.onrender.com`. El usuario indicó que solicitó un enlace de acceso usando el correo `joaquinpelizzayt@gmail.com`; el correo `demo@example.test` corresponde a la demo. También reportó que, tras iniciar sesión, la página intercambiaba el nombre y correo de perfil (mostraba su correo como nombre y `demo@example.test` como correo). No asumir que esto se corrigió ni que Render desplegó los cambios locales: Render despliega lo que se publica en la rama vinculada.

### Cómo continuar

1. Mantener como objetivo el repo final `nexoNotarialFinal`, con `dev` para integración y las ramas funcionales anteriores.
2. Antes de preparar o ejecutar commits, revisar el plan local y el estado actual del árbol. La lista es una propuesta de reparto; actualizarla si el grupo cambia integrantes, autorías o alcance.
3. Si el usuario pide publicar en el futuro, verificar primero qué remoto y rama están activos. No publicar ahora por las instrucciones vigentes.
4. No asumir que cada rama remota funcional ya existe en el repo final; el plan solo propone nombres. Confirmar su existencia cuando se vaya a crear o usar, sin hacer push sin autorización actual.
