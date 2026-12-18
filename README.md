# 📈 Predicción de Demanda Retail con Inteligencia Artificial (Mercado de las Especias)

Proyecto práctico desarrollado dentro del programa formativo **Odisea Data — BI y Big Data (Nivel 3)** (*Fundae / Plan de Recuperación, Transformación y Resiliencia*), correspondiente al **Reto: Aplicación de IA en la predicción de ventas**.

Dando continuidad al análisis del *Mercado de las Especias* en la isla de **Dataclysm** (Reto 1), este proyecto aplica técnicas de **Machine Learning Supervisado** para anticipar la demanda diaria por punto de venta y categoría, permitiendo a las familias mercantes optimizar su inventario y prevenir roturas de stock.

![Comparativa Ventas Reales vs Predicciones 2017](assets/Predicciones_Reto4_EvaPlanaObispo.png)

---

## 🎯 Contexto Formativo y Objetivo de Negocio
El objetivo de este reto es dominar el ciclo completo de un proyecto de Ciencia de Datos aplicado a la toma de decisiones empresariales: desde la ingestión y limpieza hasta la evaluación de algoritmos y la comunicación ejecutiva de resultados.

* **Volumen analizado:** 146.080 registros diarios (2013–2017).
* **Alcance:** 8 categorías de especias en 10 puntos de venta.
* **Validación temporal:** Entrenamiento con histórico 2013–2016 (116.880 registros) y prueba ciega sobre todo el año 2017 (29.200 registros) para contrastar las predicciones frente a ventas reales.

---

## 🛠️ Flujo de Trabajo y Competencias Aplicadas

1. **Recolección y Mapeo de Negocio:** Obtención de datos históricos de ventas diarias desde Kaggle y adaptación a las 8 categorías del *Mercado de las Especias* (*Pimienta, Canela, Jengibre, Anís/Comino, Chiles, Nuez moscada/Cardamomo, Clavo y Vainilla*).
2. **Preparación y Auditoría de Calidad:** Comprobación de integridad (0 nulos, 0 duplicados) y análisis de *outliers* mediante rango intercuartílico (IQR), conservando estratégicamente el **0,98% de picos de demanda** (>120 uds/día) por representar estacionalidad real clave para evitar roturas de stock.
3. **Feature Engineering:** Transformación temporal de fechas para extraer variables explicativas (`año`, `mes`, `dia_semana`, `es_fin_de_semana`, `trimestre`) que capturan patrones semanales y estacionales.
4. **Entrenamiento y Evaluación de Modelos:** Contraste entre **Regresión Lineal** (modelo base) y **Random Forest Regressor** mediante métricas de error y ajuste (`MAE`, `RMSE` y `R²`).

---

## 📊 Resultados y Comparativa de Modelos (Test 2017)

| Métrica de Evaluación | Regresión Lineal (Baseline) | Random Forest Regressor | Mejora e Impacto Logístico |
| :--- | :---: | :---: | :--- |
| **MAE** *(Error Absoluto Medio)* | 20,35 uds | **6,11 uds** | Reducción del **70%** en el error medio diario |
| **RMSE** *(Raíz Error Cuadrático)* | 25,15 uds | **8,07 uds** | Alta precisión en picos de fin de semana y verano |
| **R²** *(Coeficiente Determinación)* | 0,2615 | **0,9240** | Explica el **92,4%** de la variabilidad real de ventas |

---

## 📑 Entregables del Reto y Estructura del Repositorio

* 📄 **Informe del Modelo (PDF):** [Documentacion_Reto4_EvaPlanaObispo.pdf](docs/Documentacion_Reto4_EvaPlanaObispo.pdf)
* 📊 **Presentación del Análisis (PPTX):** [Presentacion_Reto4_EvaPlanaObispo.pptx](docs/Presentacion_Reto4_EvaPlanaObispo.pptx)
* 📓 **Cuaderno Interactivo (Colab):** [Reto4_EvaPlanaObispo.ipynb](Reto4_EvaPlanaObispo.ipynb)
* 🐍 **Script en Python:** [reto4_evaplanaobispo.py](reto4_evaplanaobispo.py)
* 🗃️ **Dataset de Predicciones (2017):** [Predicciones_Reto4_EvaPlanaObispo.csv](data/Predicciones_Reto4_EvaPlanaObispo.csv)

```text
├── assets/                                    # Capturas de ejecución y gráficas del proceso
├── data/                                      # Datasets de entrada y predicciones exportadas (2017)
├── docs/                                      # Informe técnico (PDF) y presentación ejecutiva (PPTX)
├── Reto4_EvaPlanaObispo.ipynb                 # Cuaderno interactivo de Google Colab
├── reto4_evaplanaobispo.py                    # Script completo en Python
└── README.md                                  # Documentación principal del proyecto
```

---

## 💻 Stack Tecnológico
* **Lenguaje:** Python 3
* **Entorno:** Google Colab
* **Librerías:** `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`

---
*Desarrollado por **Eva Plana Obispo** | Programa Odisea Data (BI y Big Data - Nivel 3) · Supply Chain & Retail Analytics*
