# INFO_MANUAL_RFID.md — Insumo para manual de usuario (Sistema RFID)

> Documento para redactar un manual dirigido a un **usuario final sin conocimientos técnicos**.
> Tono simple, tuteando al usuario. Cada dato proviene del código real; las deducciones se marcan **[SUPUESTO]** y lo ausente como **`NO ENCONTRADO`**.

---

## 1. Público y roles

**Importante:** la aplicación **no tiene roles ni inicio de sesión de usuarios**. No hay pantalla de login, ni contraseñas de usuario, ni permisos por perfil. Cualquier persona que abra la dirección web puede usar todas las secciones. (Verificado: la barra de navegación muestra las mismas cuatro secciones a todos, sin control de acceso — `app/components/rfid/Navbar.tsx:16-21`; las páginas no tienen guardas de seguridad.)

| Rol | Qué puede ver | Qué puede hacer |
|---|---|---|
| Operador (único perfil existente) | Las 4 secciones: Lectura en Vivo, Mantenimiento de tags, Mantenedor de lectores/antenas, y Validación | Todo: conectar lectores, leer tags, registrar/editar/activar/desactivar tags, crear/editar/borrar lectores y antenas, y validar recepción |

> El "token" que aparece en Configuración **no** es un usuario ni una contraseña: es una clave técnica que la aplicación usa para hablar con el servidor. Se genera con un botón. (`app/components/ConfigModal.tsx:159-164`)

**Hueco:** si el cliente necesita distintos perfiles (por ejemplo, "solo lectura" vs "administrador"), hoy **no existen** — habría que confirmarlo (ver §8).

---

## 2. Requisitos previos del usuario

| Necesitas | Detalle |
|---|---|
| Un navegador de internet | Uno moderno y actualizado (Chrome, Edge o similar). La versión mínima exacta no está definida en el sistema — **`NO ENCONTRADO`**. **[SUPUESTO]** cualquier navegador actualizado de los últimos años sirve. |
| La dirección web del sistema | Te la entrega el área técnica (es la página donde abres la aplicación). |
| El lector RFID encendido y en la red | El lector **no se conecta a tu computadora por cable**. Se conecta a la **red** y el sistema lo ubica por su **dirección IP**. No necesitas instalar drivers ni conectar nada por USB. (`app/services/rfidService.ts:49-64`) |
| La dirección (IP) del lector | Ya viene configurada en la sección "Mantenedor". Si no aparece ningún lector, hay que registrarlo ahí primero. |
| Tags RFID para leer | Las etiquetas físicas que vas a pasar frente a las antenas. |
| Usuario y contraseña | **No aplica** — el sistema no pide iniciar sesión. |

**Permisos que pedirá el navegador:** ninguno especial. El sistema **no** pide acceso a puertos USB, Bluetooth ni al lector directamente (la lectura la hace el servidor, no tu navegador). Sí puede descargar archivos cuando exportas lecturas (CSV/TXT).

**¿Requiere HTTPS?** La dirección del servidor usa conexión segura (https). Abre la aplicación con la dirección que te den, tal cual, sin cambiarla. (`.env.local:3`)

---

## 3. Mapa de pantallas

Todas las pantallas están disponibles para cualquier usuario (no hay rol requerido). La dirección de inicio te lleva automáticamente a "Lectura en Vivo".

| Ruta | Nombre visible | Para qué sirve | Rol requerido |
|---|---|---|---|
| `/` | (Inicio) | Te redirige automáticamente a "Lectura en Vivo" | Ninguno |
| `/rfid` | **Lectura en Vivo** (RFID Monitor) | Conectar lectores y ver los tags que se leen en tiempo real | Ninguno |
| `/tags` | **Mantenimiento** | Registrar, editar, activar o desactivar los tags | Ninguno |
| `/mantenedor` | **Mantenedor** | Crear, editar y borrar lectores y sus antenas | Ninguno |
| `/validation` | **Validación** | Comparar lo que se lee físicamente contra lo que debería estar (recepción) | Ninguno |

Fuentes: `app/page.tsx:4`, `app/components/rfid/Navbar.tsx:16-21`, títulos en `app/rfid/RFIDMonitor.tsx`, `app/tags/page.tsx:254`, `app/mantenedor/page.tsx:330`, `app/validation/page.tsx:284`.

---

## 4. Flujos principales paso a paso

### Flujo A — Preparar el sistema (generar el token)
**Objetivo:** dejar el sistema listo para comunicarse con el servidor.
1. Arriba a la derecha, haz clic en el ícono de **engranaje** (Configuración).
2. Asegúrate de que el **Modo Simulación** esté **apagado** (para trabajar con lectores reales).
3. Elige los **días de validez** del token (por defecto 1).
4. Haz clic en **🔑 Generar**.
5. **Qué debes ver al terminar:** aparece un recuadro verde que dice "Token activo".

*(Fuente: `app/components/ConfigModal.tsx:105-176`.)*

### Flujo B — Conectar un lector y leer tags en vivo
**Objetivo:** ver en pantalla los tags que detecta un lector.
1. Ve a **Lectura en Vivo**.
2. En la fila de lectores, elige el lector que vas a usar (pestaña con su nombre e IP).
3. Haz clic en **Conectar Reader**. Espera a que el estado cambie a **Conectado** / **Leyendo**.
4. Haz clic en el botón grande **INICIAR LECTURA EN TIEMPO REAL**.
5. Pasa los tags frente a las antenas del lector.
6. **Qué debes ver al terminar:** las lecturas aparecen en la tabla, con su código (EPC), la antena y la hora. Los recién detectados se marcan como **"nuevo"**.

*(Fuentes: `app/components/rfid/ReaderTabs.tsx:129-153`, `app/components/rfid/ControlBar.tsx:35`, `app/components/rfid/TagTable.tsx:148-231`.)*

> Consejo: puedes filtrar por antena con los botones "Todas / [nombre de antena]" para ver solo lo leído por una antena. (`app/components/rfid/AntennaPanel.tsx:39-82`)

### Flujo C — Detener la lectura y desconectar
**Objetivo:** terminar la sesión de lectura.
1. Haz clic en **DETENER LECTURA** (el botón grande, ahora en rojo).
2. Si quieres, en el lector haz clic en **Desconectar**.
3. **Qué debes ver:** el estado del lector vuelve a "Desconectado" y la lectura se detiene.

*(Fuentes: `app/components/rfid/ControlBar.tsx:27`, `app/components/rfid/ReaderTabs.tsx:142-153`.)*

### Flujo D — Registrar un tag desde una lectura en vivo
**Objetivo:** dar de alta un tag que acabas de leer.
1. En la tabla de lecturas, en la fila del tag, haz clic en **REGISTRAR**.
2. Completa los datos: **Código de producto**, **Código de barra**, **Código manual** y **Descripción** (el ID del tag ya viene puesto).
3. Haz clic en **Registrar**.
4. **Qué debes ver:** un aviso de "registrado exitosamente" y el tag pasa a mostrar la etiqueta **"registrado"**.

*(Fuentes: `app/components/rfid/TagTable.tsx:218-226`, `app/components/rfid/TagRegistrationModal.tsx:46-77`.)*

### Flujo E — Mantenimiento de tags (registrar, editar, activar/desactivar)
**Objetivo:** administrar el listado de tags.
1. Ve a **Mantenimiento**.
2. Para crear uno nuevo: **Nuevo Tag** → completa el formulario → **Registrar**.
3. Para editar: haz clic en el ícono de **lápiz** en la fila del tag.
4. Para activar o desactivar uno: haz clic en su etiqueta de estado (verde = ACTIVO, rojo = INACTIVO).
5. Para activar/desactivar varios a la vez: usa **Activar Todos** / **Desactivar Todos**.
6. **Qué debes ver:** los cambios se reflejan al instante y aparece un aviso de confirmación.

*(Fuentes: `app/tags/page.tsx:113-228, 268-296`.)*

### Flujo F — Buscar y filtrar tags
**Objetivo:** encontrar un tag rápidamente.
1. En **Mantenimiento**, escribe en el buscador (busca por ID, descripción, código de producto o de barra).
2. Usa las tarjetas **Total / Activos / Inactivos** para filtrar por estado.
3. **Qué debes ver:** la tabla muestra solo lo que coincide.

*(Fuentes: `app/tags/page.tsx:96-110, 320-344`.)*

### Flujo G — Administrar lectores y antenas
**Objetivo:** dar de alta o cambiar lectores y sus antenas.
1. Ve a **Mantenedor**.
2. **Nuevo Reader** → escribe la **IP**, una **descripción** y el **estado** → **Registrar**.
3. Haz clic en la flecha de un lector para **desplegar sus antenas**.
4. **Nueva antena** → indica **número de antena**, **potencia (%)** y **descripción** → **Registrar**.
5. Para editar o borrar, usa los íconos de **lápiz** y **papelera**. Al borrar te pedirá confirmación.
6. **Qué debes ver:** el lector o la antena aparece/actualizado en la lista, con un aviso de confirmación.

*(Fuentes: `app/mantenedor/page.tsx:147-307, 559-685`.)*

### Flujo H — Validar recepción
**Objetivo:** confirmar que todo lo que debería llegar, efectivamente se leyó.
1. Ve a **Validación**.
2. Arriba a la derecha, elige el **lector**.
3. Haz clic en **Iniciar**. El sistema conecta el lector y empieza a validar en vivo (aparece la etiqueta **EN VIVO**).
4. Pasa la mercadería con sus tags por las antenas.
5. Observa las tarjetas: **Activos Esperados**, **Encontrados**, **Faltantes**, **Total Leídos** y **No Pertenece**. Haz clic en una tarjeta para ver ese grupo en la tabla.
6. Cuando termines, haz clic en **Detener**. Usa **LIMPIAR** para vaciar la vista.
7. **Qué debes ver:** cada tag leído aparece como **SÍ** (encontrado) o **NO**; los faltantes se listan aparte.

*(Fuentes: `app/validation/page.tsx:182-234, 373-419, 490-556`.)*

### Flujo I — Exportar lecturas
**Objetivo:** guardar las lecturas en un archivo.
1. En **Lectura en Vivo**, sobre la tabla, haz clic en **CSV** o en **TXT**.
2. **Qué debes ver:** se descarga un archivo `lecturas_rfid_...csv` (o `.txt`) con las lecturas.

*(Fuentes: `app/components/rfid/TagTable.tsx:85-98`, `app/hooks/useDownload.ts:34-82`.)*

### Flujo J — Ver el registro de eventos (log)
**Objetivo:** revisar qué ha pasado en la sesión.
1. Arriba a la derecha, haz clic en el ícono de **lista/portapapeles**.
2. **Qué debes ver:** una lista de mensajes de lo ocurrido (conexiones, lecturas, errores). Se borra al recargar la página.

*(Fuentes: `app/components/rfid/Navbar.tsx:102-111`, `app/context/AppContext.tsx:148-152`.)*

### Cerrar sesión
**No aplica.** El sistema no tiene inicio ni cierre de sesión de usuario. Para "salir", simplemente cierra la pestaña del navegador. (Verificado: no hay función de logout de usuario en el código.)

---

## 5. Lista de capturas de pantalla a tomar

> **No se generan imágenes aquí.** Esta es la lista para que las captures tú.

| # | Ruta a visitar | Qué debe mostrar la captura | En qué paso del manual va |
|---|---|---|---|
| 1 | `/rfid` | Pantalla principal de Lectura en Vivo (vacía, sin conectar) | Flujo B, inicio |
| 2 | `/rfid` (engranaje abierto) | Ventana de Configuración con "Token activo" en verde | Flujo A |
| 3 | `/rfid` | Un lector en estado "Conectado / Leyendo" | Flujo B, paso 3 |
| 4 | `/rfid` | Tabla con varias lecturas, algunas marcadas "nuevo" y "registrado" | Flujo B, paso 6 |
| 5 | `/rfid` | Botón grande en rojo "DETENER LECTURA" | Flujo C |
| 6 | `/rfid` | Ventana "Registrar Tag" con el ID ya puesto | Flujo D |
| 7 | `/tags` | Listado de Mantenimiento con tarjetas Total/Activos/Inactivos | Flujo E |
| 8 | `/tags` | Ventana "Registrar Nuevo Tag" / "Editar Tag" | Flujo E, pasos 2-3 |
| 9 | `/mantenedor` | Un lector desplegado mostrando sus antenas | Flujo G, paso 3 |
| 10 | `/mantenedor` | Ventana "Nueva Antena" con número y potencia | Flujo G, paso 4 |
| 11 | `/validation` | Tarjetas de conteo (Esperados, Encontrados, Faltantes...) con datos | Flujo H, paso 5 |
| 12 | `/validation` | Tabla con tags marcados SÍ / NO | Flujo H, paso 7 |

**Automatización:** el proyecto **no** tiene `playwright` ni `puppeteer` como dependencias propias (solo aparece Playwright como dependencia opcional interna de Next.js, no instalada). Por lo tanto **no se ofrece comando de captura automática**; las capturas deben tomarse manualmente. *(Verificado en `package.json` — no figuran; la mención en `package-lock.json:5029` es una `peerDependency` opcional de Next, no del proyecto.)*

---

## 6. Errores comunes y qué hacer

Mensajes reales que puede ver el usuario (tomados del código):

| Mensaje que ve el usuario | Qué significa | Qué debe hacer |
|---|---|---|
| "Primero genera un token" | Intentaste conectar un lector sin generar la clave técnica | Abre Configuración y pulsa 🔑 Generar (Flujo A). *(`app/context/AppContext.tsx:275`)* |
| "Agrega al menos una antena al reader" | El lector no tiene antenas configuradas | Ve a Mantenedor y agrégale una antena (Flujo G). *(`app/context/AppContext.tsx:279`)* |
| "Conecta al menos un reader antes de iniciar lectura" | Pulsaste Iniciar sin ningún lector conectado | Conecta primero un lector (Flujo B). *(`app/hooks/useRfidPolling.ts:128`)* |
| "Tiempo de espera agotado (timeout). El dispositivo no respondó." | El lector o el servidor tardó demasiado en responder | Verifica que el lector esté encendido y en red; reintenta. *(`app/services/rfidService.ts:33`)* |
| "El ID del Tag es obligatorio" | Intentaste guardar un tag sin su código | Escribe el ID del tag antes de guardar. *(`app/tags/page.tsx:125`, `app/components/rfid/TagRegistrationModal.tsx:48`)* |
| "La IP del reader es obligatoria" | Intentaste guardar un lector sin dirección IP | Escribe la IP del lector. *(`app/mantenedor/page.tsx:178`)* |
| "La potencia debe estar entre 0 y 100 %" | Pusiste un valor de potencia fuera de rango | Corrige la potencia a un número entre 0 y 100. *(`app/mantenedor/page.tsx:222`)* |
| "Reader ... desconectado globalmente. Deteniendo validación." | El lector se desconectó mientras validabas | Vuelve a conectarlo e inicia de nuevo. *(`app/validation/page.tsx:177`)* |
| "La validación requiere conexión a la API real" | Estás en Modo Simulación | Apaga el Modo Simulación en Configuración. *(`app/validation/page.tsx:184`)* |
| "El mantenimiento de tags requiere la API real" / "Modo Simulación" (aviso amarillo) | Estás usando datos de prueba, no reales | Apaga el Modo Simulación en Configuración. *(`app/tags/page.tsx:69, 310-312`)* |
| "Aviso: N tag(s) activos no reconocidos como esperados" | Se leyeron tags que no estaban en la lista esperada | Revisa si esos tags deben registrarse o no corresponden a esta recepción. *(`app/validation/page.tsx:123`)* |
| "Sin readers — abre Configuración para agregar" | No hay lectores cargados | Registra un lector en el Mantenedor. *(`app/components/rfid/ReaderTabs.tsx:93`)* |
| "Reader desconectado" (en la tabla vacía) | El lector no está conectado | Conéctalo e inicia la lectura. *(`app/components/rfid/TagTable.tsx:133`)* |
| "No hay datos para descargar" | Intentaste exportar sin lecturas | Realiza lecturas antes de exportar. *(`app/hooks/useDownload.ts:37`)* |

> Muchos avisos aparecen en el **registro de eventos** (ícono de lista, Flujo J) y algunos como notificación emergente. Si algo falla, ábrelo para ver el detalle.

---

## 7. Glosario

Solo términos que aparecen realmente en la interfaz o el código:

| Término | Qué es (en una frase) |
|---|---|
| **Tag / Etiqueta** | La etiqueta RFID física que se pega a un producto y que el lector detecta. |
| **EPC / Tag ID** | El código único que identifica a cada tag (aparece como "EPC / TAG ID"). *(`app/components/rfid/TagTable.tsx:114`)* |
| **Lector / Reader** | El equipo que lee los tags; se identifica por su dirección IP. *(`app/mantenedor/page.tsx:330`)* |
| **Antena** | La parte del lector que capta los tags; un lector puede tener varias, cada una con un número y una potencia. *(`app/mantenedor/page.tsx:461`)* |
| **Potencia** | Fuerza de la antena, en porcentaje (0 a 100 %). *(`app/mantenedor/page.tsx:655`)* |
| **Lectura** | Cada vez que una antena detecta un tag; incluye hora de inicio y fin y un contador. *(`app/components/rfid/TagTable.tsx:116-118`)* |
| **Contador / Lecturas** | Cuántas veces se detectó ese tag. *(`app/components/rfid/TagTable.tsx:116`)* |
| **Validación / Recepción** | Comparar lo que se lee físicamente contra lo que debería estar presente. *(`app/validation/page.tsx:284`)* |
| **Encontrado (SÍ/NO)** | Indica si un tag esperado fue efectivamente leído. *(`app/validation/page.tsx:467`)* |
| **Faltante** | Un tag que se esperaba pero no se leyó. *(`app/validation/page.tsx:433`)* |
| **No pertenece** | Un tag que se leyó pero no estaba en la lista esperada. *(`app/validation/page.tsx:435`)* |
| **Activo / Inactivo** | Estado de un tag, lector o antena; solo los activos participan en la operación. *(`app/tags/page.tsx:234-235`)* |
| **Token** | Clave técnica temporal que la app usa para hablar con el servidor (no es tu usuario). *(`app/components/ConfigModal.tsx:169`)* |
| **Modo Simulación** | Modo de prueba con datos falsos, sin hardware real. *(`app/components/ConfigModal.tsx:108`)* |
| **EN VIVO** | Indica que la lectura o validación está ocurriendo en tiempo real. *(`app/components/rfid/ControlBar.tsx:29`)* |

---

## 8. Huecos

Qué falta o hay que confirmar para cerrar el manual:

1. **Roles de usuario:** hoy no existen. Si el cliente quiere perfiles (ej. "solo lectura" vs "administrador"), el sistema no los tiene — confirmar si se necesitan.
2. **Inicio/cierre de sesión:** no hay login. Confirmar si el cliente espera control de acceso por usuario.
3. **Versión mínima de navegador:** no está definida en el sistema. Confirmar con el área técnica cuál recomendar.
4. **Significado exacto de "días de validez del token":** el usuario elige un número (1 a 30) pero el manual debería explicar qué pasa cuando el token vence (¿hay que regenerarlo?). El código lo genera, pero no muestra un aviso claro de expiración → confirmar comportamiento con el backend.
5. **Cómo obtiene el usuario la IP de un lector nuevo:** el flujo del Mantenedor pide una IP, pero de dónde sale ese dato (quién la asigna) no está en la interfaz → confirmar con el área de redes/instalación.
6. **Qué hacer cuando un tag sale "No pertenece" o "Faltante":** el manual debería indicar el procedimiento del negocio (¿se re-lee?, ¿se reporta?), que no está en el código.
7. **Pantallas sin texto de ayuda:** las secciones funcionan por prueba y error; convendría validar con un usuario real qué pasos generan más dudas antes de fijar las capturas.

---

*Fin de INFO_MANUAL_RFID.md*
