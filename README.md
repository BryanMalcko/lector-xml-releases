<div align="center">

# 🧾 Lector XML · Consulta SAT

**Procesador por lotes de CFDI 3.3 / 4.0 a Excel con verificación oficial ante el SAT, control de acceso en línea y autoactualización.**

[![Última versión](https://img.shields.io/github/v/release/BryanMalcko/lector-xml-releases?label=Versi%C3%B3n&color=17365D&style=for-the-badge)](https://github.com/BryanMalcko/lector-xml-releases/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/BryanMalcko/lector-xml-releases/total?label=Descargas&color=2E7D32&style=for-the-badge)](https://github.com/BryanMalcko/lector-xml-releases/releases)
[![Fecha de lanzamiento](https://img.shields.io/github/release-date/BryanMalcko/lector-xml-releases?label=Actualizado&color=0277BD&style=for-the-badge)](https://github.com/BryanMalcko/lector-xml-releases/releases/latest)
![Windows 64-bit](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![CFDI](https://img.shields.io/badge/SAT-CFDI%203.3%20%7C%204.0-9C0006?style=for-the-badge)

<br>

[⬇️ Descargar última versión (.exe)](https://github.com/BryanMalcko/lector-xml-releases/releases/latest) · [📋 Notas de versiones](https://github.com/BryanMalcko/lector-xml-releases/releases)

</div>

---

## ✨ Características principales

| Característica | Descripción |
| :--- | :--- |
| 📂 **Lectura masiva CFDI 3.3 y 4.0** | Procesa carpetas completas (con opción de incluir subcarpetas) sin modificar tus archivos XML originales. |
| 🌐 **Consulta directa al SAT** | Verifica la vigencia oficial (`Vigente`, `Cancelado`, `No Encontrado`) vía servicio público HTTPS del SAT, sin contraseña ni e.firma. |
| 🔴 **Resaltado automático de cancelados** | Todos los comprobantes cancelados se marcan automáticamente con **toda la fila en rojo** (`A`–`AK`) para detectarlos de inmediato. |
| 📊 **Excel limpio y compatible** | Genera una única hoja (`Hoja1`) con las 37 columnas de la plantilla oficial, autofiltro, encabezados inmovilizados y compatibilidad total con Microsoft Excel. |
| 🔐 **Control de acceso en línea** | Autenticación por usuario/contraseña con administración remota y registro en tiempo real de inicios de sesión y lotes procesados. |
| 🔄 **Actualizaciones automáticas** | Detecta nuevas versiones desde GitHub Releases, verifica la integridad con **SHA-256**, reemplaza el ejecutable y reinicia la aplicación automáticamente. |
| 📦 **100 % Portable** | Un solo archivo `LectorXML_Portable.exe` para Windows 64 bits. No requiere instalar Python ni Microsoft Excel. |

---

## 🔄 Flujo de funcionamiento

```mermaid
flowchart LR
    A[🔐 Inicio de sesión] --> B{¿Nueva versión?}
    B -- Sí --> C[⬇️ Descarga + SHA-256<br/>y reinicio automático]
    B -- No --> D[📂 Selección de<br/>carpeta XML]
    D --> E[🌐 Consulta SAT<br/>CFDI 3.3 / 4.0]
    E --> F[📊 Excel Hoja1<br/>Cancelados en rojo]
```

---

## 🚀 Inicio rápido

1. Descarga **`LectorXML_Portable.exe`** desde el [último Release](https://github.com/BryanMalcko/lector-xml-releases/releases/latest).
2. Ejecútalo con doble clic *(no requiere instalación; el primer arranque puede tardar unos segundos)*.
3. Inicia sesión con tu **usuario y contraseña** autorizados.
4. Selecciona la carpeta que contiene tus archivos `.xml` y la ruta del Excel de salida.
5. Pulsa **Procesar y generar Excel**.

> [!TIP]
> Si colocas una plantilla `formato XML.xlsx` junto al ejecutable, la aplicación usará esa plantilla; de lo contrario utilizará la integrada automáticamente.

---

## 📖 Detalles técnicos y preguntas frecuentes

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
- **`Vigente` / `No Encontrado`**: se conserva el formato estándar sin relleno rojo.
- **`ERROR CONSULTA`**: indica un fallo de conexión o respuesta del SAT (no se interpreta como cancelado).
- **`ERROR XML`**: indica que el archivo no es un CFDI 3.3/4.0 válido o está dañado.
- La columna `FECHA CANCELACION` permanece vacía porque el servicio público del SAT no devuelve ese dato.

</details>

<details>
<summary><strong>🛡️ Seguridad e integridad de actualizaciones</strong></summary>

- Todas las descargas de actualización se realizan estrictamente por **HTTPS**.
- Antes de aplicar una actualización, el programa verifica que el archivo sea un ejecutable válido de Windows (`MZ`) y comprueba su huella criptográfica **SHA-256**.
- Si ocurre un error de red o la huella no coincide, el archivo temporal se descarta automáticamente sin alterar la versión instalada.

</details>

---

## 💻 Requisitos

- **Sistema operativo**: Windows 10 / Windows 11 (64 bits).
- **Conexión a internet**: requerida para validar el acceso, recibir actualizaciones y consultar vigencia ante el SAT.
- **Software adicional**: ninguno (Python, interfaz gráfica y plantilla están integrados dentro del `.exe`).

---

<div align="center">
<sub>Desarrollado para procesamiento ágil y auditable de CFDI · Windows 64-bit</sub>
</div>
