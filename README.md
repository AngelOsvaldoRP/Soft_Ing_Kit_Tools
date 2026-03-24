# 🔌 ATM — Procesador de Tabla de Conexionado

<div align="center">

```
┌─────────────────────────────────────────────────┐
│  ATM  │  Procesador de Tabla de Conexionado      │
│       │  PDF → Excel · Sistema | [Local] | /Dest │
└─────────────────────────────────────────────────┘
```

[![Version](https://img.shields.io/badge/version-v5.9-f97316?style=flat-square)](.)
[![Client Side](https://img.shields.io/badge/processing-100%25%20local-3fb950?style=flat-square)](.)
[![No Install](https://img.shields.io/badge/install-plug%20%26%20play-79c0ff?style=flat-square)](.)
[![License](https://img.shields.io/badge/license-private-red?style=flat-square)](.)

**Herramienta web client-side para convertir tablas de conexionado de cables (PDF) en etiquetas Excel listas para imprimir.**

</div>

---

## ¿Qué es esto?

ATM Procesador de Tabla de Conexionado es una herramienta de ingeniería de una sola página (`index.html`) diseñada para proyectos de infraestructura de telecomunicaciones, sistemas RIS/SEN y redes integradas. Toma un PDF con tablas de conexionado de cables y extrae automáticamente todos los pares de etiquetas de extremos (E1/E2) con su sistema, local y destino, generando un archivo Excel listo para imprimir o importar.

Todo el procesamiento ocurre **100% dentro del navegador del usuario**. Ningún dato, archivo ni fragmento de información abandona el equipo local en ningún momento. No hay servidor, no hay backend, no hay telemetría.

---

## ✨ Características Principales

- **Extracción automática de pares E1/E2** — Detecta y empareja ambos extremos de cada cable en una sola pasada, sin necesidad de configuración manual.
- **Soporte para identificadores con espacios** — Maneja correctamente locales compuestos como `POWER BOX`, `ARM-02/POWER BOX`, etc., preservando el texto íntegro dentro de los corchetes.
- **Procesamiento 100% local** — El PDF nunca sale del navegador. Compatible con entornos con restricciones de privacidad y seguridad.
- **Salida Excel estructurada** — Genera un `.xlsx` con tres columnas (`Sistema`, `[Local]`, `/Destino`) sin encabezados, lista para impresión directa de etiquetas.
- **Vista previa en tiempo real** — Tabla interactiva con los primeros 60 cables antes de descargar.
- **Dashboard de métricas** — Muestra páginas procesadas, cables detectados y etiquetas generadas.
- **Sin instalación** — Un único archivo `.html`. Ábrelo y úsalo.
- **Modo claro / oscuro** — Interfaz adaptable con tema por defecto en modo claro.

---

## ⚙️ Cómo Funciona

### Patrón de Nomenclatura

La herramienta busca en cada línea del PDF el patrón:

```
SISTEMA[Local]/Destino
```

Por ejemplo:

```
SCADI[TPSCO-01/DTE-02/X7]/ARM-02/POWER BOX
```

Se interpreta como:
| Campo   | Valor                  |
|---------|------------------------|
| Sistema | `SCADI`                |
| Local   | `[TPSCO-01/DTE-02/X7]` |
| Destino | `/ARM-02/POWER BOX`    |

Este estándar de nomenclatura es compatible con sistemas de telecomunicaciones, automatización y redes integradas (RIS/SEN).

### Lógica de Detección

1. **Extracción de texto por página** — Se usa `pdf.js` para obtener todos los fragmentos de texto con sus coordenadas `(x, y)`.
2. **Agrupación en líneas** — Los fragmentos se agrupan por proximidad vertical (tolerancia ±4px) y se ordenan de izquierda a derecha.
3. **Búsqueda de etiquetas** — Cada línea se analiza con `findEtiquetas()`, que detecta todos los patrones `SISTEMA[...]` válidos.
4. **Emparejamiento E1/E2** — Si una línea contiene dos etiquetas → cable completo. Si solo hay una → se acumula con la línea siguiente (celda partida entre filas del PDF).
5. **Cruce de destinos** — El destino de E1 se construye desde el contenido del corchete de E2, y viceversa. Esto garantiza que textos con espacios (`POWER BOX`) se preserven íntegros, independientemente de cómo el PDF fragmentó el texto.

---

## 📋 Guía de Uso

### Paso 1 — Cargar el PDF

Arrastra el archivo PDF al área de carga, o haz clic en **"haz clic para seleccionar"**.

> El archivo se procesa localmente. No se envía a ningún servidor.

### Paso 2 — Configurar opciones (opcional)

Antes de procesar puedes personalizar:
- **Nombre de hoja** — Nombre de la pestaña en el Excel (máx. 31 caracteres).
- **Nombre de archivo** — Nombre del `.xlsx` de salida.

### Paso 3 — Procesar

Haz clic en **"Procesar y Generar Excel"**. El log en tiempo real mostrará el avance página por página.

### Paso 4 — Revisar la vista previa

Una tabla muestra los primeros cables detectados con sus columnas:

| # | E | Sistema | Local [corchetes] | Destino /texto |
|---|---|---------|-------------------|----------------|
| 1 | E1 | SCADI | [TPSCO-01/DTE-02/X7] | /ARM-02/POWER BOX |
| 1 | E2 | SCADI | [ARM-02/POWER BOX] | /TPSCO-01/DTE-02/X7 |

### Paso 5 — Descargar Excel

Haz clic en **"Descargar Excel (.xlsx)"**. El archivo se genera y descarga directamente desde el navegador.

---

## 🛠️ Tecnologías Utilizadas

| Librería | Versión | Uso |
|----------|---------|-----|
| [pdf.js](https://mozilla.github.io/pdf.js/) | 3.11.174 | Lectura y extracción de texto de PDFs |
| [SheetJS (xlsx)](https://sheetjs.com/) | 0.18.5 | Generación de archivos `.xlsx` |
| [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) | — | Tipografía monoespaciada de la interfaz |
| [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) | — | Tipografía principal de la interfaz |

Todas las librerías se cargan desde CDN (Cloudflare / Google Fonts). No se requieren dependencias locales ni gestores de paquetes.

---

## 🚀 Instalación

**No requiere instalación.**

```bash
# Opción A — Descarga directa
# Descarga el archivo HTML y ábrelo con doble clic en cualquier navegador moderno.

# Opción B — Clona el repositorio
git clone https://github.com/tu-usuario/atm-procesador-conexionado.git
cd atm-procesador-conexionado
# Abre index.html en tu navegador
```

> ✅ Compatible con Chrome, Edge, Firefox y Safari en sus versiones recientes.  
> ✅ No requiere Node.js, Python ni ningún entorno de ejecución.  
> ✅ Funciona sin conexión a internet una vez cargada la página (las librerías CDN se cachean).

---

## 📁 Estructura del Repositorio

```
atm-procesador-conexionado/
└── index.html          # Herramienta completa (único archivo)
└── README.md           # Este archivo
```

---

## 🔒 Privacidad y Seguridad

- **Sin servidor**: No existe backend. La aplicación es un archivo HTML estático.
- **Sin telemetría**: No se registran eventos, no se envían métricas, no hay analytics.
- **Sin almacenamiento externo**: Los PDFs procesados nunca salen del navegador del usuario.
- **Apto para entornos restringidos**: Puede ejecutarse en redes aisladas o equipos sin acceso a internet (cargando las librerías CDN previamente o usando versiones locales).

---

## 📌 Versión Actual

**v5.9** — Modo claro por defecto, destinos construidos desde corchetes cruzados E1↔E2, soporte completo para identificadores con espacios.

---

## 📄 Licencia

Uso privado y restringido. Todos los derechos reservados.
