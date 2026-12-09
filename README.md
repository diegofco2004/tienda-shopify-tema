# Casa Ámbar — Tema de Shopify

[![Theme Check](https://github.com/diegofco2004/tienda-shopify-tema/actions/workflows/theme-check.yml/badge.svg)](https://github.com/diegofco2004/tienda-shopify-tema/actions/workflows/theme-check.yml)

Tema de Shopify para **Casa Ámbar**, una marca **ficticia** de perfumes en México. Es un proyecto de portafolio basado en [Dawn](https://github.com/Shopify/dawn) (versión 16.2.0), el tema de referencia de Shopify, al que agregué secciones propias, una home personalizada y un flujo de integración continua.

![Página de inicio de Casa Ámbar en escritorio](docs/capturas/home-escritorio.jpg)

## Funcionalidades propias

- **Sección "Productos destacados"** (`sections/casa-ambar-productos-destacados.liquid`)
  - Se configura desde el editor de temas con bloques: cada bloque elige un producto y una etiqueta opcional (por ejemplo "Nuevo").
  - Ajustes de título, subtítulo, columnas en escritorio (2 a 4), mostrar precio y esquema de color.
  - Muestra un placeholder cuando el bloque todavía no tiene producto.
  - Cuadrícula responsive en CSS puro, sin JavaScript. El número de columnas pasa de Liquid a CSS con una variable CSS.
- **Sección "Notas olfativas"** (`sections/casa-ambar-notas-olfativas.liquid`)
  - En la página de producto, muestra las notas de salida, corazón y fondo, y la concentración, leídas de **metafields** del producto (`custom.*`).
  - Solo muestra los datos que existen. Si el producto no tiene ninguno, no imprime nada.
- **Home personalizada** (`templates/index.json`): barra de anuncios, banner principal, productos destacados, "Por qué Casa Ámbar", historia de la marca y newsletter, todo en español.
- **Identidad visual**: esquemas de color en marfil, ámbar y casi negro con contraste WCAG AA, y carrito en panel lateral.
- **CI con Theme Check** (`.github/workflows/theme-check.yml`): GitHub Actions corre `shopify theme check` en cada pull request y en cada push a `main`. Falla si hay errores.

### Capturas

**Sección "Productos destacados" en la home.** Los productos y las etiquetas se eligen con bloques desde el editor de temas.

![Sección Nuestros favoritos](docs/capturas/nuestros-favoritos.jpg)

**La misma sección en el editor de temas**, con sus ajustes (título, subtítulo, columnas, precio y esquema de color).

![Editor de temas con la sección Productos destacados](docs/capturas/editor-seccion.jpg)

**Página de producto.**

![Página de producto Rosa del Desierto](docs/capturas/producto.jpg)

**Sección "Notas olfativas"**, alimentada por metafields del producto.

![Sección Notas olfativas con datos de metafields](docs/capturas/notas-olfativas.jpg)

## Stack

- Liquid
- HTML
- CSS
- JSON (schema de secciones y templates)
- Shopify CLI
- GitHub Actions

## Cómo correrlo localmente

### Requisitos

- [Node.js](https://nodejs.org/) 22 o superior
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli): `npm install --global @shopify/cli`
- Una tienda de desarrollo de Shopify (se crea gratis desde el [Dev Dashboard de Shopify](https://shopify.dev/docs/apps/build/dev-dashboard))

### Comandos

```bash
# Clonar el repositorio
git clone https://github.com/diegofco2004/tienda-shopify-tema.git
cd tienda-shopify-tema

# Levantar el servidor de desarrollo con recarga en vivo
shopify theme dev --store <tu-tienda>.myshopify.com

# Revisar el código con Theme Check (el mismo comando que usa el CI)
shopify theme check --fail-level error
```

### Datos de ejemplo

La carpeta `docs/` no forma parte del tema (está en `.shopifyignore`) y contiene:

- `docs/productos-casa-ambar.csv`: 8 perfumes ficticios para importar en **Productos → Importar**.
- `docs/metafields.md`: cómo crear y llenar las definiciones de metafields que usa la sección "Notas olfativas".

## Flujo de trabajo

- **Ramas por funcionalidad**: cada cambio se desarrolla en su propia rama (`feat/...`, `ci/...`).
- **Pull requests**: los cambios entran a `main` por PR, usando la plantilla de `.github/PULL_REQUEST_TEMPLATE.md` (resumen, cómo probar y checklist).
- **Integración continua**: cada PR corre Theme Check en GitHub Actions antes de fusionarse.

Desarrollé el proyecto con **Claude Code** como asistente de programación, junto con Shopify CLI. Lo usé para escribir y revisar código y para aprender Liquid y la arquitectura de temas de Shopify. Revisé cada cambio y lo probé en la tienda de desarrollo.

## Créditos y licencia

- Basado en [Dawn](https://github.com/Shopify/dawn) de Shopify.
- Copyright (c) 2021-present Shopify Inc. Consulta [LICENSE](/LICENSE.md) para más detalles.
- Casa Ámbar y sus productos son ficticios.
- Las imágenes del banner y de los productos fueron generadas con IA (Gemini) y optimizadas para web (1600 × 2000 px, ~250 KB cada una).
