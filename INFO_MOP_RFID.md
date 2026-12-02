# INFO_MOP_RFID.md — Insumo para MOP de instalación (Frontend RFID)

> Documento técnico de levantamiento. Cada dato cita su fuente como `ruta/archivo:línea`.
> Las deducciones se marcan con **[SUPUESTO]**. Los datos ausentes se marcan como **`NO ENCONTRADO — requiere confirmación manual`**.
> Los secretos aparecen redactados con `<PLACEHOLDER>`; se indica el archivo donde vive el valor real.

---

## 1. Identificación

| Dato | Valor | Fuente |
|---|---|---|
| Nombre del repositorio | `rfid-monitor` | `package.json:2` |
| Versión declarada (package) | `0.1.0` | `package.json:3` |
| Versión visible en UI | `v2.0` ("DBPERU RFID Systems · v2.0") | `app/rfid/RFIDMonitor.tsx:231`, `app/tags/page.tsx:603` |
| Remoto (origin) | `https://github.com/BannedForMacros/RFID` (fetch y push) | `git remote -v` |
| Rama actual | `master` | `git branch --show-current` |
| Último commit | `795222b` — "implemtancion de alertas2" | `git log -1` |
| Fecha último commit | `2026-07-03 12:25:56 -0500` | `git log -1 --format=%ci` |
| Tags / releases | Ninguno (no hay tags en el repo) | `git tag` (salida vacía) |
| Autor(es) | `BannedForMacros <cjrmac0706@gmail.com>` — 54 commits (único autor) | `git shortlog -sne` |
| Título de la aplicación | "RFID Monitor — DBPERU" | `app/layout.tsx:17` |

> **Nota de estado del árbol de trabajo:** al iniciar el levantamiento había cambios sin commitear en `app/components/rfid/ReaderTabs.tsx`, `app/context/AppContext.tsx` y `app/services/rfidService.ts` (git status inicial). El MOP debe partir de un commit limpio y confirmado, no del árbol de trabajo local.

---

## 2. Objetivo funcional

Aplicación web (frontend) para **monitorear lectores RFID en tiempo real y validar la recepción de mercadería** contra un maestro de tags registrados. El operador conecta uno o varios lectores RFID (identificados por IP), inicia la lectura en vivo y ve aparecer los tags (EPC) detectados por cada antena; además puede dar de alta/editar tags, administrar lectores y antenas, y ejecutar una "validación de recepción" que compara lo leído físicamente contra lo que debería estar presente.

- **Qué se rastrea:** *tags/etiquetas RFID* asociados a artículos de inventario (cada tag tiene `codProducto`, `codBarra`, `codManual`, `descripcion`). Fuente de las entidades: `types/rfid.ts:12-19` (`TagRegistro`), `types/rfid.ts:2-9` (`Tag` de lectura en vivo).
- **Quién lo consume:** operadores de almacén/despacho que trabajan con lectores RFID. Deducido de los nombres de antenas de ejemplo: "Puerta entrada", "Puerta salida", "Faja despacho" (`app/lib/mockApi.ts:16-18`) y readers "Reader Almacén" / "Reader Despacho" (`app/lib/mockApi.ts:12-13`). **[SUPUESTO]** en cuanto al perfil exacto de usuario; el código no define roles.
- **Es un frontend puro:** toda la lógica de negocio, base de datos y comunicación con el hardware vive en un **backend externo** (ver §3). Este repositorio solo contiene la interfaz.

---

## 3. Arquitectura

### 3.1 Diagrama textual

```
┌─────────────┐     HTTPS      ┌──────────────────────┐    HTTP/red    ┌───────────────┐
│  Navegador  │ ───────────▶  │  Frontend Next.js    │                │               │
│  (operador) │               │  (este repositorio)  │                │               │
│             │ ◀───────────  │  next start :3000    │                │               │
└─────────────┘   HTML/JS     └──────────┬───────────┘                │               │
                                          │                            │               │
                                          │  fetch() HTTPS             │               │
                                          │  header X-Auth-Token       │               │
                                          ▼                            │               │
                              ┌───────────────────────────┐           │               │
                              │  API BACKEND RFID          │  red LAN  │  LECTOR RFID  │
                              │  /api/Rfid/*               │ ────────▶ │  (hardware,   │
                              │  (túnel ngrok en .env.local)│ ◀──────── │   por IP)     │
                              └───────────────────────────┘           └───────────────┘
```

**Punto crítico sobre la cadena de lectura:** el lector RFID **NO** se conecta al navegador. El navegador nunca habla con el hardware. La lectura de un tag llega así:

1. El frontend pide al backend conectar el lector: `POST /api/Rfid/connect_M` con `{ ipreader: ip }` (`app/services/rfidService.ts:60-64`, endpoint en `app/config/api.ts:8`).
2. El backend abre la sesión contra el hardware por su IP (el hardware puede tardar; hay timeout de 12 s en `app/services/rfidService.ts:64`).
3. El frontend hace **polling por HTTP** en un bucle continuo: `POST /api/Rfid/listaActualizaLecturas` con `{ ope: 1, tagid: "", ipreader, antenas: [...] }` (`app/services/rfidService.ts:118-123`, endpoint en `app/config/api.ts:11`). El bucle repite lectura + espera de **50 ms** indefinidamente mientras `polling` esté activo (`app/context/AppContext.tsx:407-411`; también `app/hooks/useRfidPolling.ts:94-98`).
4. La respuesta (array de tags) actualiza la tabla en pantalla.

> **Tecnologías de lectura directa de hardware buscadas y NO encontradas:** no se usa `WebSocket`/`ws://`, `navigator.serial` (Web Serial), `WebUSB`, `WebHID`, ni emulación de teclado. La verificación por búsqueda en todo el código no arrojó coincidencias. **Toda la lectura es polling HTTP hacia el backend.** Cadena de hardware→backend: `NO ENCONTRADO` en este repositorio (vive en el backend, fuera de alcance).

### 3.2 Backend del que depende

| Aspecto | Valor | Fuente |
|---|---|---|
| Variable de la URL base | `NEXT_PUBLIC_API_BASE_URL` | `app/config/api.ts:3` |
| Valor por defecto (fallback en código) | `https://localhost:7019` | `app/config/api.ts:3` |
| Valor real configurado (redactado) | `https://<NGROK_HOST>.ngrok-free.dev` | `.env.local:3` (el valor real vive ahí) |
| ¿Build-time o runtime? | **Build-time** (prefijo `NEXT_PUBLIC_`, se incrusta en el bundle) | `app/config/api.ts:3` |
| Prefijo de rutas de API | `/api/Rfid/...` | `app/config/api.ts:5-22` |
| Autenticación de la API | Header `X-Auth-Token: <token>` | `app/config/api.ts:31-40` |
| Header adicional obligatorio | `ngrok-skip-browser-warning: true` (para saltar la advertencia de ngrok) | `app/config/api.ts:34`, `app/services/rfidService.ts:13` |

Endpoints reales del backend usados (todos relativos a la URL base):

| Función | Método | Endpoint | Fuente |
|---|---|---|---|
| Generar token | POST | `/api/Rfid/generate-token?dias=<n>` | `app/config/api.ts:7` |
| Conectar lector | POST | `/api/Rfid/connect_M` | `app/config/api.ts:8` |
| Desconectar lector | POST | `/api/Rfid/disconnect_m?ip=<ip>` | `app/config/api.ts:9` |
| Estado de instancias activas | GET | `/api/Rfid/status` | `app/config/api.ts:10` |
| Lista/actualiza lecturas | POST | `/api/Rfid/listaActualizaLecturas` | `app/config/api.ts:11` |
| Mantenimiento de tags | POST | `/api/Rfid/ManteRegistroTag` | `app/config/api.ts:14` |
| Mantenedor de readers | POST | `/api/Rfid/MantenedorReader` | `app/config/api.ts:17` |
| Mantenedor de antenas | POST | `/api/Rfid/MantenedorAntenas` | `app/config/api.ts:18` |
| Validación de recepción | POST | `/api/Rfid/ValidaRecepcion` | `app/config/api.ts:21` |

> **[SUPUESTO]** El backend es un servicio ASP.NET Core: la URL de fallback `https://localhost:7019` es el puerto típico de desarrollo de ASP.NET y las rutas usan PascalCase (`/api/Rfid/...`). No hay código del backend en este repo para confirmarlo.

### 3.3 Estado global, caché y almacenamiento en navegador

| Mecanismo | Qué guarda | Clave / detalle | Fuente |
|---|---|---|---|
| React Context | Estado global de la app (config, token, logs, readers, estados de lectores, polling) | `AppProvider` | `app/context/AppContext.tsx:107-474` |
| `localStorage` | Configuración global (URL base, días de token, modo simulación) | clave `rfid_globalConfig` (JSON) | `app/context/AppContext.tsx:118-135` |
| `localStorage` | Token de autenticación | clave `rfid_token` (texto plano) | `app/context/AppContext.tsx:124-143` |
| Memoria (no persistente) | Tags leídos, logs (máx. 80 entradas), estados de conexión | Se pierden al recargar | `app/context/AppContext.tsx:150`, `types/rfid.ts:148-155` |
| `sessionStorage` / IndexedDB | No se usan | — | Búsqueda sin coincidencias |

> **Riesgo de seguridad (ver §13):** el token se guarda en `localStorage` en texto plano y es legible por cualquier script de la página.

---

## 4. Stack y dependencias

| Componente | Valor | Fuente |
|---|---|---|
| Framework | **Next.js 16.1.6** (App Router) | `package.json:13` |
| Librería UI base | React 19.2.3 / React-DOM 19.2.3 | `package.json:14-15` |
| Bundler | Next.js integrado (no hay `webpack.config`/`vite.config`; `next.config.ts` está vacío) | `next.config.ts:3-5` |
| Lenguaje | TypeScript ^5 (target ES2017) | `package.json:26`, `tsconfig.json:3` |
| Estilos | Tailwind CSS ^4 vía PostCSS | `package.json:19,25`, `postcss.config.mjs` |
| Versión de Node requerida (`engines`) | **`NO ENCONTRADO`** — no hay campo `engines` en `package.json` | `package.json` (ausente) |
| Versión de npm requerida | **`NO ENCONTRADO`** — no declarada | `package.json` (ausente) |
| Node sugerido (indirecto) | `@types/node` `^20` → **[SUPUESTO]** Node 20.x | `package.json:20` |
| Lockfile | `package-lock.json` (npm) — presente; no hay `yarn.lock` ni `pnpm-lock.yaml` | `ls` del repo |

### Dependencias de producción

| Paquete | Versión (package.json) | Uso | Fuente |
|---|---|---|---|
| `next` | `16.1.6` | Framework, router, servidor | `package.json:13` |
| `react` | `19.2.3` | UI | `package.json:14` |
| `react-dom` | `19.2.3` | Render DOM | `package.json:15` |
| `lucide-react` | `^1.0.1` | Iconos | `package.json:12` |
| `sweetalert2` | `^11.26.25` | Diálogos de confirmación (eliminar) | `package.json:16`, `app/lib/alerts.ts:2` |

### Dependencias de desarrollo

| Paquete | Versión | Fuente |
|---|---|---|
| `typescript` | `^5` | `package.json:26` |
| `@types/node` | `^20` | `package.json:20` |
| `@types/react` / `@types/react-dom` | `^19` | `package.json:21-22` |
| `tailwindcss` / `@tailwindcss/postcss` | `^4` | `package.json:19,25` |
| `eslint` / `eslint-config-next` | `^9` / `16.1.6` | `package.json:23-24` |

- **Router:** integrado en Next.js (file-based App Router). No hay librería de router externa.
- **HTTP:** `fetch` nativo del navegador (no axios). Fuente: todos los servicios en `app/services/*.ts`.
- **Estado:** React Context + hooks nativos (no Redux/Zustand). Fuente: `app/context/AppContext.tsx`.

---

## 5. Prerrequisitos

| Requisito | Detalle | Fuente |
|---|---|---|
| Node.js | **[SUPUESTO] 20.x LTS** (por `@types/node ^20`; sin `engines` declarado — confirmar con el desarrollador) | `package.json:20` |
| npm | Compatible con `package-lock.json` v3 → **[SUPUESTO] npm 9+** | lockfile |
| Puerto de la app | **3000** (default de `next start` / `next dev`) | `README.md:17` |
| Runtime en servidor | **Node.js (SSR).** Next.js sin `output: 'export'` **requiere un servidor Node** (`next start`), NO se sirve como estáticos sueltos. Ver §7 y §8. | `next.config.ts:3-5` (sin `output`) |
| Conectividad saliente | El **navegador del operador** debe alcanzar la URL base de la API (`.env.local:3`) por HTTPS. La lectura es navegador→backend directo. | `app/services/rfidService.ts:9-16` |
| Host:puerto de la API | `https://<NGROK_HOST>.ngrok-free.dev` (443) — valor real en `.env.local:3`; fallback `https://localhost:7019` | `app/config/api.ts:3`, `.env.local:3` |
| CORS en el backend | El backend **debe** permitir el origen del frontend y los headers `X-Auth-Token`, `Content-Type`, `ngrok-skip-browser-warning`. Las peticiones salen del navegador. | `app/config/api.ts:31-39` |
| Navegadores soportados | Navegador moderno con `fetch`, `AbortController`, `AbortSignal.timeout`, `localStorage`, `btoa`. Versión mínima exacta: **`NO ENCONTRADO`** (no hay `browserslist`). | `app/services/rfidService.ts:6,101` |
| Web Serial / WebUSB / WebHID | **No aplica.** La lectura no usa APIs de hardware del navegador, por lo que **NO** se exige HTTPS/localhost por ese motivo (ver §3.1). | Búsqueda sin coincidencias |
| Drivers / agente del lector | **No requeridos en el equipo del usuario.** El hardware lo maneja el backend por red, no el navegador. | `app/services/rfidService.ts:49-77` |

> **Nota HTTPS:** aunque las APIs de hardware no lo exigen, la URL base configurada es HTTPS (`.env.local:3`). Si se sirve el frontend por HTTP y la API por HTTPS (o viceversa), habrá bloqueo por *mixed content* en el navegador. Servir frontend y API de forma coherente.

---

## 6. Variables de entorno

| Variable | Archivo | ¿Obligatoria? | Formato / ejemplo redactado | Descripción | Build-time o runtime |
|---|---|---|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | `.env.local:3` | No estrictamente (hay fallback), pero **sí en la práctica** | `https://<NGROK_HOST>.ngrok-free.dev` | URL base del backend RFID. Si no se define, usa el fallback `https://localhost:7019`. | **Build-time** |

- Es la **única** variable de entorno del proyecto. Verificación: la búsqueda de `process.env`, `NEXT_PUBLIC_`, `import.meta.env`, `VITE_` y `REACT_APP_` en todo el código solo arroja `process.env.NEXT_PUBLIC_API_BASE_URL` en `app/config/api.ts:3`.
- No existe `.env.example` en el repositorio (confirmado por listado). El único archivo de entorno versionado/presente es `.env.local`. Nota: `.gitignore:34` ignora `.env*`, por lo que `.env.local` normalmente **no** viaja en el repositorio git — debe entregarse por separado (ver §7).

> ⚠️ **CRÍTICO — variable build-time.** `NEXT_PUBLIC_API_BASE_URL` lleva el prefijo `NEXT_PUBLIC_`, por lo que Next.js **la incrusta en el bundle de JavaScript durante `npm run build`**. Consecuencias operativas:
> - Cambiar la URL de la API **exige recompilar (`npm run build`) y volver a desplegar.** NO basta con editar `.env.local` y reiniciar el servicio.
> - El valor queda **visible para cualquier usuario** que inspeccione el JavaScript del sitio (es público por diseño). No poner secretos ahí.
> - El comentario en `.env.local:1-2` dice "Si el túnel ngrok cambia, actualiza SOLO esta línea y reinicia el dev server" — esto es válido **solo en desarrollo (`next dev`)**. En producción (build ya compilado) reiniciar NO recarga la variable; hay que rebuild.

---

## 7. Entregables

| Artefacto | Nombre real | Fuente / nota |
|---|---|---|
| Código fuente | Todo el repo excepto lo ignorado | `.gitignore` |
| Lockfile | `package-lock.json` | raíz del repo |
| `.env.example` | **`NO ENCONTRADO`** — no existe. Debe entregarse el `.env.local` con `NEXT_PUBLIC_API_BASE_URL` por canal seguro. | `.gitignore:34` ignora `.env*` |
| Carpeta de build compilada | **`.next/`** (salida de `next build`) | `.gitignore:17` (`/.next/`) |
| Config del servidor web | **`NO ENCONTRADO`** — no hay `nginx.conf`, `Dockerfile`, `docker-compose`, `vercel.json`, `netlify.toml`, ni `.htaccess`. Debe redactarse en el MOP (ver §8). | Listado del repo |
| CI/CD | **`NO ENCONTRADO`** — no hay `.github/`, `.gitlab-ci.yml`, `Jenkinsfile`, etc. | Listado del repo |

- **Tamaño aproximado:** `NO ENCONTRADO — requiere confirmación manual` (depende del `node_modules` instalado y del build; no medible desde el código).
- **Método de entrega:** `NO ENCONTRADO — requiere confirmación manual` (no hay pipeline ni instrucciones de despliegue en el repo).
- **Instalación offline (sin `registry.npmjs.org`):** se requiere trasladar la carpeta `node_modules` completa o un mirror/cache de npm, ya que `npm ci` descarga de internet. El repo no incluye `node_modules` (`.gitignore:4`) ni un cache offline. `NO ENCONTRADO` un procedimiento offline definido — requiere confirmación manual.

---

## 8. Pasos de instalación

> Comandos reales del proyecto tomados de `package.json:5-10`: `next dev`, `next build`, `next start`, `eslint`.
> **[SUPUESTO]** Todo lo relativo a nginx / reverse proxy: NO existe config de servidor en el repo; los ejemplos de nginx son plantilla a validar.

**Paso 0 — Respaldo previo (si es reinstalación)**
- Qué hace: preserva build y config actuales para rollback (ver §10).
```bash
cp -r .next .next.bak.$(date +%F) 2>/dev/null || true
cp .env.local .env.local.bak.$(date +%F) 2>/dev/null || true
```
- Salida esperada: se crean copias `.bak`. · Tiempo: <1 min · Admin: no.

**Paso 1 — Obtener el código**
```bash
git clone https://github.com/BannedForMacros/RFID.git
cd RFID
git checkout master
```
- Salida esperada: repo clonado en rama `master`, último commit `795222b`. · Tiempo: 1–2 min · Admin: no.

**Paso 2 — Instalar dependencias (reproducible)**
```bash
npm ci
```
- Qué hace: instala exactamente lo del `package-lock.json`. · Salida esperada: `node_modules/` creado sin errores. · Tiempo: 1–3 min (con internet) · Admin: no.
- Nota: usar `npm ci` (no `npm install`) para respetar el lockfile.

**Paso 3 — Configurar el `.env` ANTES del build (build-time, ver §6)**
```bash
# Crear/editar .env.local en la raíz:
# NEXT_PUBLIC_API_BASE_URL=https://<NGROK_HOST>.ngrok-free.dev
```
- Qué hace: fija la URL del backend que quedará **incrustada en el bundle**. · Salida esperada: `.env.local` con la línea correcta. · Tiempo: <1 min · Admin: no.
- ⚠️ Este paso debe ir **antes** del Paso 4. Si se hace después, el build tendrá la URL equivocada.

**Paso 4 — Compilar**
```bash
npm run build
```
- Qué hace: genera la carpeta `.next/` optimizada, con la URL de la API incrustada. · Salida esperada: "Compiled successfully" y resumen de rutas (`/`, `/rfid`, `/tags`, `/mantenedor`, `/validation`). · Tiempo: 1–3 min · Admin: no.

**Paso 5 — Arrancar el servidor de producción (Node)**
```bash
npm run start   # equivale a: next start  (escucha en :3000)
```
- Qué hace: levanta el servidor Next.js. · Salida esperada: "Ready on http://localhost:3000". · Tiempo: <1 min · Admin: no (sí, si el puerto <1024).
- **[SUPUESTO]** Para producción real conviene un gestor de procesos (pm2/systemd) que reinicie `next start` tras caídas o reinicio del servidor. No hay configuración de esto en el repo → definir en el MOP.

**Paso 6 — Publicar detrás de un reverse proxy (recomendado)**

Como Next.js **no** está en modo export estático (`next.config.ts:3-5` sin `output: 'export'`), **no se copian archivos a un docroot de nginx**. Se ejecuta `next start` y nginx hace de reverse proxy hacia `:3000`:

```nginx
# [SUPUESTO] — plantilla, no existe en el repo
server {
    listen 443 ssl;
    server_name <DOMINIO>;
    # ... certificados ...
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
- Admin: sí (config de nginx + recarga). · Tiempo: 5–15 min.

> **Sobre la regla de reescritura del router (try_files):**
> El router es **modo history** (App Router de Next.js; no hay hash routing). **PERO** con `next start` el propio servidor Next resuelve todas las rutas internas (`/rfid`, `/tags`, `/mantenedor`, `/validation`), por lo que **NO se necesita `try_files ... /index.html`**: eso aplica solo a un export estático servido directamente por nginx. Con reverse proxy a `next start`, recargar (F5) una ruta profunda funciona sin regla extra.
> **Solo si en el futuro se compila con `output: 'export'`** (que hoy **NO** está configurado — `next.config.ts:3-5`), habría que servir estáticos y añadir el fallback SPA. Ese escenario es hipotético hasta que se cambie la config.
>
> **`base` / `basePath`:** el sitio cuelga de la raíz `/`. No hay `basePath` configurado (`next.config.ts:3-5` vacío). La ruta `/` redirige a `/rfid` (`app/page.tsx:4`).

**Tiempo total estimado:** 10–25 min (según red y reverse proxy).
**Indisponibilidad:** en una reinstalación, hay indisponibilidad durante el reinicio del proceso `next start` (segundos). El backend y los lectores no se ven afectados por este despliegue (ver §11).

---

## 9. Verificación

**Estado esperado de los servicios:** proceso `next start` escuchando en `:3000`; reverse proxy respondiendo en el dominio; backend RFID accesible desde el navegador.

| Método | URL | Respuesta esperada |
|---|---|---|
| GET (navegador) | `https://<DOMINIO>/` | Redirige a `/rfid` (`app/page.tsx:4`) |
| GET (navegador) | `https://<DOMINIO>/rfid` | Carga "RFID Monitor" (Lectura en Vivo) |
| GET (navegador) | `https://<DOMINIO>/tags` | Carga "Mantenimiento de Tags" |
| GET (navegador) | `https://<DOMINIO>/mantenedor` | Carga "Mantenedor" (readers + antenas) |
| GET (navegador) | `https://<DOMINIO>/validation` | Carga "Validación de Recepción" |
| GET | `http://127.0.0.1:3000` | "Ready" / HTML de la app (prueba local del proceso Node) |

**Checks adicionales obligatorios:**

1. **Verificar que el bundle apunta a la API correcta (build-time).** Buscar la URL dentro de los archivos compilados:
```bash
grep -ro "ngrok-free.dev" .next/ | head    # o el host real esperado
grep -rn "localhost:7019" .next/ | head     # NO debería aparecer si se configuró bien
```
   Debe encontrarse el host de la API correcto y **no** el fallback `localhost:7019`.

2. **Recarga profunda (prueba de routing).** Abrir `https://<DOMINIO>/validation`, pulsar **F5**. Debe recargar la vista, **no** dar 404. (Con `next start` esto funciona nativamente; si diera 404 es señal de que se sirvió como estático sin fallback SPA.)

3. **Consola del navegador (F12) sin errores.** No debe haber errores de **CORS** ni de red hacia la API. Un fallo de CORS indica que el backend no permite el origen del frontend (ver §5).

4. **Prueba funcional end-to-end (lectura real de un tag):**
   1. En `/rfid`, abrir **Configuración** (engranaje). Poner la URL base de la API y pulsar **🔑 Generar** (token). Debe aparecer "Token activo" (`app/components/ConfigModal.tsx:159-176`).
   2. En la barra de lectores, seleccionar un reader y pulsar **Conectar Reader**. El estado debe pasar a "Conectado"/"Leyendo" (`app/components/rfid/ReaderTabs.tsx:120,141`).
   3. Pulsar **INICIAR LECTURA EN TIEMPO REAL** (`app/components/rfid/ControlBar.tsx:35`).
   4. Pasar un tag físico frente a una antena del lector. En pocos segundos debe aparecer una fila en la tabla "Lecturas" con su EPC y la antena (`app/components/rfid/TagTable.tsx:148-231`); los nuevos se marcan "nuevo".
   - Si aparece la fila con el EPC → la cadena navegador→backend→lector→UI funciona.

---

## 10. Rollback

- **Qué se respalda antes (ver §8 Paso 0):** carpeta `.next` anterior, `.env.local` anterior y (si se tocó) la config del reverse proxy.
- **Procedimiento:**
```bash
# 1. Detener el proceso nuevo
#    (pm2 stop <app>  /  systemctl stop <servicio>  / matar el next start)

# 2. Restaurar build y env anteriores
rm -rf .next && mv .next.bak.<FECHA> .next
mv .env.local.bak.<FECHA> .env.local

# 3. (Si se cambió la URL) recompilar con la env anterior — el build es build-time
npm ci && npm run build

# 4. Rearrancar
npm run start
```
- Alternativa por git: `git checkout <commit_anterior>` y repetir `npm ci && npm run build && npm start`.
- **Tiempo estimado:** 5–10 min (más si requiere rebuild).
- **Punto de no retorno:** cualquier **operación de datos hecha desde la UI durante la ventana** (alta/edición/borrado de tags, readers o antenas) impacta la base de datos del backend y **no** se revierte con el rollback del frontend (el frontend no tiene base de datos). Ver §11.

---

## 11. Impacto

**Qué se toca:**
- Solo el **frontend**: proceso `next start`, carpeta `.next`, `.env.local` y (si aplica) config del reverse proxy.

**Qué NO se toca (explícito):**
- **El backend NO se modifica.** Este repo no despliega backend (no hay código de servidor de API aquí).
- **La base de datos NO se toca por la instalación.** El frontend no tiene BD; solo consume la API. (Ojo: el *uso* de la app sí escribe datos vía API — ver §10 punto de no retorno.)
- **Los lectores RFID NO se tocan.** No se instalan drivers ni firmware; el hardware lo gobierna el backend.

**¿Requiere reiniciar otros servicios?** No necesariamente; solo el proceso del frontend. El backend y los lectores siguen operando durante el despliegue del frontend.

**Riesgos:**
- Build con URL de API equivocada (variable build-time) → la app apunta al backend incorrecto. Mitigar con el check §9.1.
- CORS mal configurado en el backend → la app carga pero no obtiene datos.
- *Mixed content* si frontend y API difieren en http/https (ver §5).

---

## 12. Operación post-instalación

- **Arranque tras reinicio del servidor:** `npm run start` (`next start`, :3000). No hay unit systemd/pm2 en el repo → **[SUPUESTO]** configurar un gestor de procesos para autoarranque. `NO ENCONTRADO` una configuración de arranque persistente en el repositorio.
- **Logs:**
  - La app tiene un **log de eventos en pantalla** (modal "Log de eventos", máx. 80 entradas, en memoria, se pierde al recargar) — `app/context/AppContext.tsx:148-152`, `app/components/rfid/Navbar.tsx:102-111`.
  - Errores técnicos también van a la **consola del navegador** (F12).
  - **No hay logging del lado servidor** definido en el repo salvo la salida estándar de `next start`. `NO ENCONTRADO` un sistema de logs centralizado.
- **Monitoreo:** `NO ENCONTRADO — requiere confirmación manual` (no hay health-check ni endpoint de estado propio del frontend).
- **Procedimiento de actualización futura:**
```bash
git pull            # traer cambios
npm ci              # sincronizar dependencias con el lockfile
# (revisar .env.local si cambió la URL de la API)
npm run build       # RECOMPILAR — obligatorio si cambió cualquier NEXT_PUBLIC_*
npm run start       # o reiniciar el gestor de procesos
```
  > Recordatorio: **todo cambio de `NEXT_PUBLIC_API_BASE_URL` exige `npm run build` nuevamente** (build-time). Reiniciar el servicio sin rebuild NO aplica el cambio.

---

## 13. Huecos y riesgos

### Todo lo marcado `NO ENCONTRADO`
- Versión exacta de **Node/npm** (`engines` ausente) — `package.json`.
- **`.env.example`** ausente.
- Config de **servidor web / Docker / CI/CD / nginx** ausente.
- **Versión mínima de navegador** (sin `browserslist`).
- **Tamaño del build, método de entrega, procedimiento offline.**
- **Cadena hardware→backend** (fuera de este repo).
- **Monitoreo / logging de servidor / autoarranque persistente.**

### Preguntas concretas para cerrar el MOP
1. ¿Qué versión de **Node.js** valida el equipo de desarrollo (18, 20, 22)?
2. ¿El despliegue objetivo usa **`next start` detrás de nginx** o se espera un **export estático**? (Hoy el código apunta a `next start`.)
3. ¿La **URL de la API** en producción será el túnel ngrok actual o un dominio fijo? (Impacta el build-time.)
4. ¿Qué **gestor de procesos** (pm2/systemd/IIS/otro) y qué **dominio/HTTPS** se usarán?
5. ¿El backend ya tiene **CORS** habilitado para el origen del frontend de producción?
6. ¿Hay requisitos de **instalación offline** (sin acceso a npmjs.org)?
7. ¿Existe un procedimiento de **autenticación de usuario**? (Ver abajo: no hay login de usuarios en el frontend.)

### Malas prácticas / riesgos de seguridad detectados
- **Token en `localStorage` en texto plano** (`app/context/AppContext.tsx:124-143`): accesible por cualquier script (riesgo ante XSS). Considerar cookie httpOnly gestionada por el backend.
- **Variables `NEXT_PUBLIC_*` son públicas:** `NEXT_PUBLIC_API_BASE_URL` queda visible en el bundle. Hoy solo contiene la URL del backend (no es un secreto crítico), pero **no** debe añadirse ninguna credencial/secreto con ese prefijo. Fuente: `app/config/api.ts:3`.
- **Sin autenticación de usuarios en el frontend:** no hay pantalla de login, ni guards de ruta, ni roles. Cualquiera que llegue a la URL puede operar. El "token" es solo para hablar con la API (generado con un botón), no autentica personas. Fuentes: `app/components/rfid/Navbar.tsx:16-21` (rutas sin protección), ausencia de guards en las páginas.
- **Dependencias con rangos flexibles (`^`)**: `lucide-react`, `sweetalert2`, tipos y tooling usan `^` (`package.json:12,16,19-26`). El `package-lock.json` fija versiones; usar siempre `npm ci` para reproducibilidad.
- **Manejo de errores de red:** existe (timeouts y `try/catch` en `app/services/rfidService.ts:5-37`), pero el bucle de polling cada 50 ms puede saturar backend/red si hay muchos readers; los errores se registran pero el bucle continúa (`app/context/AppContext.tsx:398-401`).
- **Header `ngrok-skip-browser-warning`** hardcodeado (`app/config/api.ts:34`): revela que el backend se expone por ngrok; en producción con dominio propio es inocuo pero conviene revisarlo.

---

*Fin de INFO_MOP_RFID.md*
