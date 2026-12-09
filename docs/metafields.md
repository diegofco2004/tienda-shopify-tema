# Metafields de producto: notas olfativas

La sección **Notas olfativas** (`sections/casa-ambar-notas-olfativas.liquid`) lee 5 metafields del producto en el namespace `custom`. Si un producto no tiene ninguno lleno, la sección no se muestra.

## 1. Crear las definiciones

En el admin de Shopify:

1. Ve a **Configuración → Metacampos y metaobjetos → Productos**.
2. Haz clic en **Agregar definición**.
3. Llena **Nombre**, **Namespace y clave** y **Tipo** exactamente como en la lista de abajo. El namespace y la clave deben coincidir letra por letra con lo que lee el código.
4. Guarda y repite con las 5 definiciones.

Definiciones:

- **Notas de salida**
  - Namespace y clave: `custom.notas_salida`
  - Tipo: Texto de una sola línea
- **Notas de corazón**
  - Namespace y clave: `custom.notas_corazon`
  - Tipo: Texto de una sola línea
- **Notas de fondo**
  - Namespace y clave: `custom.notas_fondo`
  - Tipo: Texto de una sola línea
- **Concentración**
  - Namespace y clave: `custom.concentracion`
  - Tipo: Texto de una sola línea
  - Opcional: en "Validaciones" puedes limitarlo a una lista de valores (Eau de Toilette, Eau de Parfum, Extrait de Parfum).
- **Contenido (ml)**
  - Namespace y clave: `custom.contenido_ml`
  - Tipo: Entero

> Ojo con `contenido_ml`: los productos del CSV tienen variantes de 50 ml y 100 ml, pero este metafield es del **producto**, no de la variante. Los valores sugeridos usan 100 (la presentación más grande). Si prefieres no mostrar un dato que no cambia con la variante, déjalo vacío: la sección simplemente no lo imprime.

## 2. Llenar los valores

1. Ve a **Productos** y abre un perfume.
2. Baja hasta la tarjeta **Metacampos**.
3. Llena cada campo con los valores de la tabla y guarda.

| Producto | Notas de salida | Notas de corazón | Notas de fondo | Concentración | Contenido (ml) |
|---|---|---|---|---|---|
| Ámbar de Medianoche | Bergamota, cardamomo | Rosa damascena, incienso | Ámbar, vainilla, sándalo | Eau de Parfum | 100 |
| Jardín de Azahar | Mandarina, azahar | Neroli, jazmín | Almizcle blanco | Eau de Toilette | 100 |
| Brisa de Cozumel | Lima, sal marina | Flor de coco, lirio de agua | Madera de deriva, ámbar gris | Eau de Toilette | 100 |
| Cacao y Copal | Pimienta rosa, naranja amarga | Cacao, copal | Pachulí, haba tonka | Eau de Parfum | 100 |
| Lluvia en Oaxaca | Tierra mojada, hojas verdes | Iris, violeta | Vetiver, cedro | Eau de Parfum | 100 |
| Vainilla de Papantla | Pera, naranja dulce | Vainilla, heliotropo | Benjuí, haba tonka | Eau de Parfum | 100 |
| Agave Nocturno | Agave, toronja | Salvia, lavanda | Cuero, cedro | Eau de Toilette | 100 |
| Rosa del Desierto | Pimienta rosa, lichi | Rosa, peonía | Almizcle, ámbar | Extrait de Parfum | 100 |

## 3. Cómo se leen en Liquid

```liquid
{{ product.metafields.custom.notas_salida.value }}
```

`custom` es el namespace, `notas_salida` es la clave y `.value` devuelve el valor ya convertido a su tipo (texto o número).
