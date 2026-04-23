# Proyecto: extractor de nombre y RFC desde PDFs escaneados

## Objetivo

Crear un proyecto en Python desde cero que procese una carpeta llena de archivos PDF escaneados con un formato muy similar, extraiga únicamente:

- `name`
- `rfc`

y genere como salida:

- `output/results.csv`
- `output/errors.csv`
- archivos de debug opcionales en `output/debug/`

El proyecto debe estar pensado para procesar cientos de PDFs de forma robusta.

---

## Contexto del problema

Los PDFs son oficios escaneados y en general tienen una estructura muy parecida. En una de las páginas existe una tabla o bloque visual donde aparecen los campos:

- `PERSONA`
- `RFC`

Ejemplo esperado de extracción:

- `name = ELIA LUCIANO DE LOS SANTOS`
- `rfc = LUSE760620BJA`

No quiero un sistema genérico para cualquier PDF del mundo. Quiero un pipeline robusto enfocado en este tipo de documentos.

---

## Requisitos funcionales

### Entrada
- Una carpeta `input_pdfs/` con muchos archivos `.pdf`

### Salida
Generar:

#### `output/results.csv`
Con columnas:

- `file`
- `name`
- `rfc`
- `status`
- `error`

#### `output/errors.csv`
Solo con los archivos que fallaron, incluyendo:

- `file`
- `status`
- `error`

#### `output/debug/`
Guardar imágenes intermedias cuando se active modo debug:
- página convertida a imagen
- recorte usado para OCR
- imagen preprocesada

---

## Requisitos técnicos

Usar estas tecnologías:

- Python 3.11+
- `PyMuPDF` para abrir PDF y renderizar páginas
- `pytesseract` para OCR
- `opencv-python` para preprocesamiento de imagen
- `pandas` para exportar CSV
- `Pillow` para manejo auxiliar de imágenes
- `python-dotenv` si hace falta configuración
- `typer` o `argparse` para CLI

### Dependencias del sistema
El proyecto debe documentar que necesita instalado:

- `Tesseract OCR`
- idioma español para Tesseract cuando aplique

---

## Decisión de arquitectura

Quiero una arquitectura simple, clara y mantenible.

Estructura esperada:

```text
pdf_name_rfc_extractor/
├─ input_pdfs/
├─ output/
│  ├─ debug/
│  ├─ results.csv
│  └─ errors.csv
├─ src/
│  └─ pdf_name_rfc_extractor/
│     ├─ __init__.py
│     ├─ config.py
│     ├─ main.py
│     ├─ pipeline.py
│     ├─ pdf_utils.py
│     ├─ image_preprocess.py
│     ├─ ocr_service.py
│     ├─ parser.py
│     ├─ csv_exporter.py
│     └─ models.py
├─ tests/
│  ├─ test_parser.py
│  ├─ test_rfc.py
│  └─ test_pipeline_smoke.py
├─ requirements.txt
├─ README.md
└─ .gitignore