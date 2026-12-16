<div align="center">

# 🧾 Lector XML · Consulta SAT

**Procesador por lotes de CFDI 3.3 / 4.0 a Excel con consultas paralelas al SAT, subcarpetas multinivel, control de acceso en línea, guía dinámica y autoactualización.**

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
| 📂 **Lectura masiva y subcarpetas multinivel** | Procesa carpetas completas sin modificar los XML. Si existen subcarpetas con XML (a 1 o varios niveles), genera automáticamente `Validados.xlsx` en cada subcarpeta y un consolidado general en la carpeta raíz. |
| ⚡ **Consulta paralela al SAT (5× más rápido)** | Verifica la vigencia oficial (`Vigente`, `Cancelado`, `No Encontrado`) consultando hasta **5 CFDI en paralelo** vía servicio público HTTPS del SAT, con deduplicación segura y sin contraseña ni e.firma. |
| 🔴🟡 **Resaltado automático por estado** | Toda la fila (`A`–`AL`) se marca en **rojo** si el comprobante está `Cancelado` y en **amarillo** si hubo `ERROR CONSULTA` (para volver a pedir o consultar el XML). **`Cancelados ≠ Con error`**. |
| 📊 **Excel plano, limpio y compatible (38 columnas)** | Genera una única hoja (`Hoja1`) con 38 columnas (`A`–`AL`, incluyendo **`FOLIO`** `Serie-Folio` del emisor), filas planas sin texto ajustado, autofiltro, encabezado inmovilizado y compatibilidad total con Excel. |
| 📋 **Resumen visual y botón Copiar errores** | Al finalizar muestra tarjetas con **Validados / Cancelados / Con error**, lista detallada de archivos con error, botón **Copiar errores** al portapapeles y acceso rápido **Abrir Excel**. |
| 🎨 **Interfaz moderna High-DPI** | Diseño limpio con tarjetas, botón *Mostrar/Ocultar* contraseña, animación circular de carga al iniciar sesión y autoajuste de ventana en pantallas con escalado 125 % / 150 %. |
| 📖 **Guía `? Uso` en tiempo real** | Botón de ayuda en la barra superior que sincroniza la guía directamente desde la nube, con respaldo local incluido. |
| 🔐 **Control de acceso y auditoría** | Autenticación en línea por usuario/contraseña con control de vigencia, bloqueo opcional por equipo y bitácora de accesos, fallos y lotes procesados. |
| 🔄 **Actualizaciones automáticas silenciosas** | Detecta nuevas versiones en GitHub Releases, valida integridad con **SHA-256**, reemplaza el ejecutable de forma oculta y se reinicia automáticamente. |
| 📦 **100 % Portable** | Un solo archivo `LectorXML_Portable.exe` para Windows 64 bits con plantilla e ícono integrados. No requiere instalar Python ni Microsoft Excel. |

---

## 🔄 Flujo de funcionamiento

```mermaid
flowchart LR
    A[🔐 Inicio de sesión<br/>con spinner] --> B{¿Nueva versión?}
    B -- Sí --> C[⬇️ Descarga + SHA-256<br/>y reinicio silencioso]
    B -- No --> D[📂 Carpeta XML<br/>y subcarpetas]
    D --> E[⚡ Consulta SAT<br/>5 hilos en paralelo]
    E --> F[📊 Validados.xlsx plano<br/>Rojo=Cancelado · Amarillo=Error]
    F --> G[📋 Resumen · Copiar errores<br/>y Abrir Excel]
```

---

## 🚀 Inicio rápido

1. Descarga **`LectorXML_Portable.exe`** desde el [último Release](https://github.com/BryanMalcko/lector-xml-releases/releases/latest).
2. Ábrelo con doble clic *(no requiere instalación; el primer arranque puede tardar unos segundos)*.
3. Inicia sesión con tu **usuario y contraseña** autorizados *(puedes pulsar **`? Uso`** en cualquier momento para ver la guía completa)*.
4. Selecciona tu **Carpeta XML** — el destino se llenará automáticamente como **`Validados.xlsx`** dentro de esa misma carpeta.
5. Pulsa **Procesar y generar Excel** y, en la ventana de resumen, revisa el conteo, copia los errores si hubo alguno o pulsa **Abrir Excel**.

> [!TIP]
> La plantilla `formato XML.xlsx` de 38 columnas ya viene integrada dentro del ejecutable (y también mantiene compatibilidad si colocas una plantilla personalizada de 37 o 38 columnas junto al `.exe`).

---

## 📜 Historial de versiones

### `v1.1.3` — Columna `FOLIO` del emisor
- Se agregó la columna **`FOLIO`** (`AL`, columna 38) combinando los atributos `Serie` y `Folio` del emisor (ej. `A-3200`), conservando ceros a la izquierda como texto y sin mover las 37 columnas originales (`A`–`AK`).
- Se actualizó la plantilla integrada manteniendo retrocompatibilidad automática con plantillas anteriores de 37 columnas.

### `v1.1.2` — Filas amarillas en `ERROR CONSULTA` y resumen con «Copiar errores»
- Las filas con **`ERROR CONSULTA`** ahora se resaltan en **amarillo** (`#FFEB9C` / `#9C6500`) en toda la fila para ubicarlas y volver a pedir o consultar los XML.
- Nueva ventana de resumen con tarjetas visuales de **Validados / Cancelados / Con error**, lista detallada de archivos fallidos, botón **Copiar errores** al portapapeles y botón **Abrir Excel**.

### `v1.1.1` — Consultas paralelas al SAT (`ThreadPoolExecutor`)
- Validación concurrente de hasta **5 CFDI en paralelo** ante el SAT (~4× a 5× más rápido).
- Deduplicación segura entre hilos para CFDI repetidos, conservación exacta del orden alfabético y cancelación limpia con **Detener y guardar**.

### `v1.1.0` — Subcarpetas multinivel, Excel plano y desglose detallado
- Generación automática de **`Validados.xlsx`** dentro de cada subcarpeta con XML (a 1 o varios niveles, con acumulados en carpetas intermedias) más el general en la carpeta raíz; omite subcarpetas vacías y respeta **Detener y guardar**.
- Excel **plano** sin texto ajustado (`wrap_text=False`) para mantener altura de fila uniforme.
- Desglose de **Validados**, **Cancelados** y **Con error** al finalizar y aclaración visible de **`Cancelados ≠ Con error`**.

### `v1.0.10` — Salida predeterminada `Validados.xlsx`
- Al elegir la carpeta de XML, la salida se configura automáticamente como **`Validados.xlsx`** dentro de la misma carpeta origen (o `Validados_2.xlsx`, etc., si ya existe).

### `v1.0.9` — Guía `? Uso` dinámica en línea
- El botón **`? Uso`** sincroniza el texto de la guía en tiempo real desde Google Sheets (`Config -> GuiaUso`), con respaldo automático en la guía local integrada.

<details>
<summary><strong>📂 Ver versiones anteriores (v1.0.0 – v1.0.8)</strong></summary>

- **`v1.0.8`**: Animación circular de carga (*spinner*) al iniciar sesión, autoajuste de ventana para pantallas High-DPI y salto de línea dinámico.
- **`v1.0.7`**: Actualizador oculto en PowerShell UTF-8 (`CREATE_NO_WINDOW`), sin parpadeo de `cmd` y compatible con rutas con acentos/`ñ`.
- **`v1.0.6`**: Plantilla `formato XML.xlsx` integrada de forma transparente y botón `? Uso` integrado.
- **`v1.0.5`**: Rediseño visual moderno con tarjetas, soporte High-DPI, botón *Mostrar/Ocultar* contraseña y botón rápido **Abrir Excel**.
- **`v1.0.4`**: Ventanas emergentes (*pop-ups*) claras al ingresar usuario o contraseña incorrectos.
- **`v1.0.3`**: Pantalla de inicio de sesión más limpia ocultando datos técnicos de equipo/ID de la vista.
- **`v1.0.2`**: Limpieza de variables internas de PyInstaller (`_PYI_*` / `_MEIPASS2`) para reinicio limpio y tolerancia al prefijo `SHA256:`.
- **`v1.0.1`**: Versión visible en la barra de título de la ventana.
- **`v1.0.0`**: Versión base portable con lectura CFDI 3.3/4.0, consulta SAT, filas canceladas en rojo, exportación limpia en hoja única `Hoja1`, ícono personalizado, control de acceso en línea, cola local para intentos fallidos sin red y autoactualización vía GitHub Releases con verificación SHA-256.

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
<summary><strong>🔴🟡 ¿Cómo se marcan los CFDI cancelados y los errores?</strong></summary>

- **`Cancelado`**: toda la fila (`A`–`AL`) se resalta en **rojo claro** con texto rojo oscuro (**`Cancelados ≠ Con error`**).
- **`ERROR CONSULTA`**: toda la fila (`A`–`AL`) se resalta en **amarillo** con texto ámbar oscuro; conserva todos los datos del XML para poder volver a consultar o pedir el archivo.
- **`ERROR XML`**: archivo dañado o que no corresponde a un CFDI 3.3 / 4.0 válido (ver ruta en la columna `AK` `RUTA BASE`).
- **`Vigente` / `No Encontrado`**: formato estándar sin relleno.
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
