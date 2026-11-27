# ⚡ Generador de Matriz de Códigos de Barra (`9×5 cm` - Hoja Carta)

[![Demo en Vivo](https://img.shields.io/badge/Demo%20en%20Vivo-GitHub%20Pages-0284c7?style=for-the-badge&logo=github)](https://christopherrivera.github.io/lab-barcode-generator/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg?style=for-the-badge)](./LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-orange?style=for-the-badge&logo=html5&logoColor=white)](./index.html)

Herramienta web liviana en un solo archivo HTML para generar e imprimir matrices de etiquetas de códigos de barra calibradas para lectores ópticos y máquinas de laboratorio/taller.

## Características

- **Impresión Exacta `9 cm × 5 cm`**: 2 columnas por fila en Hoja Carta (`@page { size: letter portrait; }`).
- **Formatos Soportados**: `Code 39` (con o sin asteriscos), `Code 128` y `EAN-13`.
- **Calibración para Lectores Ópticos**: Control de ancho de impresión (`48 mm` a `84 mm`) y tamaño de texto legible.
- **Carga Rápida**:
  - Ingreso individual con cantidad de copias.
  - Generador de series consecutivas (ej. `00001` al `00050` respetando ceros a la izquierda).
  - Pegado masivo separado por comas, espacios o saltos de línea.
  - Exportar / Importar lista en formato JSON.
- **Persistencia Automática**: Guarda lista, encabezado personalizado y ajustes en `LocalStorage` del navegador.

## Uso

Abre `index.html` directamente en cualquier navegador moderno o publícalo gratis con **GitHub Pages** (`Settings → Pages → Branch: main`).

## Autor

Desarrollado por **Christopher Rivera** — [@ChristopherRivera](https://github.com/ChristopherRivera). Distribuido bajo licencia MIT.
