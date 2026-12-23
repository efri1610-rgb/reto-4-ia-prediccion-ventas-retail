# Predicción de Demanda Retail mediante Machine Learning

**Optimización de inventario y prevención de roturas de stock en cadena de suministro**

Proyecto técnico desarrollado en el marco del programa **Odisea Data (BI y Big Data)**. El sistema aplica aprendizaje automático supervisado sobre series diarias por punto de venta y categoría para anticipar la demanda, reducir el error de aprovisionamiento y mejorar la rotación de stock.

![Comparativa Ventas Reales vs Predicciones](assets/Predicciones_Reto4_EvaPlanaObispo.png)

---

### Resumen Ejecutivo y Alcance

* **Volumen de datos:** 146.080 registros diarios correspondientes al periodo 2013–2017.
* **Cobertura operativa:** 8 líneas de producto distribuidas en 10 puntos de venta.
* **Estrategia de validación:** Entrenamiento con cuatro años de histórico (2013–2016) y evaluación ciega sobre el ejercicio completo de 2017 (29.200 registros).

---

### Metodología de Ingeniería y Negocio

1. **Estructuración del Catálogo:** Mapeo de ventas diarias históricas sobre ocho categorías comerciales de especias para simular un entorno real de distribución.
2. **Auditoría de Calidad e Integridad:** Verificación sin valores nulos ni registros duplicados. Mediante análisis intercuartílico (IQR) se decidió conservar el **0,98% de picos extremos** (>120 unidades/día) al tratarse de demanda estacional crítica para evitar roturas de inventario.
3. **Ingeniería de Variables (Feature Engineering):** Extracción de atributos temporales (año, mes, trimestre, día de la semana e indicador de fin de semana) para capturar ciclos de consumo semanales y estacionales.
4. **Modelado Comparativo:** Evaluación de un modelo lineal base frente a un ensamble de árboles de decisión (**Random Forest**) bajo métricas estándar de error y ajuste.

---

### Resultados y Evaluación de Rendimiento (Test 2017)

* **Error Absoluto Medio (MAE):** Baja de `20,35` unidades en regresión lineal a **`6,11` unidades** con Random Forest, logrando una reducción del **70%** en el desvío medio diario.
* **Raíz del Error Cuadrático Medio (RMSE):** Mejora de `25,15` a **`8,07` unidades**, manteniendo alta estabilidad en picos de verano y fines de semana.
* **Coeficiente de Determinación (R²):** Sube de `0,2615` a **`0,9240`**, explicando el **92,4%** de la variabilidad real de las ventas.

---

### Arquitectura y Entregables del Repositorio

* `Reto4_EvaPlanaObispo.ipynb` — Cuaderno interactivo con análisis exploratorio, entrenamiento y gráficas.
* `reto4_evaplanaobispo.py` — Código fuente estructurado para ejecución automatizada.
* `docs/` — Informe técnico ejecutivo (`Documentacion_Reto4_EvaPlanaObispo.pdf`) y presentación de resultados (`Presentacion_Reto4_EvaPlanaObispo.pptx`).
* `data/` — Conjuntos de datos originales y exportaciones de predicción del ejercicio 2017.
* `assets/` — Visualizaciones comparativas de serie real frente a pronóstico.

---

### Entorno Técnico

`Python 3` · `Pandas` · `NumPy` · `Scikit-Learn` · `Matplotlib` · `Seaborn` · `Google Colab`

---
*Autora: **Eva Plana Obispo** · Supply Chain & Retail Data Analytics*

