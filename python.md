# Python para Ingeniería de Datos

Python es un lenguaje de programación utilizado para automatizar tareas, procesar información y analizar datos.

## Tipos de datos

- int: números enteros.
- float: números decimales.
- str: cadenas de texto.
- bool: valores True o False.
- list: colecciones ordenadas.
- dict: estructuras de clave y valor.

## Bibliotecas importantes

- Pandas: manipulación y análisis de datos.
- NumPy: operaciones numéricas.
- Matplotlib: visualización de datos.
- Requests: consumo de APIs.

## Ejemplo con Pandas

import pandas as pd

datos = {
    "nombre": ["Ana", "Juan", "Pedro"],
    "edad": [25, 30, 28]
}

df = pd.DataFrame(datos)

print(df)