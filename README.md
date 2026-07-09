# Clasificación de la Enfermedad de Parkinson mediante Análisis Multidimensional de la Fonación

**Enfoque Comparativo y de Interpretabilidad Clínica**

Proyecto final — Asignatura *IA para Salud* (BME513)
Doctorado en Ciencias e Ingeniería para la Salud, Universidad de Valparaíso, Chile

**Autor:** Robinson Moreno Martínez

---

## Descripción del proyecto

Este proyecto compara dos enfoques de clasificación automática de la Enfermedad de
Parkinson (EP) a partir de características acústicas de la voz: un modelo **interpretable**
(Regresión Logística con regularización L2/Elastic Net) y un modelo de **alta precisión**
de referencia (Random Forest), utilizando el [*Parkinson's Data Set*](https://archive.ics.uci.edu/dataset/174/parkinsons)
del UCI Machine Learning Repository (Little et al., 2009).

La pregunta central: **¿puede un modelo interpretable alcanzar un desempeño clínicamente
aceptable como herramienta de tamizaje para la EP, explicando al mismo tiempo su
razonamiento en términos neurofisiológicos?**

El proyecto incluye, entre otros elementos:

- Un pipeline completo de preprocesamiento (SMOTE, normalización, selección de variables
  con criterio clínico-bibliográfico).
- Comparación de modelos bajo hiperparámetros por defecto y optimizados (`GridSearchCV`).
- Un hallazgo metodológico central: la partición de datos por grabación (en vez de por
  paciente) infla artificialmente el desempeño del Random Forest, lo que se corrige
  mediante validación cruzada agrupada por paciente (`GroupKFold`).
- Dos análisis de interpretabilidad complementarios: coeficientes de la Regresión
  Logística y valores SHAP sobre el Random Forest.

El informe completo, con la discusión detallada de cada resultado, está en
[`report/InformeFinal_Proyecto_IASALUD.pdf`](report/InformeFinal_Proyecto_IASALUD.pdf).

---

## Estructura del repositorio

```
.
├── README.md                      <- Este archivo
├── requirements.txt                <- Dependencias de Python
├── notebook/
│   └── Codigo_Proyecto_IA_MorenoRobinson_FINAL.ipynb  <- Pipeline completo (código fuente del análisis)
├── report/
│   ├── InformeFinal_Proyecto_IASALUD.tex    <- Código fuente LaTeX del informe
│   ├── references.bib                       <- Bibliografía (BibTeX)
│   ├── InformeFinal_Proyecto_IASALUD.pdf    <- Informe final compilado (PDF)
│   ├── InformeFinal_Proyecto_IASALUD.lyx    <- Documento LyX (opcional, para edición visual)
│   └── figures/                    <- Figuras generadas por el notebook, usadas en el informe
│       ├── fig01_distribuciones_univariadas.png
│       ├── fig02_distribuciones_por_status.png
│       ├── fig03_analisis_bivariado.png
│       ├── fig04_pairplot.png
│       ├── fig05_smote_antes_despues.png
│       ├── fig06_experimento1_comparacion.png
│       ├── fig07_curva_roc.png
│       ├── fig08_curva_pr_auprc.png
│       ├── fig09_calibracion.png
│       ├── fig10_coeficientes_corregidos.png
│       ├── fig10b_coeficientes_sin_corregir_apoyo.png
│       ├── fig11_shap_summary.png
│       ├── fig12_shap_dependence.png
│       └── fig13_experimento2_matrices.png
└── data/
    └── README.md                   <- Instrucciones para obtener el dataset (no incluido aquí)
```

---

## Dataset

Este proyecto utiliza el **Parkinson's Data Set** del UCI Machine Learning Repository
(195 grabaciones de voz sostenida, 32 pacientes, 23 variables acústicas).

**No es necesario descargar nada manualmente.** El notebook obtiene el dataset
automáticamente al ejecutarse, mediante la librería `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo
parkinsons = fetch_ucirepo(id=174)
```

Por este motivo, no se incluyen archivos de datos en este repositorio (el dataset es
liviano, pero se prioriza siempre obtenerlo desde la fuente oficial para garantizar que
esté actualizado y correctamente atribuido). Más detalles en [`data/README.md`](data/README.md).

---

## Requisitos de software

- Python 3.10 o superior
- Jupyter Notebook o Google Colab (recomendado, no requiere instalación local)

### Dependencias de Python

Todas las dependencias están listadas en [`requirements.txt`](requirements.txt):

```
pandas
numpy
matplotlib
seaborn
scikit-learn
imbalanced-learn
shap
ucimlrepo
```

---

## Instalación

### Opción A: Google Colab (recomendado, sin instalación local)

1. Sube `notebook/Codigo_Proyecto_IA_MorenoRobinson_FINAL.ipynb` a [Google Colab](https://colab.research.google.com/).
2. Ejecuta la primera celda, que instala automáticamente cualquier dependencia faltante
   (`ucimlrepo`, `shap`, `imbalanced-learn`) mediante `pip install`.
3. Continúa ejecutando el resto de las celdas en orden.

### Opción B: Entorno local

Clona este repositorio y crea un entorno virtual:

```bash
git clone <URL-de-este-repositorio>
cd <nombre-del-repositorio>
python -m venv venv
source venv/bin/activate        # En Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebook/Codigo_Proyecto_IA_MorenoRobinson_FINAL.ipynb
```

---

## Instrucciones de ejecución (reproducir los experimentos)

El notebook está organizado en **etapas secuenciales**. Las celdas dependen de variables
creadas en etapas anteriores, por lo que deben ejecutarse **en orden, de arriba hacia
abajo**, sin saltos:

1. **Carga y curaduría de datos** — descarga el dataset y verifica el número real de
   pacientes (32, no 31 como indica la documentación oficial de UCI).
2. **Exploración y selección de variables** — análisis univariado, bivariado, y selección
   de 8 variables representativas.
3. **Balance de clases y preprocesamiento** — SMOTE + `StandardScaler` + partición
   train/test.
4. **Experimento N°1** — Regresión Logística vs. Random Forest con hiperparámetros por
   defecto (Accuracy, F2-Score, AUC-ROC, Precision/Recall/F1, curva Precision-Recall,
   calibración).
5. **Interpretabilidad** — coeficientes de la Regresión Logística y valores SHAP del
   Random Forest.
6. **Validación robusta por paciente** — `GroupKFold` agrupando por paciente (sustituto
   metodológico de validación externa).
7. **Optimización de hiperparámetros y Experimento N°2** — `GridSearchCV` (L1/L2/Elastic
   Net para la Regresión Logística; profundidad y número de árboles para el Random
   Forest) y reentrenamiento final.

El tiempo total de ejecución completo es de aproximadamente 5-10 minutos en Google Colab
(la búsqueda en grilla del paso 7 es la etapa más lenta).

---

## Resultado principal

Bajo una partición de datos por grabación (la práctica habitual en la literatura), el
Random Forest supera consistentemente a la Regresión Logística. Sin embargo, al
corregir la validación para evitar que grabaciones del mismo paciente queden repartidas
entre entrenamiento y prueba, la ventaja del Random Forest se reduce sustancialmente, y
la Regresión Logística optimizada termina superándolo (AUC-ROC = 0.895 vs. 0.882). El
detalle completo de este hallazgo está en la Sección 4.4 y 5.2 del informe.

---

## Referencias principales

- Little, M. A. et al. (2009). *Suitability of dysphonia measurements for telemonitoring
  of Parkinson's disease*. IEEE Transactions on Biomedical Engineering, 56(4), 1015-1022.
- Swain, K. P. et al. (2024). *Towards Early Intervention: Detecting Parkinson's Disease
  through Voice Analysis with Machine Learning*. The Open Biomedical Engineering Journal.
- Alshammri, R. et al. (2023). *Machine learning approaches to identify Parkinson's
  disease using voice signal features*. Frontiers in Artificial Intelligence.

La bibliografía completa está en [`report/references.bib`](report/references.bib).
