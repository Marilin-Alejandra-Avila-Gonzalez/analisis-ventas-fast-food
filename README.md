# Análisis de ventas de un restaurante de comida rápida

Análisis exploratorio de 1.000 ventas de un restaurante, entre abril de 2022 y marzo de 2023, hecho con Python y pandas. Responde preguntas de negocio: qué se vende más, cuándo y cómo se paga.

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Marilin-Alejandra-Avila-Gonzalez/analisis-ventas-fast-food/blob/main/analisis_ventas_fast_food.ipynb)

## Principales hallazgos

- **Productos:** las unidades vendidas son parejas entre productos, pero el dinero depende del precio. Sandwich, Frankie y Cold coffee suman casi el 65% de lo vendido.
- **Meses:** las ventas suben y bajan, con picos en mayo, octubre y enero. De octubre a marzo se vendió cerca de 26% más que de abril a septiembre.
- **Franjas del día:** no hay una hora pico clara. La noche tiene el valor promedio por venta más alto, y la explicación probable es que pesan más los productos caros.
- **Forma de pago:** efectivo y online se reparten de forma casi pareja (53% y 47% de las ventas con dato).

## Qué hice

1. Cargué y revisé los datos (1.000 filas, 10 columnas).
2. Limpié las fechas: venían en dos formatos mezclados. Comprobé con los datos que todas usan mes-día-año.
3. Marqué como "Sin dato" las 107 ventas sin forma de pago, en lugar de inventar valores.
4. Validé que no hubiera órdenes repetidas y que cada monto fuera precio por cantidad.
5. Analicé productos, meses, franjas del día y formas de pago, con gráficas.

## Limitaciones

- Solo hay un año de datos, así que no se puede confirmar que los patrones por mes se repitan cada año.
- Hay unas 200 ventas por franja del día, y las diferencias pequeñas pueden ser azar.
- El archivo no tiene costos, por lo que los resultados hablan de dinero vendido, no de ganancia.

## Archivos

- `analisis_ventas_fast_food.ipynb`: cuaderno con el análisis completo, explicado paso a paso.
- `fast_food_sales.csv`: datos usados.

## Herramientas

Python, pandas, matplotlib y Google Colab.

## Fuente de los datos

Dataset "Fast Food Sales Report" de Kaggle (usuario rajatsurana979).


