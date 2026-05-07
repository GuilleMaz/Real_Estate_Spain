# 🏠 Predicción de Precios del Mercado Inmobiliario Español

Este proyecto desarrolla un sistema de valoración automática (AVM) para predecir el precio de viviendas en **Barcelona, Madrid y Valencia** utilizando datos del año 2018. El enfoque principal es el aprendizaje profundo de las etapas de modelado, desde la ingeniería de variables hasta la explicatividad avanzada.

---

## 📊 1. Estrategia de Datos y Unificación

Se ha optado por un **procesamiento agrupado** de los tres datasets (`df_Barcelona`, `df_Madrid`, `df_Valencia`).

### Justificación:
* **Volumen de Datos:** Al unir las ciudades, el modelo dispone de una base estadística más amplia para aprender patrones comunes (ej. el impacto de tener ascensor o terraza).
* **Variable Global:** Se creó la columna `DISTANCE_TO_MAIN_AVENUE` unificando las distancias a la Diagonal, Castellana y Blasco Ibáñez.
* **Control de Ubicación:** Se añadieron variables *One-Hot* (`IS_MADRID`, etc.) para que el modelo identifique los sesgos de precio específicos de cada mercado local.




---

## ⚙️ 2. Preprocesado y Escalado (Justificación Técnica)

En este proyecto, el preprocesado se realiza de forma **manual e individual** para cada algoritmo para garantizar el entendimiento matemático:

### Transformación del Target
Se aplica `log1p(PRICE)` para normalizar la distribución. Esto evita que las propiedades de lujo (outliers) distorsionen el aprendizaje de los algoritmos basados en el error cuadrático.

### Tipos de Preprocesado según el Modelo:
1. **Modelos Basados en Distancias/Gradientes (KNN, SVR, MLP, Ridge):**
   * **Escalado:** Se aplica `StandardScaler`.
   * **Por qué:** Si el área es 150 y el número de baños es 2, el algoritmo daría un peso 75 veces mayor al área injustificadamente. El escalado iguala las fuerzas.
2. **Modelos Basados en Árboles (CART, Random Forest, AdaBoost, LightGBM):**
   * **Sin Escalado:** Solo requieren imputación y codificación.
   * **Por qué:** Los árboles deciden mediante umbrales (ej. ¿Área > 80?). La magnitud de la variable no afecta a la pureza del nodo.

---

## 🤖 3. Modelización y Algoritmos

Se implementa un abanico diverso de modelos para comparar su capacidad de generalización:

| Categoría | Algoritmo | Hiperparámetros Clave |
| :--- | :--- | :--- |
| **Lineal** | Ridge Regression | `alpha=1.0` para regularización L2. |
| **Instancias** | KNN | `n_neighbors=5` con pesos por distancia. |
| **Árboles** | CART & Random Forest | `max_depth` para controlar el sobreajuste. |
| **Boosting** | AdaBoost & LightGBM | `learning_rate` y `n_estimators`. |
| **DL** | MLP Regressor | Red Neuronal con capas ocultas `(128, 64, 32)`. |
| **AutoML** | H2O AutoML | Búsqueda exhaustiva y *Stacked Ensembles*. |

---

## 📈 4. Evaluación de Métricas

Para cada modelo se calculan:
* **MAE (Mean Absolute Error):** El error promedio en euros (interpretación directa para negocio).
* **RMSE (Root Mean Squared Error):** Penaliza los errores grandes.
* **R² (R-Squared):** Porcentaje de varianza explicado por el modelo.

---

## 💡 5. Explicatividad con SHAP

La explicatividad es el "puente" entre el Data Science y el Negocio. Utilizamos **SHAP (SHapley Additive exPlanations)** para romper la "caja negra":

* **Análisis Global:** Identificamos qué variables mueven el mercado (ej. ¿Es más importante la ubicación o el tamaño?).
* **Análisis Local:** Justificamos por qué una vivienda específica ha sido tasada en X euros, desglosando el aporte de cada característica (terraza, garaje, orientación).



---

## 🚀 6. Conclusión: El Enfoque H2O

Como paso final, se utiliza **H2O AutoML**. Este framework permite:
1. Establecer un **benchmark** de rendimiento superior.
2. Generar **Stacked Ensembles** (combinación de modelos) que suelen superar la precisión de los modelos individuales.
3. Facilitar la **explicatividad integrada** mediante gráficos de dependencia parcial.

---

