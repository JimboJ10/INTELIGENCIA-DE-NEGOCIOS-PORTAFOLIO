# PROY 2 - Pronóstico de ventas en supermercados Favorita

## Descripción

Proyecto académico de análisis predictivo de ventas aplicado al sector retail ecuatoriano. El objetivo fue analizar el comportamiento histórico de las ventas de Corporación Favorita y comparar diferentes modelos de series temporales para determinar cuál ofrece mejor precisión en el pronóstico.

El proyecto fue desarrollado en Python mediante un notebook, aplicando análisis exploratorio, limpieza de datos, preparación de variables, modelado y evaluación de resultados.

## Fuente de datos

El dataset fue obtenido de Kaggle:

- Corporación Favorita Grocery Sales Forecasting
- Fuente: Kaggle

El conjunto de datos contiene información histórica de ventas, tiendas, transacciones, precios del petróleo, promociones y feriados.

## Objetivo del proyecto

Desarrollar un modelo de pronóstico de ventas para supermercados Favorita, utilizando datos históricos y técnicas de series temporales para apoyar decisiones relacionadas con inventario, demanda y planificación comercial.

## Metodología aplicada

Se aplicó la metodología CRISP-DM, considerando las siguientes fases:

1. Comprensión del negocio.
2. Comprensión de los datos.
3. Preparación de los datos.
4. Modelado.
5. Evaluación.
6. Comunicación de resultados.

## Alcance del análisis

- Recolección y organización de datos.
- Análisis exploratorio de ventas.
- Análisis univariado y multivariado.
- Limpieza de valores faltantes y atípicos.
- Tratamiento de ventas en cero y caídas abruptas.
- Interpolación de valores faltantes en precio del petróleo.
- Creación de variables derivadas.
- Análisis de estacionalidad.
- Modelado con técnicas de forecasting.
- Evaluación comparativa de modelos.

## Datos utilizados

- `train.csv`
- `test.csv`
- `stores.csv`
- `transactions.csv`
- `oil.csv`
- `holidays_events.csv`
- `sample_submission.csv`

## Variables relevantes

- Ventas diarias.
- Número de tienda.
- Familia de producto.
- Promociones.
- Transacciones.
- Precio del petróleo.
- Feriados.
- Ciudad, estado, tipo de tienda y clúster.

## Modelos aplicados

- Holt-Winters
- SARIMA
- Prophet
- Theta

## Métricas de evaluación

- MAE
- RMSE
- MAPE

## Resultados principales

Se compararon distintos modelos de pronóstico para evaluar su precisión. En el informe académico, SARIMA obtuvo el mejor desempeño con un MAPE de 7.82%, mientras que Prophet obtuvo un MAPE de 8.31%.

## Tecnologías y librerías

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Prophet
- Jupyter Notebook / Google Colab

## Nota sobre el dataset

El archivo `train.csv` no se incluye en el repositorio porque supera el límite de tamaño permitido por GitHub.  
Puede descargarse desde Kaggle en el dataset público: Corporación Favorita Grocery Sales Forecasting.

Una vez descargado, debe colocarse en:

PROY 2/Data/train.csv

## Estructura

```text
PROY 2/
├── README.md
├── Analisis la Favorita.ipynb
├── Proyecto Parcial 2 - Articulo.pdf
└── Data/
    ├── train.csv
    ├── test.csv
    ├── stores.csv
    ├── transactions.csv
    ├── oil.csv
    ├── holidays_events.csv
    └── sample_submission.csv
