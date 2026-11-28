# Detección de fraude con tarjetas de crédito (Machine Learning)

Comparación de **Regresión Logística, Random Forest y XGBoost** para detectar transacciones fraudulentas en un millón de registros. Incluye revisión de calidad de datos, análisis exploratorio, importancia de variables y una prueba con solo 3 variables.

`Python` `pandas` `scikit-learn` `XGBoost` `matplotlib` `Google Colab`

---

## Resultado en una línea

Los modelos de árboles (**Random Forest y XGBoost**) detectan prácticamente todos los fraudes en este dataset: F1 de 0,99 o más. La **Regresión Logística deja pasar 4 de cada 10 fraudes**: recall de 0,61.

## Los datos

- **Dataset:** `card_transdata.csv`, público, de [Kaggle – Credit Card Fraud](https://www.kaggle.com/datasets/dhanushnarayananr/credit-card-fraud).
- **Tamaño:** 1.000.000 de transacciones y 8 columnas.
- **Fraudes:** 87.403, el **8,7 %** del total.
- **Calidad:** 0 valores nulos, 0 duplicados exactos y 0 duplicados por columnas clave.

| Variable | Qué significa |
|---|---|
| `distance_from_home` | Distancia desde la casa del cliente hasta donde ocurrió la compra |
| `distance_from_last_transaction` | Distancia desde la compra anterior |
| `ratio_to_median_purchase_price` | Cuántas veces más cara es la compra que la compra mediana del cliente |
| `repeat_retailer` | Si ya había comprado en ese comercio (0/1) |
| `used_chip` | Si usó el chip de la tarjeta (0/1) |
| `used_pin_number` | Si usó el PIN (0/1) |
| `online_order` | Si fue una compra en línea (0/1) |
| `fraud` | **Objetivo:** fraude (1) o no (0) |

## Lo que mostraron los datos

**Las compras mucho más caras de lo normal concentran el fraude:**

| Compra vs. la mediana del cliente | Transacciones | % de fraude |
|---|---:|---:|
| Hasta 1 vez | 500.879 | 2,5 % |
| De 1 a 3 veces | 340.923 | 2,5 % |
| De 3 a 10 veces | 140.284 | **39,2 %** |
| Más de 10 veces | 17.914 | **63,4 %** |

**Las variables que más pesan (XGBoost):** compra en línea (39,9 %), precio frente a la mediana (19,2 %), uso del PIN (12,1 %), comercio repetido (11,8 %), uso del chip (11,5 %), distancia desde casa (4,0 %) y distancia desde la compra anterior (1,5 %).

## Resultados de los modelos

Partición 80 % entrenamiento y 20 % prueba, estratificada para mantener la proporción de fraudes. Validación cruzada estratificada de 5 particiones con ROC-AUC. Métricas sobre el conjunto de prueba.

| Modelo | Variables | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| Regresión Logística | 7 | 0,9594 | 0,8964 | 0,6056 | 0,7228 | 0,9670 |
| Random Forest | 7 | **1,0000** | **1,0000** | **0,9997** | **0,9998** | **1,0000** |
| XGBoost | 7 | 0,9982 | 0,9886 | 0,9905 | 0,9896 | 1,0000 |
| Random Forest | 3 | 0,9726 | 0,8330 | 0,8589 | 0,8457 | 0,9638 |
| XGBoost | 3 | 0,9737 | 0,8113 | 0,9106 | 0,8581 | 0,9732 |

*Las 3 variables: `ratio_to_median_purchase_price`, `online_order` y `distance_from_home`.*

## Conclusiones

1. **En fraude importa el recall**, es decir, cuántos fraudes atrapas. Con la Regresión Logística, 4 de cada 10 fraudes pasarían sin alerta.
2. **Los árboles ganan** porque el fraude depende de **combinaciones** entre variables: compra en línea + sin PIN + precio muy alto. Un modelo lineal no capta bien esas combinaciones.
3. **Con solo 3 variables, XGBoost aún atrapa el 91 % de los fraudes.** Es una opción más simple y barata de mantener si en producción no hay datos de chip o PIN.
4. **Limitación honesta:** resultados casi perfectos (ROC-AUC de 1,00) son raros con datos reales. Este dataset parece **sintético** y muy separable, así que estos números no se deben esperar tal cual en un banco. El siguiente paso sería validar con datos reales, medir el costo de cada falso positivo y ajustar el umbral de decisión.

## Cómo está organizado

```
notebooks/
├── 01_calidad_de_datos/   columnas y tipos, nulos, duplicados
├── 02_exploracion/        histogramas, intervalos de precio, importancia de variables
└── 03_modelos/            Regresión Logística, Random Forest, XGBoost (7 y 3 variables)
```

Léelos en orden (01 → 14). Cada notebook tiene un botón **"Open in Colab"**.

## Cómo correrlo

1. Descarga `card_transdata.csv` de Kaggle.
2. Abre cualquier notebook en Google Colab con el botón del inicio.
3. Cambia la ruta del CSV (hoy apunta a `/content/drive/MyDrive/Datasets/Exploratorio/card_transdata.csv`) a donde guardaste el archivo.
4. Para correrlo en tu computadora: `pip install -r requirements.txt`.

---

**Autor:** Cristian Ávila · Líder de Proyectos IT con IA aplicada · [GitHub](https://github.com/Cristian1308)
