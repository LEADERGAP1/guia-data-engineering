# Modelado Dimensional

El modelado dimensional es una técnica utilizada para organizar datos y facilitar su análisis en un Data Warehouse.

## Tabla de hechos

Almacena los eventos o procesos del negocio que queremos analizar.

Ejemplos:
- Ventas realizadas.
- Envíos de pedidos.
- Transacciones bancarias.

Las tablas de hechos contienen medidas numéricas y claves que permiten relacionarlas con las dimensiones.

## Tablas de dimensiones

Contienen información descriptiva que permite analizar los hechos desde diferentes perspectivas.

Ejemplos:
- Dim_Cliente
- Dim_Producto
- Dim_Fecha
- Dim_Transportista

## Modelo estrella

Es un modelo dimensional donde una tabla de hechos central se relaciona directamente con varias dimensiones.

## Granularidad

Define el nivel de detalle de cada registro de una tabla de hechos.

Por ejemplo, en una tabla de ventas, cada fila puede representar una línea de producto dentro de un pedido.

## Medidas

Son valores que se utilizan para realizar cálculos y análisis.

Ejemplos:
- Cantidad vendida.
- Importe total.
- Costo de envío.
- Tiempo de entrega.