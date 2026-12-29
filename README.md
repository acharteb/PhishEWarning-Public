# PhishEWarning — Descarga Oficial, Presentación y Manual de Instalación

> **Todos los Derechos reservados: Ing. Alfredo Charte (Especialista IT y Ciberseguridad)**

Extensión de Google Chrome (**Manifest V3**, **100 % local / Zero-Trust sin exclusiones**) para **Gmail** y **Outlook Web**. Evalúa **todos los correos sin excepción** contra cabeceras **SPF / DKIM / DMARC**, homógrafos, *Open Redirects*, *Quishing* (con decodificador local `BarcodeDetector + jsQR` sin falsos positivos en firmas corporativas), **16 TTPs de MITRE ATT&CK v20.0** auto-actualizables y genera **Log Forense / SOC (30 días)** compatible con **Wazuh SIEM**.

![Bandeja de entrada con PhishEWarning v3.5.0](./docs/screenshots/01-bandeja-semaforo-popup.png)

---

## Descarga y Guías Interactivas (Última Versión: `v3.5.0`)

- 📦 **[Descargar PhishEWarning v3.5.0 (.zip)](https://github.com/acharteb/PhishEWarning-Public/raw/main/releases/PhishEWarning-latest.zip)** *(paquete oficial listo para instalar en Chrome + ambos manuales HTML con capturas incluidos)*
- 🎯 **[Presentación Interactiva y Guía de Uso v3.5.0 (Web con Capturas Reales)](https://acharteb.github.io/PhishEWarning-Public/)** *(modo documento y modo diapositivas con teclado `← →`)*
- 🛠️ **[Manual de Instalación Paso a Paso (Web para Personas No Técnicas)](https://acharteb.github.io/PhishEWarning-Public/instalacion.html)**
- 📖 **[Manual de Instalación (.md)](./MANUAL_INSTALACION.md)** · 📘 **[Manual de Uso (.md)](./MANUAL_DE_USO.md)**

---

## Instalación en 4 pasos (Google Chrome)

1. Descarga **[PhishEWarning-latest.zip](https://github.com/acharteb/PhishEWarning-Public/raw/main/releases/PhishEWarning-latest.zip)** y descomprímelo en una carpeta fija de tu computadora (por ejemplo, `Documentos\PhishEWarning`).
2. Abre Google Chrome, escribe `chrome://extensions` en la barra de direcciones y activa **Modo de desarrollador** (esquina superior derecha).
3. Haz clic en **Cargar descomprimida** (*Load unpacked*) y selecciona la carpeta que contiene `manifest.json`.
4. Abre o recarga **Gmail** o **Outlook Web**. ¡Listo!

*(Para actualizar a una versión nueva: descarga nuevamente el ZIP, reemplaza los archivos en la misma carpeta y pulsa el botón circular **↻ Recargar** en `chrome://extensions`.)*

---

## Feed Auto-Actualizable MITRE ATT&CK (100 % Pull-Only)

- **Versión MITRE ATT&CK:** `v20.0`
- **Versión del Feed:** `2026.12.29-1` (`16` reglas declarativas verificadas)
- **Endpoint público (solo lectura):** `https://raw.githubusercontent.com/acharteb/PhishEWarning-Public/main/feeds/mitre-phishing-ttps.json`

Todas las instalaciones de PhishEWarning descargan automáticamente las nuevas reglas declarativas cada 12 horas (o al pulsar **Actualizar TTPs** en **Ajustes**) sin enviar jamás ningún dato de tus correos.

---

**Todos los Derechos reservados: Ing. Alfredo Charte (Especialista IT y Ciberseguridad)** · Consulta [LICENSE](./LICENSE).
