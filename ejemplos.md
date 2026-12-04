# Ejemplos prácticos de Ingeniería de Datos

## Ejemplo 1: Consulta SQL

Consultar los clientes de Córdoba:

SELECT nombre, ciudad
FROM clientes
WHERE ciudad = 'Córdoba';

## Ejemplo 2: Python

Crear una lista y recorrerla:

lenguajes = ["Python", "SQL", "Java"]

for lenguaje in lenguajes:
    print(lenguaje)

## Ejemplo 3: Proceso ETL

Una empresa necesita analizar sus ventas.

1. Extrae los datos de una base SQL.
2. Elimina registros duplicados.
3. Corrige valores nulos.
4. Carga los datos en un Data Warehouse.
5. Utiliza Power BI para analizarlos.