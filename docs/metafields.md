# Metafields de producto: notas olfativas

La sección **Notas olfativas** (`sections/casa-ambar-notas-olfativas.liquid`) lee 4 metafields del producto en el namespace `custom`. Si un producto no tiene ninguno lleno, la sección no se muestra.

## 1. Crear las definiciones

En el admin de Shopify:

1. Ve a **Configuración → Metacampos y metaobjetos → Productos**.
2. Haz clic en **Agregar definición**.
3. Llena **Nombre**, **Namespace y clave** y **Tipo** exactamente como en la lista de abajo. El namespace y la clave deben coincidir letra por letra con lo que lee el código.
4. Guarda y repite con las 4 definiciones.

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
> **¿Y el contenido en ml?** No se creó un metafield `contenido_ml` a nivel producto: cada perfume tiene variantes de 50 ml y 100 ml, así que el tamaño depende de la variante que elija el cliente. Un dato de producto mostraría información incorrecta al elegir la otra variante. Si se necesitara, lo correcto sería un metafield de **variante**. La sección todavía puede leer `custom.contenido_ml`, pero como no existe, no lo imprime.

## 2. Llenar los valores

1. Ve a **Productos** y abre un perfume.
2. Baja hasta la tarjeta **Metacampos**.
3. Llena cada campo con los valores de la tabla y guarda.

Valores cargados actualmente en la tienda de desarrollo:

| Producto | Concentración | Notas de salida | Notas de corazón | Notas de fondo |
|---|---|---|---|---|
| Ámbar de Medianoche | Eau de Parfum | Cardamomo, bergamota | Ámbar, canela | Vainilla, sándalo |
| Jardín de Azahar | Eau de Toilette | Naranja, limón | Azahar, neroli | Almizcle blanco, maderas claras |
| Brisa de Cozumel | Eau de Toilette | Sal marina, lima | Notas acuáticas, jazmín | Madera flotante, ámbar gris |
| Cacao y Copal | Eau de Parfum | Pimienta rosa, naranja amarga | Cacao tostado, copal | Maderas profundas, haba tonka |
| Lluvia en Oaxaca | Eau de Parfum | Tierra mojada, hojas verdes | Iris, violeta | Vetiver, cedro |
| Vainilla de Papantla | Eau de Parfum | Mandarina, pera | Vainilla, caramelo | Haba tonka, almizcle |
| Agave Nocturno | Eau de Toilette | Agave, toronja | Salvia, lavanda | Cuero suave, cedro |
| Rosa del Desierto | Extrait de Parfum | Pimienta rosa, bergamota | Rosa, peonía | Almizcle, ámbar |

## 3. Cómo se leen en Liquid

```liquid
{{ product.metafields.custom.notas_salida.value }}
```

`custom` es el namespace, `notas_salida` es la clave y `.value` devuelve el valor ya convertido a su tipo (texto o número).
