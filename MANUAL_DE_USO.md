# Manual de Uso — PhishEWarning

> **Todos los Derechos reservados: Alfredo Charte (Especialista IT y Ciberseguridad)**

---

## 1. Introducción: Protección Automática y 100 % Local

**PhishEWarning - Detector Local** trabaja silenciosamente dentro de tu navegador Google Chrome mientras revisas **Gmail** o **Outlook Web**. No necesitas copiar correos ni subir archivos a páginas externas: todo el análisis ocurre **directamente en tu computadora** para proteger tu privacidad.

![Vista previa de PhishEWarning: badges semáforo, banner de alerta y Side Panel SOC](./docs/preview-phishewarning.jpg)

La interfaz se divide en **cuatro elementos visuales** claros y no invasivos:
1. **El semáforo clicable** en tu lista de correos (Verde, Naranja y Rojo).
2. **El aviso discreto `"Tienes X/Y en Warning"`** en la esquina inferior derecha (solo aparece si existe al menos un correo en **Rojo** y desaparece automáticamente al eliminarlo).
3. **El banner de alerta** al abrir un correo sospechoso (Naranja) o peligroso (Rojo).
4. **El panel lateral (Side Panel)** con el **escudo rojo**, **`By Alfredo Charte`**, reporte técnico completo, botón manual **`VirusTotal ↗`**, **Laboratorio Forense** y **Log Forense / SOC (30 días + Wazuh SIEM)**.

---

## 2. ¿Por qué es crítico verificar tus correos contra el Phishing?

El correo electrónico sigue siendo la puerta de entrada favorita de los ciberdelincuentes porque **no requiere vulnerar firewalls ni servidores**: basta con engañar a una sola persona para que haga clic en un enlace, abra un adjunto o entregue su contraseña.

### 2.1 Porcentaje de infecciones de malware y brechas por correo (Cifras 2025–2026)

| Indicador global | Dato observado | Fuente de referencia |
| :--- | :---: | :--- |
| **Ataques de ransomware iniciados por correo electrónico** | **50 %** *(26 % correo malicioso + 24 % phishing)* | *Sophos State of Ransomware 2026* |
| **Brechas de datos donde interviene el factor humano** | **62 %** *(subió desde 60 % en 2025)* | *Verizon 2026 DBIR* |
| **Brechas que involucran ransomware (y % en PyMEs)** | **48 %** *(96 % de víctimas con tamaño conocido son PyMEs)* | *Verizon 2026 DBIR* |
| **Costo promedio global de una brecha / tiempo de contención** | **US\$ 4.99 millones** · **247 días** *(phishing = vector #1 por 4.º año)* | *IBM Cost of a Data Breach 2026* |
| **Tiempo desde el acceso inicial hasta el movimiento lateral** | **29 minutos** promedio *(mínimo observado: 27 segundos)* | *CrowdStrike 2026 Global Threat Report* |
| **Sectores más suplantados por phishing** | **SaaS / Webmail (~29 %)** · **Finanzas (~27 %)** · **Retail (~18 %)** | *APWG Phishing Activity Trends 2026* |

> **Dato clave:** Incluso cuando una brecha se atribuye finalmente a *"credenciales comprometidas"* (23 % en ransomware según Sophos), en una gran parte de los casos esas credenciales fueron **robadas previamente mediante un correo de phishing o un malware *infostealer* distribuido por correo**.

### 2.2 Causas principales por las que se producen las infecciones
1. **Urgencia artificial y presión psicológica:** Mensajes falsos de *"cuenta suspendida en 24h"*, *"factura vencida"*, *"paquete retenido"* o *"pago rechazado"* diseñados para provocar una reacción impulsiva sin verificar.
2. **Suplantación visual perfeccionada con IA generativa:** Los atacantes ya no cometen errores ortográficos evidentes; utilizan IA para redactar correos impecables, junto a **dominios homógrafos** (`xn--` / letras cirílicas o griegas) y **suplantación de nombre visible** (*Display Name Spoofing*).
3. **Evasión de filtros tradicionales:** Envían correos hechos únicamente con **imágenes enlazadas** (*Image-based Phishing*), **códigos QR** (*Quishing*), **redirecciones ocultas** (*Open Redirects* sobre sitios legítimos) o archivos **`.zip` con contraseña** para impedir que el antivirus del servidor de correo los analice.
4. **Robo de credenciales y sesiones activas (*AiTM*):** Páginas clonadas de Gmail, Microsoft 365 o bancos que capturan usuario, contraseña e incluso el código temporal de 2FA/cookie de sesión.
5. **Exceso de confianza en marcas o proveedores conocidos:** En *Verizon 2026 DBIR*, un **48 %** de las brechas involucraron a terceros; muchos ataques llegan suplantando a bancos, empresas de mensajería o correos reales secuestrados de proveedores (*BEC*).

### 2.3 ¿De dónde provienen realmente estas infecciones de malware?
Las infecciones originadas desde el correo electrónico suelen provenir de cuatro fuentes principales:
- **Enlaces a descargas maliciosas y portales clonados (`T1566.002`):** Enlaces aparentemente legítimos que descargan *infostealers* (ladrones de contraseñas y cookies del navegador), troyanos bancarios o *loaders* de ransomware, o capturan credenciales que luego venden los *Initial Access Brokers* (IAB).
- **Adjuntos armados y *HTML Smuggling* (`T1566.001` / `T1027.006`):** Archivos `.html`/`.svg` que reconstruyen malware dentro del navegador, `.zip`/`.rar` protegidos con clave, imágenes de disco `.iso`, accesos directos `.lnk`, documentos con macros (`.docm`/`.xlsm`) o scripts (`.js`, `.vbs`, `.ps1`).
- **Infraestructura legítima comprometida y dominios desechables:** Servidores web hackeados, servicios gratuitos en la nube abusados, cuentas de correo corporativas comprometidas y dominios recién creados en extensiones de bajo costo (`.xyz`, `.top`, `.click`, `.zip`, `.tk`) sin `SPF`/`DKIM`/`DMARC` válido.
- **Cibercrimen como Servicio (*PhaaS* / *RaaS*):** Kits de phishing listos para alquilar y redes de *botnets* que lanzan campañas masivas automatizadas buscando accesos corporativos y bancarios.

### 2.4 ¿Cuál es la probabilidad de descargar malware usando PhishEWarning? (Defensa en Profundidad)

En ciberseguridad **no existe el 0 % de riesgo**, pero combinar **PhishEWarning v3.6** con los controles recomendados en el panel reduce drásticamente la probabilidad de que un usuario descargue y ejecute malware proveniente del correo:

| Nivel de protección del usuario | Reducción frente al phishing que evade Gmail/Outlook | Riesgo residual estimado |
| :--- | :---: | :---: |
| **1. Solo Gmail / Outlook por defecto** *(sin extensión ni hardening)* | Base (0 % adicional) | **Alto (~15 % – 25 %)** de los ataques dirigidos/modernos que cruzan el filtro |
| **2. Con PhishEWarning v3.6** *(respetando alertas Naranja y Rojo)* | **~75 % – 85 %** de reducción | **Moderado-Bajo (~5 % – 10 %)** |
| **3. PhishEWarning v3.6 + Higiene Chrome 7/7 + Escáner de descargas (VT4Browsers / Defender / AV)** | **~90 % – 95 %** de reducción | **Muy bajo (~1 % – 5 %)** |

*(Estimación de arquitectura defensiva —no garantía absoluta—, ya que el resultado real depende siempre de respetar las alertas).*

#### Vectores cubiertos casi por completo
- **Adjuntos maliciosos y evasión:** `.exe`, `.iso`, `.vhd`, `.one`, `.lnk`, `.hta`, `.js`, `.ps1`, `.docm`/`.xlsm`, doble extensión, **HTML/SVG Smuggling** y **`.zip`/`.rar` con contraseña**.
- **Ingeniería social moderna (2025–2026):** **ClickFix (`Win+R` + PowerShell)**, **Callback Phishing / AnyDesk / TeamViewer**, **Quishing QR** (decodificado localmente con `BarcodeDetector` + `jsQR`, sin falsos positivos en firmas corporativas), **Open Redirects**, homógrafos Punycode y enlaces a formularios/nubes abusadas.
- **Robo de sesión y fraude BEC:** **Device Code / OAuth (`T1528`)**, **AiTM (`T1557`)**, **MFA Fatigue (`T1621`)** y detección Zero-Trust de fraude **BEC (`T1534` / `T1078`)** en el 100 % de los correos sin exclusiones.

#### ¿De dónde proviene el ~1 % – 5 % de riesgo residual?
Ninguna extensión 100 % local puede eliminar por sí sola cuatro escenarios límite:
1. **Factor humano (ignorar alertas):** si el usuario ve la advertencia en **Rojo/Naranja** y aun así descarga y ejecuta el archivo.
2. **Exploit *zero-day* dentro de un `.pdf` o `.docx` aparentemente normal:** PhishEWarning analiza extensión, cabeceras y contexto, pero no detona archivos en un sandbox; por eso se complementa con un **escáner de descargas (VT4Browsers + Google TI)** y el **Antivirus/EDR** del equipo.
3. **Dominio recién creado (< 24h) bien autenticado (`SPF/DKIM/DMARC PASS` + HTTPS)** con redacción neutra sin urgencia y un payload *zero-day* aún desconocido.
4. **Enlace malicioso oculto dentro de un PDF adjunto** en un hilo real de una cuenta comprometida que no incluya texto de presión ni indicadores visibles en el correo.

---

## 3. Criterio de Clasificación y Motor de Puntuación (`0 – 100`)

**PhishEWarning** no clasifica correos por "intuición" ni por listas negras opacas: utiliza un **motor determinista 100 % local** que evalúa cada correo en **4 módulos independientes** (sin omitir jamás ningún remitente) y consolida el riesgo en una escala transparente de **`0` a `100` puntos**:

$$\text{Puntaje Total} = \min\big(100,\ \text{Cabeceras} + \text{URLs / QR} + \text{Contenido} + \text{MITRE ATT\&CK}\big)$$

*(En el módulo de **URLs / QR**, el puntaje base proviene del enlace más riesgoso encontrado, más un bono acumulativo cuando existen múltiples enlaces riesgosos en el mismo correo).*

### 3.1 Umbrales del Semáforo y Acciones Automáticas

| Color | Rango | Nivel | Qué hace PhishEWarning automáticamente | Qué debes hacer |
| :--- | :---: | :--- | :--- | :--- |
| 🟢 **Verde** | `0 – 24` | **Seguro** | Muestra etiqueta verde discreta en la lista. **Sin banner, sin popup y no se guarda en el Log SOC.** | Puedes leerlo con normalidad. |
| 🟠 **Naranja** | `25 – 59` | **Sospechoso** | Etiqueta naranja + **franja discreta preventiva** al abrir el correo + registro en **Log SOC (30 días)** + regla Wazuh `100901` (nivel 7). | Verifica remitente y dominio antes de hacer clic o responder. |
| 🔴 **Rojo** | `60 – 100` | **Peligro** | Etiqueta roja + **franja roja** + popup reactivo **`"Tienes X/Y en Warning"`** + notificación de Chrome + **Log SOC (30 días)** + reglas Wazuh `100902`–`100911` (niveles 11–14). | **No hagas clic, no descargues adjuntos ni escanees códigos QR.** |

> **Consejo rápido en la bandeja:**
> - **Al pasar el cursor** sobre la etiqueta verás un resumen inmediato del puntaje y los motivos detectados; **al hacer clic** se abre el Side Panel con el análisis completo.
> - **Puntaje real antes de abrir el correo (Principal y Spam):** Con **Gmail API** conectada, PhishEWarning analiza localmente cabeceras, enlaces, HTML oculto, adjuntos y TTPs MITRE de cada fila visible **antes de abrir el correo**, para que el color en **Principal** y **Spam** coincida exactamente con el correo abierto. Sin Gmail API (o en Outlook Web), el análisis completo de enlaces se ejecuta al abrir el mensaje y actualiza la etiqueta de la lista.

### 3.2 Pesos Exactos por Módulo de Análisis

#### A. Módulo de Cabeceras y Autenticación (`analyzers/headerAnalyzer.js`)
| Indicador detectado | Código interno | Puntos | Criterio técnico |
| :--- | :--- | :---: | :--- |
| Fallo de política **DMARC** | `DMARC_FAIL` | **+35** | El correo incumple la política de autenticidad del dominio remitente. |
| Fallo de **SPF** | `SPF_FAIL` | **+30** | El servidor emisor no está autorizado por el dominio `From`. |
| Fallo de firma **DKIM** | `DKIM_FAIL` | **+30** | La firma criptográfica del mensaje es inválida o fue alterada. |
| Suplantación de nombre visible | `DISPLAY_NAME_SPOOFING` | **+25** | El nombre muestra un correo/marca distinta al dominio real emisor. |
| **SPF Softfail** / `Reply-To` distinto | `SPF_SOFTFAIL` / `REPLY_TO_MISMATCH` | **+20** | Servidor dudoso o dirección de respuesta apunta a otro dominio. |
| Error SPF / `Return-Path` distinto | `SPF_PERMERROR` / `RETURN_PATH_MISMATCH` | **+15** *(+5 si DKIM+DMARC pasan)* | Ruta técnica de rebote distinta al dominio remitente (ponderada bajo si hay autenticación válida). |
| Sin firma **DKIM** | `DKIM_NONE` | **+10** | El mensaje llegó sin firma digital DKIM. |

#### B. Módulo de URLs, Lookalike Domains y Códigos QR (`analyzers/urlAnalyzer.js` + `analyzers/lookalikeAnalyzer.js`)
| Indicador detectado | Código interno | Puntos | Criterio técnico |
| :--- | :--- | :---: | :--- |
| Protocolo peligroso | `DANGEROUS_PROTOCOL` | **+70** | Enlaces `javascript:` o `data:` capaces de ejecutar código o entregar cargas maliciosas. |
| Alfabetos mixtos (homógrafos) | `MIXED_SCRIPTS` | **+50** | Mezcla letras cirílicas o griegas con latinas para imitar marcas legítimas. |
| **Dominio espejo corporativo (Lookalike BEC)** | `CORPORATE_LOOKALIKE_DOMAIN` | **+48** | Remitente, enlace o QR que imita el **propio dominio corporativo** de tu buzón (ej. `rniempresa.com`, `miempresa-pagos.com`, MITRE `T1583.001`). |
| Engaño visual texto vs `href` | `HREF_MISMATCH` | **+45** | El texto visible muestra un dominio legítimo pero el destino real es otro. |
| Dominio **Punycode** (`xn--`) | `PUNYCODE_HOMOGRAPH` | **+40** | Dominio internacionalizado codificado frecuentemente abusado para suplantación. |
| **Suplantación de marca / Typosquatting ASCII** | `BRAND_LOOKALIKE_DOMAIN` | **+38** | Imitación visual ASCII (`rn→m`, `0→o`, `1→l`) o *combosquatting* contra +30 marcas críticas y bancos (ej. `rnicrosoft.com`, `paypa1.com`, `banesc0-seguridad.com`, MITRE `T1583.001`). |
| IP directa / `@` en URL | `RAW_IP_URL` / `USERINFO_SPOOFING` | **+35** | Uso de dirección IP numérica o credenciales falsas antes de `@` en la URL. |
| **Open Redirect** (v2.0) | `OPEN_REDIRECT` | **+15 a +100** | Extrae recursivamente el destino en `?url=`, `?q=`, `?redirect=`, `?dest=`, `?to=` y suma bono de evasión (+15) al riesgo del destino real. |
| Exceso de subdominios (≥ 4 niveles) | `EXCESSIVE_SUBDOMAINS` | **+20** | Estructura tipo `banco.seguridad.acceso.dominio-falso.com`. |
| TLD de alto riesgo / Acortador / Puerto raro | `SUSPICIOUS_TLD` / `URL_SHORTENER` / `NON_STANDARD_PORT` | **+15** | Extensiones abusadas (`.zip`, `.mov`, `.xyz`, `.top`, `.click`, `.tk`, `.ml`, `.ga`, `.cf`, `.gq`), acortadores o puertos no estándar. |
| Enlace `http://` sin cifrar / Rastreador opaco | `INSECURE_HTTP` / `OPAQUE_TRACKER_LINK` | **+10** | Aviso de severidad baja para enlaces sin HTTPS o rastreadores externos ofuscados. |

#### C. Módulo de Contenido, Adjuntos, Formularios HTML y Evasión (`analyzers/contentAnalyzer.js`)
| Indicador detectado | Código interno | Puntos | Criterio técnico |
| :--- | :--- | :---: | :--- |
| **Formulario de contraseñas embebido** | `EMBEDDED_CREDENTIAL_FORM` | **+60** *(+40 local)* | Etiqueta `<form>` con `<input type="password">` dentro del correo apuntando a un servidor externo para capturar claves directo en la bandeja (MITRE `T1598`). |
| **Formulario HTML oculto / POST externo (CSRF)** | `EMBEDDED_HTML_FORM_CSRF` | **+35** | Formulario HTML con envío `POST` o campos `<input type="hidden">` hacia un dominio distinto al remitente (MITRE `T1566.002`). |
| Adjunto peligroso / `.zip` con clave / *HTML Smuggling* | `DANGEROUS_ATTACHMENT` / `PASSWORD_PROTECTED_ARCHIVE` / `HTML_SMUGGLING` | **+35** | Adjuntos `.exe`, `.iso`, `.lnk`, `.docm`, `.js`, `.ps1`, `.html`, `.svg` o archivos comprimidos acompañados de contraseña en el texto. |
| **Image-based Phishing** (v2.0) | `IMAGE_BASED_PHISHING` | **+25** | Menos de 50 caracteres de texto combinados con una imagen grande envuelta en un enlace. |
| Ofuscación Unicode / **Quishing QR confirmado** / Formulario externo | `UNICODE_OBFUSCATION` / `QUISHING_QR_URL` / `EMBEDDED_HTML_FORM` | **+20** *(0 si QR es seguro)* | Caracteres invisibles *Zero-Width*, formulario externo genérico o código QR decodificado localmente (`BarcodeDetector` + `jsQR`) cuya URL incumple criterios de seguridad. Los QR de firmas corporativas con URL segura marcan **`QR Verificado` (+0 pts)** sin falsos positivos. |
| Urgencia / Credenciales / Texto oculto / Contradicción / QR externo o bloqueado | `URGENCY_LANGUAGE` (+10/+15), `CREDENTIAL_REQUEST` (+15), `HIDDEN_TEXT_EVASION` (+15), `ATTACHMENT_CONTRADICTION` (+15), `QUISHING_EXTERNAL_LURE` / `QUISHING_LURE` (+15) | **+10 a +15** | Indicadores de ingeniería social, texto oculto por CSS, menciones de *"adjunto"* inexistente o solicitud explícita de escanear un QR externo/no legible por CORS. |

#### D. Módulo MITRE ATT&CK v20 de TTPs de Phishing — Auto-Actualizable (`analyzers/mitreTtpEngine.js`)
| Táctica / Técnica MITRE | Código interno | Puntos | Qué detecta automáticamente |
| :--- | :--- | :---: | :--- |
| **Execution · `T1204.002`** (*ClickFix / Fake CAPTCHA*) | `MITRE_CLICKFIX_EXECUTION` | **+52** | Instrucciones que engañan al usuario para abrir `Win+R` / Terminal y pegar comandos `powershell`/`mshta`/`cmd`. |
| **Credential Access · `T1528`** (*Device Code & OAuth Consent*) | `MITRE_DEVICE_CODE_PHISHING` / `MITRE_OAUTH_CONSENT_PHISHING` | **+44 a +48** | Enlaces `devicelogin` o `oauth2/authorize` que solicitan permisos `Mail.Read`/`offline_access` para robar sesiones sin contraseña. |
| **Reconnaissance · `T1598.003`** (*Info / Seed / CVV*) | `MITRE_PHISHING_FOR_INFO` | **+42** | Petición explícita de frase semilla cripto (12/24 palabras), CVV, PIN bancario, SSN o contraseña actual. |
| **Execution · `T1698`** (*Indirect Prompt Injection — v20*) | `MITRE_PROMPT_INJECTION` | **+42** | Instrucciones embebidas para secuestrar asistentes IA de correo (`ignore previous instructions`, reenvío oculto de bandeja). |
| **Initial Access · `T1566.004`** (*Callback Phishing / TOAD*) | `MITRE_CALLBACK_PHISHING` | **+40** | Falsos cobros/renovaciones (Geek Squad, Norton, McAfee, PayPal) con teléfono urgente para inducir llamadas fraudulentas. |
| **Defense Evasion · `T1027.006`** (*SVG / HTML Smuggling*) | `MITRE_SVG_HTML_SMUGGLING` | **+40** | Adjuntos `.svg`/`.mht`/`.hta` o enlaces `data:text/html;base64` / `image/svg+xml;base64`. |
| **Initial Access · `T1566.001`** (*Spearphishing Attachment*) | `MITRE_SPEARPHISHING_ATTACHMENT` | **+38** | Contenedores y ejecutables de evasión (`.one`, `.iso`, `.vhd`, `.vhdx`, `.lnk`, `.chm`, scripts y macros). |
| **Credential Access · `T1621`** (*MFA Fatigue / OTP*) | `MITRE_MFA_FATIGUE_OTP` | **+38** | Presión para aprobar notificaciones push MFA o compartir códigos de 6 dígitos (OTP/2FA/SMS). |
| **Lateral Movement · `T1534` / `T1078`** (*BEC / Wire Fraud*) | `MITRE_BEC_WIRE_FRAUD` / `COMPROMISED_KNOWN_SENDER` | **+38** *(+Alerta BEC)* | Urgencia/confidencialidad + cambio de cuenta bancaria/nómina/IBAN/tarjetas de regalo, o cuenta conocida comprometida. |
| **Credential Access · `T1557` / `T1539`** (*AiTM Session Theft*) | `MITRE_AITM_SESSION_THEFT` | **+36** | Patrones de proxy inverso (Evilginx/Tycoon2FA) con correo precargado y urgencia de sesión expirada. |
| **Command & Control · `T1219`** (*Remote Access Software*) | `MITRE_REMOTE_ACCESS_ABUSE` | **+34** | Correos de soporte/reembolso que piden instalar AnyDesk, TeamViewer, Quick Assist, RustDesk o ScreenConnect. |
| **Initial Access · `T1566.002/.003` · `T1598.004` · `T1656`** | `MITRE_CREDENTIAL_HARVEST_PATH`, `MITRE_SPEARPHISHING_SERVICE`, `MITRE_VOICEMAIL_LURE`, `MITRE_BRAND_HELPDESK_IMPERSONATION` | **+25 a +32** | Rutas de kits de phishing, abuso de Forms/Firebase/Pages/SharePoint, buzones de voz falsos y suplantación de Mesa de Ayuda TI. |

### 3.3 Ejemplos Prácticos de Clasificación
- 🟢 **Verde (`10/100` — Seguro):** Boletín legítimo con `SPF/DKIM/DMARC PASS` (+0) y un enlace antiguo `http://` (+10) → **10 puntos (Verde)**.
- 🟠 **Naranja (`35/100` — Sospechoso):** Mensaje con lenguaje urgente (+15) y cabecera `Reply-To` en un dominio externo (+20) → **35 puntos (Naranja)** → Franja preventiva + registro en **Log SOC**.
- 🔴 **Rojo (`95/100` — Peligro):** `DMARC FAIL` (+35) + dominio Lookalike corporativo (`rniempresa.com`, +48) + enlace engañoso `.xyz` (+45 + +15), o ataque **ClickFix (`T1204.002`)** / **Device Code (`T1528`)** → **Rojo** → Franja roja + Escudo Activo de Clics + popup `"Tienes X/Y en Warning"` + notificación Chrome + registro en **Log SOC** + alerta Wazuh (`100902`–`100911`).

---

## 4. Franja de Alerta y Escudos Activos al Abrir un Correo

Cuando abres un correo clasificado como **Naranja (Sospechoso)** o **Rojo (Peligro)**, PhishEWarning inserta automáticamente una **franja compacta de una sola línea** encima del mensaje (no invasiva y configurable en **Ajustes**) indicando el veredicto, el motivo principal y el botón **`Detalles`** para ir directo al Side Panel. *(Los correos en Verde no muestran franja).*

Además, a partir de **`v3.6` – `v3.8`**, PhishEWarning te protege activamente en tres momentos críticos:

### 4.1 Escudo Activo de Clics (*Click-Time Link Shield*) — Cómo usarlo
Si haces clic por reflejo sobre un enlace peligroso dentro del correo (Lookalike, *Open Redirect*, homógrafo, IP directa, `javascript:`/`data:` o enlace externo en un correo Rojo), **PhishEWarning frena la apertura antes de que Chrome cargue el sitio** y muestra una ventana local con:
1. **Destino real final neutralizado (`hxxps://...`):** Si el atacante ocultó el destino detrás de un *Open Redirect*, aquí verás el servidor real al que te iba a enviar.
2. **Motivos de riesgo:** Lista clara de los hallazgos detectados.
3. **Qué botón elegir:**
   - **`Cancelar y mantenerme seguro`** *(recomendado — botón principal o tecla `Esc`)*: cierra el aviso sin abrir nada.
   - **`Revisar en VirusTotal ↗`**: consulta únicamente el dominio o la IP final en VirusTotal antes de decidir.
   - **`Abrir bajo mi riesgo`**: disponible solo para enlaces `http(s)://` si verificaste que se trata de un sitio legítimo *(bloqueado permanentemente para `javascript:` / `data:`)*.

*(Los enlaces limpios en correos Verdes nunca se interrumpen. Puedes activar o desactivar este escudo en **`Ajustes → Protección Activa`**).*

### 4.2 Escudo Visual Anti-Quishing sobre Códigos QR — Cómo usarlo
PhishEWarning decodifica localmente cualquier código QR presente en el correo (`BarcodeDetector + jsQR`, incluyendo imágenes adjuntas y vistas `/popout`):
- **Si el QR es de una firma corporativa legítima** (URL HTTPS segura o tarjeta de contacto vCard): se mantiene **100 % visible** (`QR Verificado`, `+0 pts`).
- **Si el QR es malicioso, dirige a un Lookalike, aparece en un correo de solo QR hacia dominio externo o está bloqueado por CORS en un correo sospechoso:** PhishEWarning **desenfoca y cubre físicamente la imagen en pantalla** para impedir que la cámara de tu teléfono lo escanee por error.
  - Pulsa **`Ver reporte`** para inspeccionar el destino neutralizado en el Side Panel.
  - Solo si estás seguro de que es legítimo, puedes pulsar **`Mostrar bajo mi riesgo`** (y volver a cubrirlo con **`Ocultar QR`**).

### 4.3 Escudo Anti-ClickFix sobre Portapapeles (`MITRE T1204.002`) — Cómo usarlo
Los ataques **ClickFix / Fake CAPTCHA** intentan engañarte para copiar un comando del correo y pegarlo en **Ejecutar (`Win + R`)** o en la **Terminal**:
1. Si seleccionas y copias (`Ctrl + C` / `Cmd + C`) dentro del correo un texto que contiene patrones de ejecución peligrosa (`powershell -enc/-w hidden/iex`, `mshta http`, `curl | bash`, `certutil -urlcache`, `cmd /c` con descarga), PhishEWarning muestra inmediatamente una alerta roja de pantalla local.
2. Pulsa el botón rojo **`Vaciar portapapeles ahora`** para borrar el comando de tu portapapeles en 1 clic y evitar pegarlo por accidente.
3. Puedes gestionar este escudo en **`Ajustes → Protección Activa → Escudo Anti-ClickFix de Portapapeles`**.

---

## 5. El Panel Lateral (Side Panel): Reporte Técnico Completo

### Cómo abrir el Panel Lateral
- **Apertura y minimizado automático (`v3.5+`):** Cuando navegas fuera de Gmail u Outlook Web, el Panel Lateral se **oculta automáticamente** para darte el 100 % de la pantalla. Al volver al correo y abrir cualquier mensaje (clic o tecla `Enter`), se **reactiva automáticamente en la pestaña `Reporte`**. Si lo cierras con `×` para leer a pantalla completa, permanece cerrado hasta que abras el siguiente correo.
- También puedes abrirlo manualmente haciendo clic en el **ícono de escudo rojo** en la barra de Chrome, en cualquier **punto de semáforo** de la bandeja, en el popup **`Tienes X/Y en Warning`** o en **`Detalles`** dentro de la franja del correo.

En la parte superior del panel verás el **logo oficial de PhishEWarning**, **`By Alfredo Charte`**, la insignia **`100% Local`**, el aviso **`⬆ Nueva vX.Y.Z`** (cuando haya una versión superior pública) y el botón **`Gmail API`**. En la pestaña **`Reporte`** verás:

### 5.1 Tarjeta de Puntaje de Riesgo (`0 – 100`) y Correlación Zero-Trust
Muestra el puntaje total, la barra de color del semáforo, el asunto, el remitente y el **desglose de 4 módulos**: **Cabeceras**, **URLs / QR**, **Contenido** y **MITRE**.
- **Correlación Zero-Trust en vivo (`v3.7+`):** Justo debajo de la tarjeta de puntaje aparece un aviso contextual **únicamente** cuando el correo abierto ataca directamente una vulnerabilidad local tuya (por ejemplo, phishing de credenciales/AiTM mientras tu cuenta no tiene MFA verificado, o entrega de malware mientras Chrome está desactualizado o sin escáner de descargas).

### 5.2 Autenticación de Cabeceras (`SPF`, `DKIM`, `DMARC`)
En la esquina superior derecha del panel verás el botón **`Gmail API`** (con un punto verde cuando está conectado o gris cuando está desconectado).
- Al conectarlo en Gmail (permiso de **solo lectura de cabeceras**), PhishEWarning consulta únicamente los resultados técnicos de verificación y los muestra en tres tarjetas:
  - **`SPF`**: Confirma si el servidor que envió el correo está autorizado por el dominio del remitente.
  - **`DKIM`**: Verifica que la firma digital del correo sea auténtica y que el mensaje no haya sido alterado en el camino.
  - **`DMARC`**: Confirma que el correo cumple con la política oficial de protección contra suplantación del dominio.
- **Colores de estado:**
  - 🟢 **`PASS`**: Validación aprobada.
  - 🟠 **`SOFTFAIL` / `NONE`**: Advertencia o sin firma configurada.
  - 🔴 **`FAIL`**: Fallo crítico de autenticidad (alta sospecha de suplantación).
  - ⚪ **`N/D`**: No disponible (aún no has conectado Gmail API o estás en Outlook Web).
- Debajo verás la comparación directa entre **`From`** (quien dice enviarlo, junto al botón manual **`VirusTotal ↗`** para revisar la reputación del dominio remitente), **`Reply-To`** (a quién le llegará tu respuesta si respondes) y **`Return-Path`** (ruta técnica real de envío).

### 5.3 Desglose Técnico de Hallazgos (Diccionario de Alertas)
Cada hallazgo incluye su severidad (**`ALTO`**, **`MEDIO`** o **`BAJO`**), los puntos sumados y una explicación clara. Estas son las alertas más frecuentes y qué significan:

- **Dominio espejo corporativo (`CORPORATE_LOOKALIKE_DOMAIN`):** El remitente, enlace o QR imita el **propio dominio corporativo** de tu buzón (ej. `rniempresa.com` vs `miempresa.com`) — señal crítica de fraude BEC.
- **Suplantación de marca / Typosquatting (`BRAND_LOOKALIKE_DOMAIN`):** El dominio imita visualmente en ASCII a una marca o banco protegido (`rnicrosoft.com`, `paypa1.com`, `banesc0-seguridad.com`) sin pertenecer a sus dominios oficiales.
- **Formulario de contraseñas / CSRF embebido (`EMBEDDED_CREDENTIAL_FORM` / `EMBEDDED_HTML_FORM_CSRF`):** El correo incrusta una etiqueta `<form>` con campo `<input type="password">` o envío `POST`/campos ocultos hacia un dominio externo. Nunca escribas claves ni envíes formularios dentro de un correo.
- **Engaño visual en el enlace (`HREF_MISMATCH`):** El texto visible dice una dirección legítima (ej. `banco.com`), pero al hacer clic el enlace apunta a un sitio diferente.
- **Caracteres homógrafos / Punycode (`xn--`):** El atacante usó letras de otros alfabetos (cirílico o griego) que lucen idénticas a letras latinas para imitar una marca conocida.
- **Redirección oculta (`OPEN_REDIRECT`):** El enlace usa un sitio conocido (como un buscador o portal legítimo) con parámetros como `?url=` o `?q=` para redirigirte a una página maliciosa.
- **Extensión de alto riesgo / IP directa:** El enlace apunta a una dirección IP numérica o a terminaciones frecuentemente abusadas en phishing (`.xyz`, `.top`, `.click`, `.zip`, `.tk`, etc.).
- **Protocolo peligroso (`javascript:` / `data:`):** Enlace capaz de ejecutar código o entregar archivos falsos directamente en el navegador (bloqueado permanentemente por el Link Shield).
- **Enlace sin cifrado HTTPS (`INSECURE_HTTP`):** Aviso de severidad baja cuando un enlace usa `http://` plano sin cifrar en lugar de `https://`.
- **Rastreador de clics externo con destino oculto (`OPAQUE_TRACKER_LINK`):** Aviso informativo cuando un enlace pasa por un rastreador de terceros distinto al dominio del remitente ocultando el destino final tras una cadena codificada larga.
- **Discrepancia `From` vs `Reply-To` / Suplantación en el nombre visible:** El nombre aparente imita a una empresa o persona conocida, pero la dirección real o de respuesta pertenece a otro dominio.
- **Image-based Phishing:** Correo con menos de 50 caracteres de texto y una imagen grande envuelta en un enlace (técnica usada para evadir filtros de texto).
- **Quishing (QR Phishing):** Se detectó un código QR malicioso o señuelo externo; PhishEWarning lo decodifica localmente (`BarcodeDetector + jsQR`, incluidos de fábrica) y lo desenfoca en pantalla.
- **Contradicción de adjuntos / HTML Smuggling:** El texto pide revisar una *"factura adjunta"*, pero no hay archivos adjuntos reales (solo un enlace), o adjunta archivos peligrosos (`.html`, `.svg`, `.iso`, `.docm`, `.exe`, o un `.zip` acompañado de contraseña en el texto).
- **Ofuscación Unicode / Texto oculto:** Presencia de caracteres invisibles o texto oculto por formato para burlar filtros antispam.

### 5.4 Enlaces Analizados (Desactivados / *Defanged*)
Todos los enlaces encontrados en el correo (incluyendo enlaces en imágenes, destinos de `<form>` y URLs extraídas de códigos QR) aparecen **neutralizados** para que sea imposible abrirlos por accidente:
- `https://` se reemplaza por `hxxps://` y los puntos del dominio se muestran como `[.]` (ejemplo: `hxxps://xn--bnco-2oa[.]xyz/login`).
- Cada enlace muestra su puntaje propio (`0–100`), su origen (**`Enlace`**, **`Imagen enlazada`**, **`Formulario HTML`** o **`Código QR`**), la cadena de redirección si existe un *Open Redirect*, el botón **`VirusTotal ↗`** (consulta manual solo por dominio o IP) y el botón **`Copiar`** para enviarlo de forma segura a tu equipo de TI o guardarlo como evidencia.

---

## 6. Uso del Laboratorio Forense (Pestaña `Lab Forense`)

Al hacer clic en la pestaña **`Lab Forense`** en la parte superior del Panel Lateral, accedes a dos herramientas 100 % locales pensadas tanto para verificaciones rápidas como para analistas de TI y ciberseguridad:

### 6.1 Inspector Local de URLs
Sirve para comprobar cualquier enlace sospechoso que recibas por **WhatsApp, SMS, redes sociales, un PDF o un correo** sin abrirlo en el navegador:
1. Pega el enlace en el campo **Inspector Local de URLs**.
2. Haz clic en **`Analizar URL`** (o presiona **Enter**).
3. PhishEWarning evaluará localmente Punycode, alfabetos mixtos, IPs, TLDs de riesgo, protocolos peligrosos, enlaces sin cifrado (`http://`), rastreadores de clics ofuscados y redirecciones recursivas (*Open Redirects*), devolviendo la URL desactivada y el listado de alertas sin realizar ninguna conexión a internet. Si deseas contrastar la reputación externa, puedes pulsar manualmente **`VirusTotal ↗`** (consulta solo el dominio o la IP).

### 6.2 Decodificador Base64 / UTF-16LE (PowerShell / Sysmon)
Pensado para especialistas IT y analistas de incidentes que investigan comandos sospechosos extraídos de registros (como **Sysmon** o alertas de EDR):
1. Pega una cadena en Base64 o el comando completo (por ejemplo, `powershell.exe -NoP -W Hidden -EncodedCommand ...`).
2. Deja el selector en **`Detección automática (UTF-16LE / UTF-8)`** (o elige manualmente UTF-16LE / UTF-8).
3. Haz clic en **`Decodificar`**.
4. La herramienta revelará el texto oculto en tu navegador y resaltará automáticamente **indicadores de compromiso (IOCs)** como `Invoke-Expression / IEX`, `DownloadString`, `Net.WebClient`, `FromBase64String`, `ExecutionPolicy Bypass`, `cmd.exe` o URLs embebidas. Puedes copiar el resultado con el botón **`Copiar`**.

---

## 7. Log Forense / SOC (Retención 30 días) e Integración con Wazuh SIEM (Pestaña `Log SOC`)

Al hacer clic en la pestaña **`Log SOC`** del Panel Lateral, accedes al registro forense local pensado para **respuesta a incidentes (DFIR)** y equipos **SOC**:

### 7.1 Qué registra y cómo protege tu privacidad
- **Gráfica de torta de las 3 categorías (Seguros, Sospechosos y Peligro):** En la cabecera de **`Log SOC`** verás una gráfica de torta en tiempo real con la proporción exacta (`cantidad` y `%`) de correos **Verdes (Seguros)**, **Naranjas (Sospechosos)** y **Rojos (Peligro)** analizados en los últimos 30 días. En la lista de incidentes únicamente se guardan **Naranjas** y **Rojos** para mantenerla limpia y enfocada.
- **Fecha y hora real del correo:** Cada incidente muestra la **fecha y hora real en la que recibiste el correo** (tomada de `internalDate` / cabecera `Date` de Gmail o de la fecha del mensaje en bandeja) para que puedas localizarlo rápidamente en tu correo.
- **Sincronización en tiempo real con tu bandeja:** Cuando eliminas un correo en **Gmail** u **Outlook Web** (desde la bandeja, desde la vista de lectura o con teclado `#` / `Delete`), **PhishEWarning** lo quita automáticamente del **Log SOC** en tiempo real y actualiza la gráfica y el contador al instante. Además, con Gmail API conectada, reconcilia automáticamente correos en Papelera o eliminados previamente.
- **Retención máxima de 30 días (1 mes) y 100 % local:** Purga automáticamente eventos mayores a 30 días y almacena localmente (`chrome.storage.local`) únicamente evidencia forense estructurada (`event_id`, `received_at`, `first_seen_at`, identidades, `SPF`/`DKIM`/`DMARC`, adjuntos, técnicas **MITRE ATT&CK** e **IOCs neutralizados**).

### 7.2 Filtros, Acciones Rápidas y Formatos de Exportación (DFIR / SOC / Wazuh)
Puedes filtrar el historial por **`Todos`**, **`Solo Rojos`** o **`Solo Naranjas`** y exportar en tres formatos estándar:
1. **`Wazuh (.ndjson)`:** Genera un archivo JSON Lines (un evento JSON por línea con `"integration": "phishewarning"`) listo para ser ingerido por el decodificador JSON nativo de **Wazuh Agent** (`<log_format>json</log_format>`).
2. **`DFIR (.json)`:** Exporta un expediente forense completo con metadatos de cadena de custodia, resumen de IOCs únicos, técnicas MITRE observadas y todos los hallazgos detallados.
3. **`SOC (.csv)`:** Exporta una tabla lista para Excel o herramientas de ticketing SOC, con protección integrada contra **CSV Formula Injection**.
4. **Acciones rápidas por incidente:** Cada tarjeta del historial incluye:
   - **`Abrir correo ↗`** (junto a `VirusTotal ↗`): abre directamente ese correo en tu pestaña de Gmail/Outlook Web para examinarlo, **marcarlo como spam** o eliminarlo en un clic.
   - **`VirusTotal ↗`**: consulta manual del dominio remitente en VirusTotal.
   - **`Copiar JSON Wazuh`** y **`Quitar`**: copia del evento NDJSON o descarte individual del registro.

### 7.3 Integración con Wazuh SIEM (Sin abrir permisos de red en Chrome)
Para mantener el principio de mínimo privilegio y la privacidad 100 % local, PhishEWarning **no envía datos directamente por red al SIEM**. En su lugar, incluye un paquete completo de integración en la carpeta [`integrations/wazuh/`](./integrations/wazuh/):
- [`integrations/wazuh/phishewarning_rules.xml`](./integrations/wazuh/phishewarning_rules.xml): Reglas Wazuh 4.x **`100900`–`100907`** con mapeo MITRE ATT&CK y regla de correlación de campaña (`100907`, 3 alertas rojas en 5 minutos).
- [`integrations/wazuh/ossec_localfile_snippet.xml`](./integrations/wazuh/ossec_localfile_snippet.xml): Bloque `<localfile>` listo para el `ossec.conf` del Wazuh Agent en Windows o Linux.
- **[`integrations/wazuh/README_WAZUH.md`](./integrations/wazuh/README_WAZUH.md)**: Guía paso a paso de despliegue y pruebas con `wazuh-logtest`.

---

## 8. Protección de Descargas: VirusTotal (`VT4Browsers + Google TI`), McAfee WebAdvisor y Auditoría en Chrome

**PhishEWarning** analiza correos y adjuntos de forma 100 % local antes de hacer clic (detectando extensiones peligrosas, `.zip` con contraseña y *HTML Smuggling*), y está diseñado para complementarse en **defensa en profundidad** con un **escáner de archivos descargados en Chrome** como **VT4Browsers + Google TI** o **McAfee WebAdvisor**.

### 8.1 Auditoría automática de Escáner de Descargas dentro de PhishEWarning
En la parte superior de la pestaña **`Reporte`** del Side Panel aparecerá la tarjeta **`Escáner de Descargas (Chrome)`** cuando aún no se haya verificado o si existe un riesgo:
1. Pulsa **`Verificar`** (solicita únicamente el permiso opcional `management` de Chrome para leer en local qué extensiones de seguridad tienes activas; PhishEWarning nunca envía esa lista a internet).
2. PhishEWarning comprueba si cuentas con **VT4Browsers + Google TI**, **McAfee WebAdvisor**, **Microsoft Defender Browser Protection**, **Malwarebytes Browser Guard**, **Bitdefender TrafficLight**, **Avast/AVG Online Security**, **Norton Safe Web**, **Kaspersky Protection**, **ESET** o **Trend Micro**:
   - 🟢 **Si hay al menos una activa (`Protegido` — Verde):** la tarjeta se **oculta automáticamente** para mantener el Side Panel limpio y sin ruido visual. Si más adelante desactivas o desinstalas tu escáner de descargas, PhishEWarning detecta el cambio y vuelve a mostrar la alerta automáticamente.
   - 🟠/🔴 **Si no tienes ninguna activa o está desactivada (`Riesgo: Sin escáner`):** PhishEWarning muestra la tarjeta de alerta directamente dentro de la app explicando los **riesgos** (un adjunto `.pdf`, `.zip`, `.iso`, `.docm` o `.html` descargado no tendría segunda capa antivirus en el navegador frente a *infostealers* o ransomware) y te indica las **medidas concretas** con enlaces directos para instalar **VT4Browsers** o **McAfee WebAdvisor**.

### 8.2 Configuración recomendada para `VT4Browsers + Google TI`
Es **altamente recomendable mantener esta configuración** dentro de `VT4Browsers + Google TI` → pestaña **`Scan and Upload Settings`**:
- ☑ **`Scan downloads with VirusTotal`** *(Activado)* — analiza los archivos descargados contra más de 70 motores antivirus.
- ☑ **`Show 'Send to VirusTotal' prompt when downloading files`** *(Activado — clave para tu privacidad)* — te pregunta antes de subir cada archivo, evitando enviar documentos confidenciales (facturas, contratos, nóminas) a la comunidad pública de VirusTotal por accidente.
- ☐ **`Pause downloads when sending to VirusTotal`** *(Opcional)* — puedes marcarlo si deseas que Chrome pause la descarga hasta revisar el veredicto en VirusTotal.
- ☑ **`Send anonymous passive DNS data to VirusTotal`** *(Opcional según preferencia)* — aporta resolución DNS pasiva anónima sin vincularla a tu usuario.
- En la pestaña **`Augment Settings`**: usa el modo **Highlighting (Click-to-Query)** en Gmail y Outlook Web para consultar únicamente los indicadores que elijas manualmente.

### 8.3 Botón manual `VirusTotal ↗` en PhishEWarning y uso con McAfee WebAdvisor
- **Botón manual `VirusTotal ↗`:** Disponible junto al dominio remitente (`From`), en cada URL analizada, en **`Lab Forense`** y en **`Log SOC`**. Consulta únicamente el **dominio** o la **IP** al hacer clic (cero envíos automáticos y sin exponer tokens `?token=...`).
- **Compatibilidad con `McAfee WebAdvisor`:** Si ya cuentas con **McAfee WebAdvisor** activo en Chrome (análisis de sitios y descargas), PhishEWarning lo detecta automáticamente como capa activa de protección y trabaja en paralelo sin conflictos.

### 8.4 Validador de Versión de Google Chrome (Alertas de Gravedad MEDIA / CRÍTICA)
PhishEWarning valida automáticamente si tu navegador Google Chrome tiene los parches de seguridad vigentes (comparando contra la API pública oficial de Google VersionHistory sin enviar ningún dato personal, con respaldo 100 % offline) y solo muestra la tarjeta **`Google Chrome`** cuando realmente necesitas actuar:
- 🟢 **`Al día` (0 o hasta 1 versión mayor detrás — Verde):** Tu Chrome está actualizado o dentro del margen normal de despliegue gradual oficial de Google. La alerta pasa a **Verde** y se **oculta automáticamente** para no interrumpir tu lectura.
- 🟠 **`Gravedad MEDIA` (2 versiones mayores detrás — Naranja):** Existen múltiples parches de seguridad pendientes de aplicar (o falta reiniciar Chrome para completar una actualización descargada). Muestra la alerta naranja en el Side Panel y dispara notificación nativa de Chrome.
- 🔴 **`Gravedad CRÍTICA` (3 o más versiones mayores detrás — Rojo):** Versión sin soporte de seguridad activo, expuesta a vulnerabilidades críticas (*Use-After-Free* o escape de sandbox). Muestra la alerta roja, dispara **notificación crítica prioritaria** de Chrome y ofrece el botón directo **`Actualizar Chrome ahora ↗`** que abre `chrome://settings/help`.

### 8.5 Higiene de Seguridad de Google Chrome (7 Controles · Auto-ocultación al 7/7 en Verde)
En la pestaña **`Reporte`** del Side Panel encontrarás la tarjeta interactiva **`Higiene de Chrome`**, diseñada para completar los **7 ajustes esenciales de endurecimiento de Chrome** (~10 minutos en total) con accesos directos a cada sección de `chrome://settings/...`. **Cuando los 7 controles están en Verde, la alerta se oculta automáticamente** (con el enlace discreto `Higiene Chrome ✓` en el pie del panel para revisarla cuando quieras):

1. **Actualiza Google Chrome a la última versión (`1 min` — validado automáticamente):** Abre **Más (`⋮`) → Ayuda → Información de Google Chrome** (`chrome://settings/help`). Si hay una actualización pendiente (como parches para vulnerabilidades *zero-day*), espera a que se descargue y reinicia el navegador. *Verificación:* la pantalla muestra que Google Chrome está actualizado o deja de aparecer el botón de reiniciar (PhishEWarning marca este paso en Verde automáticamente cuando estás al día o hasta 1 versión atrás).
2. **Activa la Protección mejorada en Navegación segura (`1 min`):** Ve a **Más → Configuración → Privacidad y seguridad → Seguridad** (`chrome://settings/security`) y, dentro de **Navegación segura**, selecciona **Protección mejorada**. Evita ignorar las advertencias rojas del navegador (*Visitar este sitio no seguro* o *Descargar archivo peligroso*). *Verificación:* el selector radial queda marcado en **Protección mejorada**.
3. **Verifica que esté activo Usar siempre conexiones seguras (HTTPS) (`1 min`):** En **Seguridad → Conexiones seguras**, confirma que **Usar siempre conexiones seguras** esté activado (predeterminado para sitios públicos desde Chrome 154, octubre de 2026). Selecciona advertencias sobre sitios públicos si accedes a intranets HTTP, o públicos y privados para alertas estrictas en ambos. *Verificación:* el interruptor permanece encendido y Chrome advierte antes de cargar sitios sin HTTPS.
4. **Configura un DNS seguro con filtrado contra malware (`2 min`):** En **Seguridad → Opciones avanzadas**, activa **Usar DNS seguro** con un proveedor personalizado para no volver a consultas sin cifrar y bloquear dominios maliciosos. Opción gratuita recomendada (**Cloudflare bloqueo de malware**): introduce la URL DoH `https://security.cloudflare-dns.com/dns-query` (puedes copiarla en un clic desde la tarjeta). *Verificación:* visita `https://malware.testcategory.com/` y comprueba que la carga del dominio de prueba queda bloqueada.
5. **Limita la optimización de JavaScript en sitios desconocidos (`1 min`):** En **Seguridad**, abre **Administra la optimización y la seguridad de JavaScript** y selecciona **Inhabilitar automáticamente los optimizadores de JavaScript en sitios desconocidos** (mantiene el rendimiento fluido en páginas habituales y reduce la superficie de ataque en sitios nuevos). *Verificación:* la opción queda seleccionada y tus páginas frecuentes cargan con normalidad.
6. **Endurece descargas, ventanas emergentes y notificaciones (`2 min`):** Entra a `chrome://settings/downloads` y activa **Preguntar dónde se guardará cada archivo antes de descargarlo** para frenar descargas silenciosas y revisar nombre y extensión. Luego en **Configuración de sitios** (`chrome://settings/content`) comprueba: **Ventanas emergentes y redirecciones** (bloqueadas por defecto), **Descargas automáticas** (sin permisos innecesarios) y **Notificaciones** (bloquea o elimina cualquier dominio desconocido que pueda enviar falsos avisos de virus). *Verificación:* al descargar cualquier archivo se abre el cuadro para elegir destino y en Notificaciones solo figuran sitios legítimos.
7. **Ejecuta la Verificación de seguridad y depura extensiones (`2 min`):** Entra a **Configuración → Privacidad y seguridad → Verificación de seguridad** (`chrome://settings/safetyCheck`) y confirma también **Advertirme si se hackeó una contraseña en una violación de la seguridad de los datos**. Después, en **Extensiones** (`chrome://extensions`), desactiva o elimina cualquier complemento que no uses o no reconozcas. *Verificación:* la Verificación de seguridad no muestra alertas pendientes y solo conservas extensiones de confianza.

### 8.6 Auditoría Local Zero-Trust: Madurez MFA / Passkeys y Extensiones Riesgosas (`0 permisos nuevos`)
Sin instalar agentes ni solicitar permisos invasivos, la tarjeta **`Postura Zero-Trust y MFA`** (en la pestaña **`Reporte`**) calcula un índice **0–100 %** de la seguridad real de tu equipo y tu cuenta, y se **oculta automáticamente al alcanzar el 100 % en Verde** (siempre accesible desde `Postura Zero-Trust ✓` en el pie del panel):

1. **Cómo auditar y mejorar tu MFA (2FA / Passkeys FIDO2) paso a paso:**
   - En la tarjeta **`Postura Zero-Trust y MFA`**, revisa la capacidad detectada automáticamente en tu equipo: PhishEWarning consulta localmente la API WebAuthn (`PublicKeyCredential`) para indicarte si tu dispositivo soporta **Passkeys / biometría FIDO2** (Windows Hello, Touch ID o llave física USB).
   - Haz clic en el acceso directo oficial correspondiente a tu buzón:
     - **Cuenta de Google / Gmail:** botón **`Revisar 2FA Google ↗`** (`myaccount.google.com/security`).
     - **Cuenta Microsoft / Outlook:** botón **`Revisar 2FA Microsoft ↗`** (`account.microsoft.com/security`).
   - En el selector **`Nivel MFA de tu cuenta`**, marca el nivel que tienes activo para calibrar tu postura real:
     - 🔴 **`Sin MFA`** — riesgo crítico ante robo de contraseñas (`T1598`).
     - 🟠 **`Solo SMS`** — vulnerable a *SIM Swapping* y *Adversary-in-the-Middle* (`T1557`).
     - 🟢 **`App Autenticadora (TOTP)`** — buena protección (Google Authenticator, Microsoft Authenticator, Authy).
     - 🛡️ **`Passkey / FIDO2 (Recomendado)`** — protección resistente a phishing AiTM porque valida criptográficamente el dominio real.
2. **Cómo auditar extensiones de Chrome con permisos riesgosos:**
   - Si ya aprobaste el permiso opcional `management` (el mismo que verifica el Escáner de Descargas), PhishEWarning revisa localmente el resto de tus extensiones instaladas y alerta **únicamente** si encuentra extensiones con señales de alto riesgo:
     - Instaladas fuera de Chrome Web Store (`sideload` o modo desarrollo distinto a PhishEWarning).
     - Con permisos invasivos capaces de robar sesiones o interceptar tráfico (`debugger`, `proxy`, o combinación `cookies` + acceso a todos los sitios `<all_urls>`).
   - Haz clic en **`Gestionar extensiones ↗`** (`chrome://extensions`) para desactivar o eliminar cualquier complemento que no reconozcas y luego pulsa **`Re-auditar`**.
3. **Correlación contextual en vivo dentro de cada correo:**
   - Si abres un correo que intenta robar credenciales o sesión (`T1598`, `T1557` AiTM, `T1528`) mientras tu postura indica **MFA desactivado o solo SMS**, PhishEWarning muestra un **aviso contextual en vivo** dentro del propio Reporte recordándote el riesgo real sobre tu cuenta.
   - Del mismo modo, si abres un correo con adjuntos maliciosos o *ClickFix* mientras tienes **Chrome desactualizado** o **sin escáner de descargas**, correlaciona la amenaza del correo con la vulnerabilidad local pendiente.

---

## 9. Ajustes: Motor MITRE ATT&CK, Apariencia, Protección Activa y Control de Versión

Para integrarse de forma natural y mantener máxima protección frente a nuevas técnicas de phishing, **PhishEWarning v3.8.0** adopta automáticamente el **mismo fondo y tema configurado en tu Google Chrome** (Oscuro `#202124` o Claro `#ffffff`) en tiempo real en todas sus vistas (`Reporte`, `Lab`, `Log SOC` y `Ajustes`) — incluidos los **badges de la bandeja**, los **escudos activos** y el **popup flotante** — con **pestañas fijas (*sticky*)**, **notificaciones toast flotantes**, **buscador instantáneo en `Log SOC`** (por remitente, asunto o técnica MITRE) y **navegación por teclado (`←`/`→`)**:

- **Motor MITRE ATT&CK Auto-Actualizable + Re-escaneo en vivo (`Ajustes → Motor MITRE ATT&CK`):**
  - Sincroniza automáticamente cada **12 horas** (o al pulsar **`Actualizar TTPs`**) el catálogo declarativo oficial `feeds/mitre-phishing-ttps.json` y verifica la última versión publicada en el catálogo STIX oficial de MITRE ATT&CK (`v20.0+`).
  - Cuando llegan nuevas reglas, **re-escanea automáticamente en vivo las filas visibles y el correo abierto en Gmail/Outlook** sin necesidad de recargar la página. Además, el repositorio incluye un flujo semanal de GitHub Actions (`.github/workflows/mitre-ttp-watch.yml`) que vigila nuevas publicaciones oficiales de MITRE ATT&CK STIX.
  - Es **100 % pull-only y privado**: únicamente descarga reglas JSON declarativas validadas contra esquema y ReDoS (cero `eval`, cero ejecución de código remoto) sin enviar jamás información de tus correos.
- **Apariencia (Tema Chrome + Matiz opcional):**
  - En modo **Automático (Chrome)** sigue al instante los cambios entre **Claro (`#ffffff`)** y **Oscuro (`#202124`)** del navegador. También puedes fijar **Oscuro** o **Claro** manualmente y elegir entre 5 colores de acento (*Azul Chrome, Verde Azulado, Esmeralda, Lavanda, Carmesí*) para igualar temas personalizados de Chrome.
- **Protección Activa y Notificaciones (`Ajustes → Protección Activa y Notificaciones`):** Puedes encender o apagar en tiempo real y de forma independiente estos **5 controles** (más el auto-actualizador MITRE), sin desactivar jamás la evaluación Zero-Trust:
  1. **Escudo Activo de Clics (*Click-Time Link Shield*):** intercepta clics en enlaces de alto riesgo, *Open Redirects*, homógrafos y *Lookalikes* para mostrar su destino real neutralizado antes de abrirlos *(activado por defecto)*.
  2. **Escudo Anti-ClickFix (Portapapeles):** detecta al instante si copias comandos de `PowerShell`, `mshta`, `curl | bash` o `certutil` desde un correo y te permite vaciar el portapapeles en 1 clic *(activado por defecto)*.
  3. **Notificaciones de Chrome:** alertas nativas del navegador ante correos peligrosos o Chrome desactualizado.
  4. **Popup flotante en bandeja (`Tienes X/Y en Warning`):** aviso discreto en la esquina inferior derecha cuando existen correos Rojos visibles (desaparece automáticamente al eliminarlos o al apagar este interruptor).
  5. **Franja discreta dentro del correo:** línea compacta no invasiva de una sola fila encima de correos en Naranja o Rojo al abrirlos, con acceso directo a **`Detalles`**.
- **Control Automático de Versión Pública (`Ajustes → Control de Versión`):**
  1. PhishEWarning compara automáticamente en modo *pull-only* (sin enviar telemetría) tu **versión instalada** contra la **última versión pública** publicada en `acharteb/PhishEWarning-Public/releases/version.json`.
  2. Si hay una versión nueva disponible, aparece automáticamente el botón **`⬆ Nueva vX.Y.Z`** en la barra superior del Panel Lateral y en **`Ajustes → Control de Versión`**.
  3. También puedes verificar manualmente en cualquier momento entrando a **`Ajustes → Control de Versión`** y pulsando **`Verificar`**.
  4. Al pulsar **`Descargar vX.Y.Z (.zip)`**, obtienes directamente el paquete oficial verificado del repositorio público (solo descomprime sobre tu carpeta fija y pulsa **`↻ Recargar`** en `chrome://extensions`).
- **Política Zero-Trust Pura (sin exclusiones ni listas blancas):**
  - **Validación completa siempre activa:** PhishEWarning **nunca omite el análisis ni baja a `0/100`** ningún correo y no mantiene listas blancas por remitente ni dominio. Todos los correos sin excepción son monitoreados y evaluados íntegramente contra los 4 módulos, el motor de *Lookalikes* (`T1583.001`), formularios HTML embebidos y las 16 TTPs de MITRE ATT&CK (incluyendo fraude BEC `T1534 / T1078`).
- **Endurecimiento Interno MV3 y AppSec OWASP ASVS (`v3.6.1 – v3.7.1`):**
  - **Separación estricta de privilegios y HTTPS obligatorio:** Todas las acciones administrativas (Log SOC, ajustes, OAuth y actualizaciones) están bloqueadas para scripts de página y reservadas exclusivamente al Panel Lateral interno (`chrome-extension://<id>/ui/...`), con validación de marco principal (`frameId === 0`) y protocolo `https://` estricto.
  - **CSP anti-exfiltración y anti-fingerprinting:** Política estricta `connect-src` limitada a los 3 dominios oficiales de consulta (`gmail.googleapis.com`, `raw.githubusercontent.com`, `versionhistory.googleapis.com`), `use_dynamic_url: true`, URLs de actualización fijadas al repositorio oficial `acharteb/PhishEWarning-Public`, *rate limiting* por pestaña, límites de tamaño de payload, timeouts `AbortController` y errores genéricos sin exposición interna.
- **Panel Lateral Inteligente (Auto-minimizado fuera del correo + Auto-apertura en `Reporte`):**
  - **Fuera de Gmail / Outlook Web:** Si cambias a otra pestaña o navegas a una URL diferente, PhishEWarning **oculta automáticamente** el Panel Lateral para liberar el 100 % de tu pantalla.
  - **Al abrir cualquier correo:** Al regresar a Gmail u Outlook Web y abrir un correo (con clic o tecla `Enter`), el Panel Lateral se **activa automáticamente en la pestaña `Reporte`** para mostrar el veredicto (**Seguro**, **Sospechoso** o **Peligro**).
  - **Ciclo interactivo al cerrar:** Si cierras el Panel Lateral intencionalmente (`×`) para leer a pantalla completa, permanece cerrado sin interrumpirte; el ciclo se repite automáticamente la próxima vez que abras otro correo.
- **Limpieza automática al cerrar el correo:** Cuando cierras un mensaje y vuelves a la bandeja de entrada, la pestaña **Reporte** vuelve a su estado limpio hasta que abras el siguiente correo.

---

## 10. ¿Qué hacer si PhishEWarning marca un correo en Naranja o Rojo?

Sigue esta regla práctica de **5 pasos**:
1. **No hagas clic** en enlaces ni botones dentro del correo (y si hiciste clic por error y apareció el **Escudo Activo de Clics**, pulsa **`Cancelar y mantenerme seguro`**).
2. **No descargues ni abras** archivos adjuntos (especialmente `.html`, `.zip` con contraseña, `.iso`, `.docm` o `.exe`) ni pegues comandos en `Win+R` o Terminal (si copiaste un comando sospechoso, pulsa **`Vaciar portapapeles ahora`**).
3. **No escanees códigos QR** bloqueados por el **Escudo Visual Anti-Quishing** con tu teléfono.
4. **Verifica por un canal oficial independiente:** Si el correo afirma ser de tu banco, servicio o empresa, cierra el correo y entra escribiendo tú mismo la dirección oficial en el navegador o llama al número oficial.
5. **Reporta o elimina el mensaje:** Usa el botón **Informar de phishing** de Gmail/Outlook (y si cuentas con equipo SOC/DFIR, exporta la evidencia desde la pestaña **`Log SOC`** en formato **Wazuh `.ndjson`**, **DFIR `.json`** o **SOC `.csv`**).

---

## 11. Notas Prácticas, Múltiples Perfiles y Limitaciones Conocidas

- **Uso con múltiples perfiles de correo (Personal + Corporativo):**
  - **Recomendación óptima — Perfiles separados de Chrome:** Crea un perfil de Chrome para tu correo personal y otro para tu correo corporativo (clic en tu avatar arriba a la derecha de Chrome → **`Añadir`**) e instala PhishEWarning en cada perfil. Así cada perfil mantiene **100 % aislados** su propio `Log SOC`, su propia conexión OAuth de Gmail API, su propia evaluación de postura MFA y su propio **dominio corporativo detectado automáticamente** para alertas de *Lookalike* (`CORPORATE_LOOKALIKE_DOMAIN`).
  - **Si usas varias cuentas dentro del mismo perfil de Chrome (ej. `/mail/u/0/` y `/mail/u/1/`):** El análisis local de enlaces, QR, adjuntos, Escudo Activo de Clics, Anti-ClickFix y las 16 TTPs MITRE funciona normalmente en todas las pestañas de Gmail y Outlook Web. Sin embargo, el `Log SOC` se comparte dentro de ese perfil y la conexión OAuth de Gmail API (SPF/DKIM/DMARC) se vincula a la cuenta de Google con la que autorizaste el perfil; por ello, para separar trabajo y vida personal, siempre es mejor usar perfiles separados de Chrome.
- **Correos en Outlook Web:** En Outlook Web funcionan todos los análisis locales (semáforo, Escudo Activo de Clics, Escudo Visual QR, Anti-ClickFix, *Lookalikes*, formularios HTML embebidos, homógrafos, Open Redirects, urgencia, *Image-based Phishing*, adjuntos, franja discreta y Log SOC). La consulta automática de cabeceras `SPF`/`DKIM`/`DMARC` mediante OAuth aplica únicamente a **Gmail** (vía Gmail API).
- **Posibles falsos positivos menores:** Algunos boletines comerciales o plataformas de correo masivo utilizan dominios distintos en `Return-Path` o acortadores de enlaces. PhishEWarning pondera esos casos con puntajes bajos cuando `DKIM` y `DMARC` son válidos, pero siempre revisa el desglose del Side Panel si tienes dudas sobre un correo en Naranja.
- **Imágenes bloqueadas por CORS al escanear QR:** Algunas imágenes alojadas en servidores externos restringen la lectura de píxeles en `<canvas>` por seguridad del navegador; en esos casos, si el correo es sospechoso o de solo QR, el **Escudo Visual Anti-Quishing** cubre preventivamente la imagen en pantalla y mantiene la alerta activa.
- **Desconectar Gmail API en cualquier momento:** Si ya no deseas que la extensión consulte cabeceras de Gmail, haz clic en **`Desconectar Gmail`** en la esquina superior derecha del Side Panel.

---

## 12. Arquitectura Técnica, Lenguajes y Frameworks

PhishEWarning está desarrollado con una arquitectura **Zero-Framework (JavaScript nativo sin dependencias pesadas en tiempo de ejecución)** para maximizar la velocidad, reducir la superficie de ataque y permitir auditorías directas del código fuente bajo una política CSP estricta (`script-src 'self'`):

| Capa / Componente | Tecnología / Estándar utilizado | Propósito en PhishEWarning |
| :--- | :--- | :--- |
| **Plataforma de Extensión** | **Chrome Extensions Manifest V3 (MV3)** | Service Worker (`background.js`), Content Script aislado (`content.js`) y Side Panel nativo (`ui/sidepanel.html`). |
| **Lenguaje Principal** | **JavaScript moderno (ES2022 / ES Modules nativos)** | Motor de riesgo 0–100, analizadores locales (`analyzers/*.js`), lógica del Panel Lateral y exportación forense sin *bundlers* ni transpiladores. |
| **Framework UI / Frontend** | **Zero-Framework (Vanilla JS + DOM API segura)** | Cero frameworks pesados (sin React/Angular/jQuery en *runtime*); construcción estricta con `document.createElement` y `textContent` (cero `innerHTML` / `eval` — resistente a XSS). |
| **Interfaz y Estilos** | **HTML5 semántico + CSS3 + SVG puro** | Panel Lateral adaptable al tema nativo de Chrome (`prefers-color-scheme`, variables CSS, Flexbox/Grid) y gráfica de torta SVG sin librerías externas. |
| **APIs Nativas del Navegador** | **Chrome MV3 & Web APIs** | `chrome.sidePanel`, `chrome.identity` (OAuth 2.0 `gmail.readonly`), `chrome.storage` (`local`/`session`), `chrome.notifications`, `chrome.management` (opcional), `MutationObserver`, `Canvas 2D` y `BarcodeDetector`. |
| **Librería Local Empaquetada** | **`jsQR` (`lib/jsQR.js`, Apache-2.0)** | Única librería de terceros incluida localmente (auditada sin `eval` ni red) como respaldo para decodificar códigos QR en `<canvas>`. |
| **Inteligencia y SIEM** | **JSON declarativo (anti-ReDoS), MITRE ATT&CK STIX v20, NDJSON, CSV y XML** | Feed auto-actualizable `feeds/mitre-phishing-ttps.json`, exportación DFIR/SOC y reglas **Wazuh SIEM 4.x** (`integrations/wazuh/phishewarning_rules.xml`). |
| **Pruebas y Automatización** | **Node.js 22, Bash, GitHub Actions y GitHub Pages** | Pruebas unitarias en Node, vigilante semanal MITRE STIX (`.github/workflows/mitre-ttp-watch.yml`) y publicación automática de releases. |

---

> 📖 ¿Aún no instalaste la extensión? Consulta la guía paso a paso en **[Manual de Instalación (`MANUAL_INSTALACION.md`)](./MANUAL_INSTALACION.md)**.

**Todos los Derechos reservados: Alfredo Charte (Especialista IT y Ciberseguridad)**
