# Manual de Instalación — PhishEWarning

> **Todos los derechos reservados: Alfredo Charte (Especialista IT y Ciberseguridad)**

## ¿Qué es PhishEWarning?

**PhishEWarning - Detector Local** es una extensión para Google Chrome que te ayuda mientras revisas tu correo en **Gmail** y **Outlook Web**, avisándote en tiempo real si un mensaje presenta señales de **phishing** (correos falsos que intentan robar contraseñas, códigos o datos bancarios).

- **Análisis local y privacidad:** El análisis de enlaces, dominios engañosos, redirecciones ocultas, enlaces `http://` sin cifrar, rastreadores de clics ofuscados, texto sospechoso, imágenes y códigos QR ocurre directamente dentro de tu navegador Chrome, sin enviar tus correos ni su contenido a servidores externos de terceros. Si decides activar el **Paso 3 (opcional)**, la extensión se comunica únicamente de forma directa con la **API oficial de Gmail de Google** en modo solo lectura (`gmail.readonly`) para consultar cabeceras técnicas de autenticación (`Authentication-Results`, `From`, `Reply-To` y `Return-Path`).
- **Fácil de interpretar:** Usa un sistema de **semáforo** (Verde, Naranja y Rojo) con explicaciones claras en español.

> **No necesitas conocimientos técnicos** para instalarla. Sigue los pasos en orden según las funciones que desees activar.

---

## Guía interactiva en NotebookLM (Solo lectura)

Si durante la instalación te aparece una pantalla distinta o prefieres consultar paso a paso qué hacer en tu caso puntual, puedes usar el asistente interactivo en modo **solo lectura** *(sin necesidad de editar nada)*:

**[Abrir cuaderno: Guía de Instalación y Configuración — PhishEWarning](https://notebook.google.com/notebook/ebf7dfe3-f2ff-4f53-8096-d43e37bd8c10)**

Ejemplos de preguntas que puedes hacerle al cuaderno:
- *"No veo el botón Nuevo proyecto porque arriba dice Gemini API, ¿dónde hago clic?"*
- *"Me aparece 'Aumentar el límite de proyectos' en Google Cloud, ¿qué hago sin pagar?"*
- *"Estoy en Google Auth Platform, ¿dónde agrego gmail.readonly y mi correo de prueba?"*
- *"Me sale 'View your email messages and settings' y no veo el botón para aceptar, ¿es normal?"*
- *"Edité manifest.json y Chrome muestra un error al recargar, ¿cómo lo corrijo?"*

*(Requiere iniciar sesión con una cuenta de Google para consultar el cuaderno).*

---

## Resumen de la instalación

| Etapa | Estado | Qué habilita |
| :--- | :--- | :--- |
| **Pasos 1 y 2** | **Obligatorio** | Descarga e instalación en Chrome: análisis local de enlaces, homógrafos, redirecciones, texto sospechoso y correos de solo imágenes en Gmail y Outlook Web. |
| **Paso 3** | Opcional | Verificación técnica **SPF / DKIM / DMARC** en Gmail mediante tu propio proyecto gratuito en Google Cloud. |
| **Paso 4** | Opcional | Lectura local de **códigos QR** (*Quishing*) mediante `jsQR.js`. |

---

## Paso 1: Descargar la extensión en tu computadora

### 1.1 Descargar el archivo desde GitHub
1. Entra al repositorio en tu navegador:  
   https://github.com/acharteb/PhishEWarning
2. Haz clic en el botón verde **`<> Code`** (arriba a la derecha de la lista de archivos).
3. En el menú desplegable, haz clic en **`Download ZIP`**.
4. Tu navegador descargará el archivo **`PhishEWarning-main.zip`** en tu carpeta **Descargas**.

### 1.2 Descomprimir y guardar en una ubicación fija
- **En Windows:**
  1. Abre tu carpeta **Descargas**.
  2. Haz **clic derecho** sobre `PhishEWarning-main.zip`.
  3. Elige **Extraer todo...** y pulsa **Extraer**.
  4. Se creará la carpeta `PhishEWarning-main`.
- **En Mac:**
  1. Abre **Finder** y entra a **Descargas**.
  2. Haz **doble clic** sobre `PhishEWarning-main.zip` para crear la carpeta `PhishEWarning-main`.

> **Importante:** Mueve la carpeta descomprimida a un lugar fijo donde no la borres (por ejemplo, dentro de **Documentos**). Chrome lee esos archivos cada vez que se abre; si mueves o eliminas la carpeta después, la extensión dejará de funcionar.

---

## Paso 2: Instalar PhishEWarning en Google Chrome

1. Abre **Google Chrome**.
2. En la barra de direcciones superior, escribe exactamente y presiona **Enter**:
   ```text
   chrome://extensions
   ```
3. En la esquina superior derecha, activa el interruptor **Modo de desarrollador** (*Developer mode*) hasta que quede encendido.
4. En la esquina superior izquierda aparecerán tres botones nuevos. Haz clic en **Cargar descomprimida** (*Load unpacked*).
5. En la ventana de selección:
   - Navega hasta donde guardaste `PhishEWarning-main`.
   - **Ojo con la doble carpeta:** Si al abrir `PhishEWarning-main` ves *otra* carpeta dentro con el mismo nombre, entra a la que contiene directamente el archivo **`manifest.json`**.
   - Haz clic en **Seleccionar carpeta** (*Select*).
6. Verás aparecer la tarjeta de **PhishEWarning - Detector Local** en la lista de extensiones.

### Fijar el ícono para tenerlo siempre a la vista (Recomendado)
1. En la esquina superior derecha de Chrome, haz clic en el ícono de **Extensiones** (pieza de rompecabezas 🧩).
2. Busca **PhishEWarning - Detector Local**.
3. Haz clic en el ícono del **alfiler** 📌 a su derecha para fijarla en la barra de Chrome.

> **¡Con esto ya puedes usar la extensión!** Al finalizar el Paso 2, PhishEWarning ya analiza enlaces falsos, homógrafos, redirecciones ocultas, texto sospechoso y correos hechos solo de imágenes en Gmail y Outlook Web. Continúa con los **Pasos 3 y 4** únicamente si deseas las funciones adicionales.

---

## Paso 3 (Opcional): Activar verificación SPF / DKIM / DMARC en Gmail

Cuando recibes un correo en Gmail, Google verifica internamente la autenticidad del remitente mediante tres controles técnicos: **SPF**, **DKIM** y **DMARC**. Para que PhishEWarning pueda leer esos resultados en modo **solo lectura** (sin enviar datos a terceros), Google pide crear una credencial personal gratuita llamada **Client ID**.

### 3.1 Copiar el identificador (ID) único de tu extensión
1. Abre nuevamente `chrome://extensions`.
2. Ubica la tarjeta de **PhishEWarning - Detector Local**.
3. Debajo de la descripción verás **`ID:`** seguido de **32 letras minúsculas** (ejemplo *solo ilustrativo*: `abcdefghijklmnopabcdefghijklmnop`).
4. **Copia tus propias 32 letras** y pégalas temporalmente en el Bloc de notas o TextEdit (las necesitarás en el paso 3.5).

> **Importante:** No copies el ID de ejemplo ni el de otra computadora. Chrome suele asignar un identificador distinto en cada equipo o según la carpeta donde guardaste la extensión.

### 3.2 Crear o reutilizar un proyecto gratuito en Google Cloud Console
1. Abre [Google Cloud Console](https://console.cloud.google.com/) e inicia sesión con la misma cuenta personal de Google que usas en Gmail.
2. Si aparece un aviso superior ofreciendo una prueba gratuita de **$300**, puedes ignorarlo o pulsar **Descartar**. **No necesitas pulsar Comenzar gratis ni registrar tarjeta bancaria.**
3. Arriba a la izquierda (al lado del logotipo **Google Cloud**), haz clic en el selector de proyectos:
   - **¿No ves "Seleccionar un proyecto"?** Si tu cuenta ya tenía un proyecto activo (por ejemplo, un botón redondeado llamado **`Gemini API`** u otro nombre), **ese mismo botón es el selector de proyectos**. Haz clic sobre él.
4. En la ventana **Selecciona un recurso**, haz clic en **Proyecto nuevo** (*New Project*), arriba a la derecha (o abre directamente https://console.cloud.google.com/projectcreate).
5. **Escenario normal (te permite crear el proyecto):**
   - En **Nombre del proyecto**, escribe `PhishEWarning-Local` (si aparece **Ubicación**, déjalo en **Sin organización**) y pulsa **Crear**.
   - Espera unos segundos y selecciónalo desde la campana de notificaciones o desde el selector superior.
6. **¿Te aparece "Aumentar el límite de proyectos"?**  
   Si ya alcanzaste el máximo de proyectos gratuitos de tu cuenta, **no necesitas pagar**. Elige una de estas tres opciones:
   - **Opción A — Reutilizar y renombrar un `My First Project` vacío (Recomendada):**
     1. En **Selecciona un recurso**, abre alguno de los proyectos llamados `My First Project`. *(Deja intactos proyectos identificados para otros usos, como `Gemini API`, automatizaciones o sitios activos).*
     2. Verifica en el menú **≡ → APIs y servicios → APIs y servicios habilitados** (revisando el rango **30 días**) y en **Credenciales** que no tenga tráfico ni claves, clientes OAuth ni cuentas de servicio en uso.
     3. Ve a **≡ → IAM y administración → Configuración**, cambia **Nombre del proyecto** a `PhishEWarning-Local` y pulsa **Guardar**. *(El ID interno no cambia, pero eso no afecta el funcionamiento).*
   - **Opción B — Eliminar proyectos antiguos sin uso:**
     1. Entra a **administración de recursos** (`≡ → IAM y administración → Administrar recursos`).
     2. Marca un proyecto que confirmaste que no usas, pulsa **Borrar** y escribe su ID exacto para confirmar.
     3. Ten en cuenta que sus servicios se detienen de inmediato, el borrado definitivo tarda 30 días y la cuota puede tardar en liberarse.
   - **Opción C — Solicitar aumento:**
     1. Pulsa **Solicitar aumento**, describe brevemente el uso (desarrollo local / pruebas personales) y espera respuesta por correo (suele tomar horas o días hábiles).

### 3.3 Activar la Gmail API *(hazlo ANTES del paso 3.4)*
1. Confirma en la barra superior que **PhishEWarning-Local** siga seleccionado.
2. En la barra de búsqueda superior (**Buscar (/) recursos, documentos, productos y más**), escribe **`Gmail API`** y haz clic en el resultado **Gmail API**. *(También puedes ir desde **≡ → APIs y servicios → Biblioteca**).*
3. Haz clic en el botón azul **Habilitar** (*Enable*).
4. **Verificación:** Verás el estado **`API habilitada`** junto a los botones **Administrar** y **Probar esta API**. No hace falta entrar en ninguno de esos dos botones.

### 3.4 Configurar la pantalla de permisos (OAuth)
Abre el menú izquierdo (**≡**) y ve a **APIs y servicios → Pantalla de consentimiento de OAuth**.  
*(Nota: no uses el buscador interno de una subpágina para escribir "consentimiento", ya que puede devolver "No hay resultados"; entra siempre desde el menú lateral).*

Según la versión de la interfaz que te muestre Google, sigue la **Variante A** o la **Variante B**:

#### Variante A — Interfaz nueva (`Google Auth Platform`)
Si es la primera vez que entras, pulsa **Comenzar** (*Get started*). Si ya estaba iniciada, verás **Descripción general de OAuth** con secciones en el menú izquierdo:

1. **Información de la marca:**
   - **Nombre de la aplicación:** `PhishEWarning`
   - **Correo electrónico de asistencia:** tu propio Gmail (`tu_correo@gmail.com`)
   - **Correo de contacto del desarrollador:** tu propio Gmail
   - Pulsa **Guardar** si hiciste cambios.
2. **Público:**
   - Verifica que el tipo de usuario sea **Externo** (*External*) y que el estado siga en **Prueba** (*Testing*). **No publiques la aplicación.**
   - En **Usuarios de prueba**, pulsa **+ Agregar usuarios** (*+ Add users*), escribe tu Gmail y pulsa **Guardar**.
   - Verás un cuadro amarillo informativo indicando el límite de 100 usuarios en modo Prueba. Una vez tu correo aparezca listado en la tabla **Información del usuario** (y el contador muestre `1 usuario`), cierra el panel lateral con la **×**.
3. **Acceso a los datos:**
   - Pulsa **Agregar o quitar alcances**.
   - Busca `gmail.readonly` y marca la casilla:
     ```text
     https://www.googleapis.com/auth/gmail.readonly
     ```
   - *Si no aparece en la búsqueda:* recarga la página (después de verificar que la Gmail API esté habilitada en el paso 3.3) o pega esa URL manualmente en la parte inferior del panel y pulsa **Agregar a la tabla**.
   - **Paso clave:** Pulsa **Actualizar** (*Update*) al final del panel lateral y, ya en la pantalla principal, baja y pulsa **Guardar** (*Save*).

#### Variante B — Interfaz clásica (pestañas por pasos)
1. **Pantalla de consentimiento:** Selecciona **Externo** → completa `PhishEWarning`, tu correo de asistencia y tu correo de desarrollador → **Guardar y continuar**.
2. **Permisos / Alcances (*Scopes*):** Pulsa **Agregar o quitar alcances**, marca `https://www.googleapis.com/auth/gmail.readonly`, pulsa **Actualizar** y luego **Guardar y continuar**.
3. **Usuarios de prueba (*Test users*):** Pulsa **+ Agregar usuarios**, añade tu correo de Gmail y pulsa **Guardar y continuar**.

> **Nota sobre la duración de la sesión:** Al mantener la app como **Externo / Prueba**, no necesitas trámites de verificación ante Google; sin embargo, Google suele caducar el token de actualización aproximadamente cada **7 días**. Cuando ocurra, bastará con volver a pulsar **Conectar Gmail API**.

### 3.5 Crear tu Client ID para Chrome
1. En el menú izquierdo ve a **Google Auth Platform → Clientes** (interfaz nueva) o **APIs y servicios → Credenciales** (interfaz clásica).
2. Haz clic en **Crear cliente de OAuth** (o **+ Crear credenciales → ID de cliente de OAuth**).
3. En **Tipo de aplicación**, selecciona **Extensión de Chrome** (*Chrome Extension*).
4. En **Nombre**, escribe `PhishEWarning Chrome`.
5. En **ID de elemento** (*Item ID*), pega el código de **32 letras** que copiaste en el paso 3.1.
6. Haz clic en **Crear**.
7. Se mostrará tu **ID de cliente** (termina en `.apps.googleusercontent.com`). Haz clic en el ícono de **copiar**.

### 3.6 Guardar el Client ID en la extensión y conectar Gmail
1. Ve a la carpeta `PhishEWarning-main` en tu computadora.
2. Haz clic derecho sobre **`manifest.json`** → **Abrir con** → **Bloc de notas** (en Windows) o **TextEdit** (en Mac).
   - *Tip para Mac:* En TextEdit, usa **Formato → Convertir a texto sin formato** para evitar que reemplace las comillas rectas `" "` por comillas tipográficas `“ ”`.
3. Busca esta línea:
   ```json
   "client_id": "TU_CLIENT_ID_AQUI.apps.googleusercontent.com",
   ```
4. Borra únicamente `TU_CLIENT_ID_AQUI.apps.googleusercontent.com` y pega tu ID de cliente en su lugar. **No borres las comillas `" "` ni la coma `,` del final.**
5. Guarda (**`Ctrl + S`** / **`Cmd + S`**) y cierra el archivo. Comprueba que siga llamándose `manifest.json` y **no** `manifest.json.txt`.
6. Vuelve a `chrome://extensions` y pulsa el ícono de **recargar** `↻` en la tarjeta de **PhishEWarning - Detector Local**.
7. Abre **Gmail** (`https://mail.google.com`), pulsa el ícono de **PhishEWarning** para abrir el panel lateral y haz clic en **Conectar Gmail API**.  
   *(Si tienes abierta otra pestaña distinta a Gmail u Outlook Web, es normal que el panel diga **"Sin correo activo"**).*
8. **Cómo completar las pantallas de autorización de Google:**
   - **Pantalla de advertencia (*app no verificada*):**
     - *Variante actual (cuenta en Usuarios de prueba):* Verás **"Google hasn't verified this app"** (*"Google no verificó esta app"*). Haz clic directamente en **`Continue`** (*Continuar*, a la izquierda; no pulses *Back to safety*). Si deseas confirmar que se trata de tu propia app, puedes pulsar el enlace *the developer*.
     - *Variante clásica:* Haz clic en **Configuración avanzada** (*Advanced*) → **Ir a PhishEWarning (no seguro)** → **Continuar**.
   - **Pantalla de permisos (*"PhishEWarning wants access to your Google Account"*):**
     - Google mostrará la frase estándar **"View your email messages and settings."** (*"Ver tus mensajes de correo electrónico y configuración"*). Es la descripción genérica asignada al alcance `gmail.readonly`, aunque PhishEWarning solo consulte cabeceras técnicas.
     - También aparecerá un recuadro informativo azul indicando que no hay enlaces a *Política de privacidad* ni *Términos de servicio*; es normal en un proyecto personal en modo Prueba.
     - **Si no ves los botones para confirmar:** desplázate hacia abajo dentro de la ventana emergente o maximízala (`□`). Si aparece alguna casilla sin marcar junto al permiso, márcala primero y pulsa **Continue** / **Allow** (*Continuar* / *Permitir*).

---

## Paso 4 (Opcional): Activar lectura local de códigos QR (Quishing)

Muchos correos fraudulentos incluyen códigos QR en lugar de enlaces visibles. Para que PhishEWarning los lea localmente en tu computadora:

1. Abre este enlace en Google Chrome:  
   https://raw.githubusercontent.com/cozmo/jsQR/master/dist/jsQR.js
2. Verás una página llena de código. Presiona **`Ctrl + S`** (Windows) o **`Cmd + S`** (Mac).
3. En la ventana de guardado, entra a **`PhishEWarning-main`** y luego a la subcarpeta **`lib`**.
4. Asegúrate de que el nombre del archivo sea exactamente **`jsQR.js`** (evita `jsQR.js.txt`) y haz clic en **Guardar** (acepta reemplazar si ya existía).
5. Vuelve a `chrome://extensions` y pulsa **recargar** `↻` en **PhishEWarning - Detector Local**.

---

## Paso 5: Cómo usar PhishEWarning y comprobar que funciona

1. Abre **Gmail** (`https://mail.google.com`) o **Outlook Web** (`https://outlook.office.com`) y recarga la página con **`F5`**.
2. **Etiquetas de semáforo interactivas en la bandeja de entrada** *(puedes hacer clic directamente sobre cualquier badge para abrir su reporte en el Side Panel)*:

   | Indicador | Puntaje | Significado |
   | :--- | :--- | :--- |
   | 🟢 **Verde** | `0 – 24` | Sin señales críticas de phishing. |
   | 🟠 **Naranja** | `25 – 59` | Correo sospechoso. Muestra banner preventivo al abrir el correo. |
   | 🔴 **Rojo** | `60 – 100` | Alto riesgo de phishing. Activa el popup `"Tienes X/Y en Warning"`, notificación de Chrome y banner rojo. |

3. **Popup discreto solo cuando hay correos en Rojo (`Tienes X/Y en Warning`):** Sin tapar el buscador de Gmail, aparece en la esquina inferior derecha únicamente si existe al menos un correo en **Rojo** en tu bandeja (`rojos/total bandeja`), mostrando el escudo rojo y **`By Alfredo Charte`**. Al eliminar o retirar el correo rojo, **el popup desaparece automáticamente**.
4. **Panel lateral detallado (Side Panel):** Pulsa **Ver reporte técnico** (en el banner o en el popup) o el **ícono de escudo rojo** en la barra de Chrome para ver:
   - La cabecera superior **`PhishEWarning · By Alfredo Charte`**.
   - El puntaje desglosado (**Cabeceras**, **URLs / QR** y **Contenido**).
   - El estado de **SPF / DKIM / DMARC** (si activaste el Paso 3).
   - Los enlaces del correo **desactivados** (`hxxps://...`) junto al botón manual **`VirusTotal ↗`** (consulta únicamente el dominio o la IP bajo demanda, complementando a **VT4Browsers + Google TI** sin romper la privacidad local).
   - La pestaña **`Log SOC`**: registro forense automático 100 % local (solo incidentes **Naranja** y **Rojo**, retención máxima de **30 días**, mapeo **MITRE ATT&CK**) con exportación directa en **Wazuh `.ndjson`**, **DFIR `.json`** y **SOC `.csv`**.

> 📘 Para una explicación completa de todas las alertas, la configuración recomendada con **VT4Browsers + Google TI**, el **Laboratorio Forense** y el **Log Forense / SOC**, consulta **[MANUAL_DE_USO.md](./MANUAL_DE_USO.md)** (y la guía para analistas SOC en **[integrations/wazuh/README_WAZUH.md](./integrations/wazuh/README_WAZUH.md)**).

### Prueba rápida en 10 segundos (sin esperar un correo falso)
1. Abre el panel lateral haciendo clic en el ícono de escudo rojo de **PhishEWarning**.
2. Haz clic en la pestaña **Lab Forense**.
3. En el cuadro **Inspector Local de URLs**, pega esta dirección de prueba (no es un sitio real):
   ```text
   https://google.com/url?q=https://xn--bnco-2oa.xyz/login
   ```
4. Haz clic en **Analizar URL**. Debería detectar la redirección oculta (*Open Redirect*), el dominio codificado (*Punycode*) y la extensión de riesgo (`.xyz`), además de mostrarte el botón **`VirusTotal ↗`** para consultar el dominio manualmente si lo deseas.

---

## Preguntas Frecuentes y Solución de Problemas

**1. Chrome dice *"Falta el archivo de manifiesto o no se puede leer"* al cargar la carpeta.**  
Seleccionaste la carpeta exterior equivocada. Abre `PhishEWarning-main` hasta encontrar la carpeta que contiene directamente el archivo `manifest.json` y selecciona esa carpeta exacta.

**2. Después de editar `manifest.json`, la extensión marca error al recargar.**  
Revisa tres causas frecuentes:
- Se borró una comilla `"` o la coma `,` al final de la línea `"client_id"`.
- Windows guardó el archivo como `manifest.json.txt` (activa *Extensiones de nombre de archivo* en el Explorador para comprobarlo).
- En Mac, TextEdit sustituyó comillas rectas `"` por comillas tipográficas `“ ”`.

**3. Instalé la extensión pero no veo las etiquetas de colores en Gmail u Outlook.**  
Si la pestaña ya estaba abierta antes de instalar o recargar la extensión, presiona **`F5`** para refrescarla.

**4. No encuentro "Nuevo proyecto" ni "Pantalla de consentimiento" en Google Cloud.**  
- Si arriba a la izquierda aparece el nombre de otro proyecto (ej. `Gemini API`), haz clic sobre ese botón para abrir el selector y luego pulsa **Proyecto nuevo**.
- Para ir a OAuth, usa el menú **≡ → APIs y servicios → Pantalla de consentimiento de OAuth** (no el buscador interno de una subpágina).

**5. No aparece `gmail.readonly` al buscar alcances o me da error `access_denied`.**  
- Verifica que la **Gmail API** muestre **API habilitada** (paso 3.3) y recarga **Acceso a los datos**. Tras marcar la casilla, recuerda pulsar **Actualizar** y luego **Guardar**.
- Confirma que la cuenta de Gmail que estás conectando sea exactamente la misma agregada en **Público → Usuarios de prueba**.
- Verifica que el **ID de elemento** del cliente OAuth coincida letra por letra con tu ID de 32 letras en `chrome://extensions`.

**6. El panel dice "Sin correo activo".**  
Es normal si te encuentras en otra pestaña distinta a Gmail/Outlook Web o en la bandeja sin abrir ningún mensaje. Abre un correo en Gmail o Outlook Web para ver el análisis.

**7. ¿Por qué dejó de leer SPF/DKIM/DMARC después de una semana?**  
Cuando un proyecto OAuth se mantiene en modo **Externo / Prueba**, Google suele caducar el token de actualización aproximadamente cada **7 días**. Solo vuelve a pulsar **Conectar Gmail API** para renovar el acceso.

**8. El lector de códigos QR no funciona.**  
Confirma que guardaste `jsQR.js` dentro de `PhishEWarning-main/lib/jsQR.js` (no como `jsQR.js.txt` ni en la raíz) y pulsa **recargar** `↻` en `chrome://extensions`.

**9. ¿Cómo actualizo la extensión sin perder mi configuración?**  
Descarga el nuevo ZIP desde GitHub, actualiza los archivos en tu carpeta fija conservando tu línea `"client_id"` en `manifest.json` (si usas el Paso 3) y el archivo `lib/jsQR.js` (si usas el Paso 4), y pulsa **recargar** `↻` en `chrome://extensions`.

**10. ¿PhishEWarning lee o envía mis correos y contraseñas a servidores externos?**  
No. El análisis de enlaces, texto, imágenes y códigos QR se ejecuta localmente en Chrome. La conexión opcional del Paso 3 se comunica directamente con la API oficial de Gmail de Google en modo solo lectura (`gmail.readonly`) para consultar únicamente las cabeceras técnicas de autenticación (`Authentication-Results`, `From`, `Reply-To` y `Return-Path`).

---

## Ficha Técnica (Lenguajes y Arquitectura)

Para transparencia en evaluaciones de TI o ciberseguridad antes de instalar:

- **Plataforma:** Extensión de Google Chrome **Manifest V3** (compatible con Chrome, Edge y Brave).
- **Lenguajes:** **JavaScript moderno (ES2022 / ES Modules)**, **HTML5**, **CSS3**, **SVG**, **JSON** (feed MITRE ATT&CK v20) y **XML** (reglas Wazuh SIEM).
- **Framework:** **Zero-Framework (Vanilla JS puro)** — sin frameworks externos en tiempo de ejecución ni *bundlers* ofuscados, garantizando arranque instantáneo, cero telemetría y resistencia XSS (`textContent` / `script-src 'self'`).
- **Única librería local incluida:** `jsQR` (`lib/jsQR.js`, código abierto Apache-2.0) para decodificación 100 % local de códigos QR junto al `BarcodeDetector` nativo de Chrome.

---

**Todos los derechos reservados: Alfredo Charte (Especialista IT y Ciberseguridad)**
