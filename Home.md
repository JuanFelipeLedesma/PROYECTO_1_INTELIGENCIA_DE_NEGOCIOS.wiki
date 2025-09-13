# Proyecto 1 — Analítica de Textos (Etapa 1)

> Clasificación de textos en español en **ODS1 / ODS3 / ODS4** usando **TF-IDF (1–2)** + modelos clásicos (NB, LR, SVM).  
> **Mejor modelo (CV 5-fold, macro-F1):** **Linear SVM = 0.9724**; LR = 0.9494; NB = 0.8034.  
> **Entrega clave:** `data/test_etiquetado.xlsx` con columna **`prediccion_modelo`**.

---

## 1) Resumen ejecutivo
Trabajamos con **2.424 textos** de entrenamiento (`textos`, `labels`) y **152 textos** de prueba (`Textos_espanol`). Mapeamos `labels` como **1→ODS1**, **3→ODS3**, **4→ODS4** para lectura más clara.

Representamos texto con **TF-IDF** (unigramas y bigramas) y normalizamos acentos. Probamos **Naive Bayes (NB)**, **Regresión Logística (LR)** y **Linear SVM (SVM)**. Con **validación estratificada 5-fold** y métrica **macro-F1**, el mejor fue **SVM = 0.9724**, seguido de **LR = 0.9494** y **NB = 0.8034**.

Entregamos el archivo **`data/test_etiquetado.xlsx`** con la columna **`prediccion_modelo`**, más evidencias: **reporte de clasificación out-of-fold**, **matriz de confusión** y **términos más influyentes por clase**.

---

## 2) Datos
- **Train:** `Datos_proyecto.xlsx` (2.424 filas; columnas `textos` y `labels`=1/3/4).  
- **Test:** `Datos de prueba_proyecto.xlsx` (152 filas; columna `Textos_espanol`).  
- **Distribución (train):** ODS1=**505** (20.8%), ODS3=**894** (36.9%), ODS4=**1025** (42.3%).  
- **Preparación:** minúsculas, **normalización de acentos**, **TF-IDF (1–2)**; sin stopwords genéricas para preservar señal del dominio.

**Evidencias útiles:**  
- 🔗 `evaluation/model_selection.json` *(muestra F1 de NB/LR/SVM)*

---

## 3) Modelado y evaluación
**Pipeline:** TF-IDF (1–2) → Clasificador (NB / LR / SVM).  
**Validación:** 5-fold estratificada, **macro-F1** como métrica principal.

**Tabla de comparación**
| Modelo | Macro-F1 (CV) |
|---|---:|
| **Linear SVM** | **0.9724** |
| Logistic Regression | 0.9494 |
| Naive Bayes | 0.8034 |

**Evidencias (enlaza a tu repo):**  
- 🔗 `evaluation/cv_classification_report.txt`  
- 🔗 `evaluation/cv_confusion_matrix.png` **o** `evaluation/cv_confusion_matrix.csv`

---

## 4) Resultados y uso
**Entrega del curso:** `data/test_etiquetado.xlsx` con **`prediccion_modelo`** (mismo orden y cardinalidad del test).  
**Uso esperado:** enrutar cada texto al ODS correcto y construir tableros por ODS (volumen, tendencias).  
**Casos frontera:** textos muy cortos o ambiguos → revisión experta.

**Explicabilidad — términos TOP por ODS**  
*(Pega 10–15 términos por clase desde `evaluation/top_words.txt`)*

- **ODS1:** _[10–15 términos]_  
- **ODS3:** _[10–15 términos]_  
- **ODS4:** _[10–15 términos]_

**Enlaces rápidos:**  
- 🔗 `data/test_etiquetado.xlsx`  
- 🔗 `evaluation/top_words.txt`

---

## 5) Trabajo en equipo (2 integrantes, 3 algoritmos)

**Integrantes**  
- **Juan Felipe Ledesma Velasquez — Data & NB/LR**  
- **Juan Andrés Vargas Bolaños — Modelado (SVM) & Evaluación**

**Asignación de algoritmos (obligatoria)**  
| Algoritmo | Responsable | Resultado (macro-F1 CV) | Evidencia |
|---|---|---:|---|
| Naive Bayes (NB) | **Juan Felipe Ledesma Velasquez** | **0.8034** | `evaluation/model_selection.json`, logs `[CV] nb` |
| Regresión Logística (LR) | **Juan Felipe Ledesma Velasquez** (rev. Juan Andrés) | **0.9494** | `evaluation/model_selection.json`, logs `[CV] lr` |
| Linear SVM (SVM) | **Juan Andrés Vargas Bolaños** | **0.9724** | `evaluation/model_selection.json`, reporte/matriz, `top_words.txt` |

**Roles y tareas**  
- **Juan Felipe Ledesma Velasquez.** Datos (train/test), preprocesamiento y TF-IDF (1–2), implementación y corridas de **NB/LR**, documentación (sección Datos), orden del repo y publicación de `test_etiquetado.xlsx`.  
- **Juan Andrés Vargas Bolaños.** Implementación y corridas de **SVM**, selección por macro-F1, **matriz de confusión out-of-fold**, **términos TOP**, etiquetado del test y validación.

**100-split y horas** *(ajusta a lo real)*  
| Integrante | % | Horas |
|---|---:|---:|
| Juan Felipe Ledesma Velasquez | **55%** | [X h] |
| Juan Andrés Vargas Bolaños | **45%** | [Y h] |

**Uso de IA**  
IA (ChatGPT) para plantillas de código, Canvas y organización del repo. Todas las decisiones técnicas se validaron manualmente y se ejecutaron localmente.

---

## 6) Reproducibilidad (cómo correr)
```bash
# 1) Entrenar y seleccionar modelo (CV)
python src/train_from_excel.py

# 2) Evidencias de evaluación
python src/make_cv_reports.py
# (opcional)
python src/plot_confusion_matrix.py

# 3) Explicabilidad (términos TOP por ODS)
python src/explain_top_words.py

# 4) Generar ENTREGA del curso (Excel etiquetado)
python predict_excel.py
