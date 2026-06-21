# Predicción de Lluvia en Australia — CRISP-DM

Proyecto académico de minería de datos (DuocUC) que aplica la metodología **CRISP-DM** completa sobre el dataset público [`weatherAUS`](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package) para predecir la ocurrencia y magnitud de lluvia en Australia, comparando **5 modelos de Machine Learning** sobre 2 targets distintos.

**Equipo:** Rodrigo Ayala · David Miranda · Benjamín Soto

---

## 📊 Resultados principales

### Clasificación — ¿Lloverá mañana? (`RainTomorrow`)

| Modelo | Accuracy | F1-Macro | Recall |
|---|---|---|---|
| Árbol de Decisión | 0.7485 | 0.6982 | 0.7522 |
| Naive Bayes | 0.7900 | 0.7139 | 0.7267 |
| **SVM (kernel RBF)** | **0.7906** | **0.7353** | **0.7739** |

Los tres modelos superan la línea base del clasificador trivial (77.6% accuracy). **SVM** obtuvo el mejor desempeño general, entrenado sobre una muestra estratificada de 12.000 filas por restricciones computacionales (ver nota metodológica en el notebook).

![Comparación de modelos de clasificación](images/comparacion_clasificacion.png)

### Regresión — ¿Cuántos mm lloverá mañana? (`RISK_MM`)

| Modelo | R² | RMSE (mm) | MAE (mm) |
|---|---|---|---|
| Regresión Lineal | 0.0407 | 0.3497 | 0.1969 |
| Árbol de Decisión | 0.0488 | 0.3483 | 0.1925 |
| SVR (kernel RBF) | 0.0044 | 0.3563 | 0.1864 |

El desempeño en regresión fue débil en los tres modelos — y eso es, en sí mismo, un hallazgo relevante del proyecto. La causa y el análisis completo están documentados en la sección **Limitaciones y Aprendizajes** del notebook: el tratamiento de outliers (IQR + imputación con mediana) suavizó justo los eventos de lluvia intensa que el modelo de regresión necesitaba aprender a predecir — una tensión real entre una técnica de limpieza válida para clasificación pero contraproducente para regresión sobre la misma variable.

---

## 🔍 Otros hallazgos

- **Apriori:** la combinación *{Alta humedad 15:00, Baja presión}* es el antecedente con mayor *lift* (≈2.12) para predecir lluvia al día siguiente.
- **Correlación:** `Humidity3pm` es el predictor individual más fuerte de lluvia mañana (r ≈ 0.43).
- **Calidad de datos:** 4 variables (`Sunshine`, `Evaporation`, `Cloud3pm`, `Cloud9am`) tenían más de 35% de valores nulos y fueron eliminadas; el resto se imputó con mediana/moda preservando el 100% de los registros.

![Matriz de correlación](images/correlacion_pearson.png)

---

## 🗂️ Estructura del repositorio

```
.
├── prediccion_lluvia_australia_crispdm.ipynb   # Notebook completo, ejecutado
├── data/
│   └── weatherAUS.csv                          # Dataset (142,193 filas)
├── images/                                      # Gráficos exportados del notebook
└── requirements.txt
```

## ▶️ Cómo ejecutar

```bash
git clone <url-del-repo>
cd <repo>
pip install -r requirements.txt
jupyter notebook prediccion_lluvia_australia_crispdm.ipynb
```

## 🧩 Metodología (CRISP-DM)

1. **Comprensión del negocio** — definición de KPIs orientados a alerta temprana agrícola y gestión hídrica.
2. **Comprensión de los datos** — diagnóstico de nulos, distribución de clases, correlaciones.
3. **Preparación de los datos** — eliminación/imputación de nulos, tratamiento de outliers (IQR), encoding, escalamiento, prevención explícita de *data leakage* entre targets.
4. **Modelamiento** — Apriori (reglas de asociación) + 3 modelos de clasificación + 3 modelos de regresión.
5. **Evaluación** — comparación contra línea base, verificación de KPIs definidos en la fase 1.

## 🛠️ Stack técnico

`Python` · `pandas` · `scikit-learn` · `mlxtend` (Apriori) · `seaborn` / `matplotlib`

## 📝 Licencia

Proyecto académico con fines educativos. El dataset `weatherAUS` es de uso público (Commonwealth of Australia, Bureau of Meteorology).
