<div align="center">

# 🧾 Lector XML · Consulta SAT

**Procesador por lotes de CFDI 3.3 / 4.0 a Excel con verificación oficial ante el SAT, control de acceso en línea, guía dinámica y autoactualización.**

[![Última versión](https://img.shields.io/github/v/release/BryanMalcko/lector-xml-releases?label=Versi%C3%B3n&color=17365D&style=for-the-badge)](https://github.com/BryanMalcko/lector-xml-releases/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/BryanMalcko/lector-xml-releases/total?label=Descargas&color=2E7D32&style=for-the-badge)](https://github.com/BryanMalcko/lector-xml-releases/releases)
[![Fecha de lanzamiento](https://img.shields.io/github/release-date/BryanMalcko/lector-xml-releases?label=Actualizado&color=0277BD&style=for-the-badge)](https://github.com/BryanMalcko/lector-xml-releases/releases/latest)
![Windows 64-bit](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![CFDI](https://img.shields.io/badge/SAT-CFDI%203.3%20%7C%204.0-9C0006?style=for-the-badge)

<br>

[⬇️ Descargar última versión (.exe)](https://github.com/BryanMalcko/lector-xml-releases/releases/latest) · [📜 Historial de versiones](#-historial-de-versiones) · [📋 Todos los Releases](https://github.com/BryanMalcko/lector-xml-releases/releases)

</div>

---

## ✨ Características principales

| Característica | Descripción |
| :--- | :--- |
| 📂 **Lectura masiva CFDI 3.3 y 4.0** | Procesa carpetas completas (con opción de incluir subcarpetas) sin modificar tus archivos XML originales. |
| 🌐 **Consulta directa al SAT** | Verifica la vigencia oficial (`Vigente`, `Cancelado`, `No Encontrado`) vía servicio público HTTPS del SAT, sin contraseña ni e.firma. |
| 🔴 **Resaltado automático de cancelados** | Todos los comprobantes cancelados se marcan automáticamente con **toda la fila en rojo** (`A`–`AK`) para detectarlos al instante. |
| 📊 **Excel limpio y compatible** | Genera una única hoja (`Hoja1`) con las 37 columnas de la plantilla integrada, autofiltro, encabezados inmovilizados y compatibilidad total con Microsoft Excel. |
| 🎨 **Interfaz moderna High-DPI** | Diseño limpio con tarjetas, botón *Mostrar/Ocultar* contraseña, animación circular de carga al iniciar sesión, ajuste automático de ventana y botón rápido **Abrir Excel**. |
| 📖 **Guía `? Uso` en tiempo real** | Botón de ayuda integrado en la barra superior que sincroniza la guía directamente desde la nube, con respaldo local incluido. |
| 🔐 **Control de acceso y auditoría** | Autenticación en línea por usuario/contraseña con control de vigencia, bloqueo opcional por equipo y bitácora de accesos, fallos y lotes procesados. |
| 🔄 **Actualizaciones automáticas** | Detecta nuevas versiones en GitHub Releases, valida integridad con **SHA-256**, reemplaza el ejecutable de forma silenciosa y se reinicia automáticamente. |
| 📦 **100 % Portable** | Un solo archivo `LectorXML_Portable.exe` para Windows 64 bits con plantilla e ícono integrados. No requiere instalar Python ni Microsoft Excel. |

---

## 🔄 Flujo de funcionamiento

```mermaid
flowchart LR
    A[🔐 Inicio de sesión<br/>con spinner] --> B{¿Nueva versión?}
    B -- Sí --> C[⬇️ Descarga + SHA-256<br/>y reinicio silencioso]
    B -- No --> D[📂 Carpeta XML y<br/>destino Excel]
    D --> E[🌐 Consulta SAT<br/>CFDI 3.3 / 4.0]
    E --> F[📊 Excel Hoja1<br/>Cancelados en rojo]
    F --> G[✅ Botón Abrir Excel]
```

---

## 🚀 Inicio rápido

1. Descarga **`LectorXML_Portable.exe`** desde el [último Release](https://github.com/BryanMalcko/lector-xml-releases/releases/latest).
2. Ábrelo con doble clic *(no requiere instalación; el primer arranque puede tardar unos segundos)*.
3. Inicia sesión con tu **usuario y contraseña** autorizados *(puedes pulsar **`? Uso`** en cualquier momento para ver la guía completa)*.
4. Selecciona tu **Carpeta XML** y la ruta de **Guardar Excel**.
5. Pulsa **Procesar y generar Excel** y, al finalizar, pulsa **Abrir Excel**.

> [!TIP]
> La plantilla `formato XML.xlsx` ya viene integrada dentro del ejecutable. Si colocas una plantilla personalizada con el mismo nombre junto al `.exe`, la aplicación la usará automáticamente (debe conservar las 37 columnas originales).

---

## 📜 Historial de versiones

### `v1.0.9` — Guía `? Uso` dinámica en línea
- El botón **`? Uso`** ahora sincroniza el texto de la guía en tiempo real desde Google Sheets (`Config -> GuiaUso`), permitiendo actualizar instrucciones sin recompilar el `.exe`.
- Mantiene la guía local integrada como respaldo automático si el campo está vacío o no hay conexión momentánea.

### `v1.0.8` — Animación de carga y autoajuste High-DPI
- Se agregó animación circular de carga (*spinner*), cursor de espera y estado *«Verificando…»* mientras se validan las credenciales.
- Autoajuste automático del tamaño de ventana en todas las pantallas para evitar recortes en monitores Windows con escalado 125 % / 150 %.
- Salto de línea dinámico en los recuadros informativos.

### `v1.0.7` — Actualizador silencioso y compatible con acentos
- Se reemplazó el reinicio por `.cmd` por un script oculto de PowerShell en UTF-8 (`CREATE_NO_WINDOW`).
- Elimina el parpadeo de ventana negra de consola, corrige bloqueos/ciclos en rutas con acentos, `ñ` o espacios y solo relanza el ejecutable cuando el reemplazo ya finalizó.

### `v1.0.6` — Plantilla integrada y botón `? Uso`
- Se simplificó el panel principal ocultando el campo de plantilla (utilizando automáticamente `formato XML.xlsx` integrado dentro del `.exe`).
- Se agregó el botón **`? Uso`** en la barra superior con ventana desplazable de instrucciones integradas.

### `v1.0.5` — Rediseño visual completo
- Nueva interfaz moderna con cabecera azul marino, tarjetas blancas, campos con resaltado al enfocar y botones con efecto *hover*.
- Botón **Mostrar / Ocultar** en el campo de contraseña.
- Botón rápido **Abrir Excel** al concluir un lote y generación automática de nombre nuevo para el siguiente informe.
- Soporte High-DPI nítido y centrado automático de ventanas.

### `v1.0.4` — Avisos emergentes de validación
- Se agregaron ventanas emergentes (*pop-ups*) claras cuando el usuario o contraseña son incorrectos, faltan campos por llenar o existe algún problema de acceso/conexión.

<details>
<summary><strong>📂 Ver versiones anteriores (v1.0.0 – v1.0.3)</strong></summary>

- **`v1.0.3`**: Pantalla de inicio de sesión más limpia (oculta los datos técnicos de equipo/Windows/ID de la vista manteniendo el registro en bitácora).
- **`v1.0.2`**: Limpieza de variables internas de PyInstaller (`_PYI_*` / `_MEIPASS2`) para reinicio limpio tras actualizar y aceptación automática del prefijo `SHA256:`.
- **`v1.0.1`**: Versión visible en la barra de título de la ventana principal y de acceso.
- **`v1.0.0`**: Versión base portable con procesamiento CFDI 3.3/4.0, consulta SAT, filas canceladas resaltadas en rojo, exportación limpia en hoja única `Hoja1` compatible con Excel sin avisos de reparación, ícono personalizado, control de acceso en línea, cola local para intentos fallidos sin red y autoactualización vía GitHub Releases con verificación SHA-256.

</details>

---

## 📖 Preguntas frecuentes

<details>
<summary><strong>📌 ¿Qué datos se envían al SAT?</strong></summary>

Únicamente los identificadores requeridos por el servicio público de consulta CFDI del SAT:
- RFC del emisor y RFC del receptor
- Total del comprobante
- UUID (Folio Fiscal)
- Últimos 8 caracteres del sello digital

No se envía el XML completo ni se solicita contraseña CIEC o e.firma.

</details>

<details>
<summary><strong>🔴 ¿Cómo se marcan los CFDI cancelados y errores?</strong></summary>

- **`Cancelado`**: toda la fila (`A`–`AK`) se resalta automáticamente en rojo claro con texto rojo oscuro.
- **`Vigente` / `No Encontrado`**: formato estándar sin relleno rojo.
- **`ERROR CONSULTA`**: fallo de conexión o respuesta del SAT (no se interpreta como cancelado).
- **`ERROR XML`**: archivo dañado o que no corresponde a un CFDI 3.3 / 4.0 válido.
- La columna `FECHA CANCELACION` permanece vacía porque el servicio público del SAT no devuelve ese dato.

</details>

<details>
<summary><strong>🛡️ Seguridad e integridad de actualizaciones</strong></summary>

- Todas las descargas de actualización se realizan estrictamente por **HTTPS**.
- Antes de aplicar una actualización, se verifica que el archivo sea un ejecutable válido de Windows (`MZ`) y se valida su huella criptográfica **SHA-256**.
- Si ocurre un fallo de red o la huella no coincide, el archivo temporal se elimina automáticamente sin alterar la versión instalada.

</details>

---

## 💻 Requisitos

- **Sistema operativo**: Windows 10 / Windows 11 (64 bits).
- **Conexión a internet**: requerida para iniciar sesión, recibir actualizaciones, sincronizar la guía y consultar vigencia ante el SAT.
- **Software adicional**: ninguno (Python, interfaz gráfica, plantilla e ícono están integrados en el `.exe`).

---

<div align="center">
<sub>Desarrollado para procesamiento ágil y auditable de CFDI · Windows 64-bit</sub>
</div>
