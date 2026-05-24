# 🦠 Predicción de COVID-19 mediante Árboles de Decisión

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python" alt="Python Version">
  <img src="https://img.shields.io/badge/Scikit--Learn-Latest-orange?style=for-the-badge&logo=scikit-learn" alt="Scikit-Learn">
  <img src="https://img.shields.io/badge/Status-Finalizado-green?style=for-the-badge" alt="Status">
</p>

---

## 📝 Descripción del Proyecto

Este repositorio contiene un análisis exhaustivo y la implementación de un **Modelo de Árbol de Decisión** para clasificar la severidad de los síntomas del COVID-19. A través del uso de herramientas de Machine Learning, exploramos cómo diferentes síntomas y factores demográficos influyen en la detección y clasificación del virus.

> **Objetivo:** Entender y visualizar la lógica detrás de la clasificación de pacientes basada en sus síntomas reportados.

---

## ✨ Características Principales

- 🔍 **Análisis de Datos:** Preprocesamiento y limpieza de datos categóricos.
- 🌳 **Modelado:** Implementación de árboles de decisión utilizando `DecisionTreeClassifier`.
- 📊 **Visualización:** Generación de gráficos detallados del árbol para interpretar las reglas de decisión.
- 📈 **Métricas:** Evaluación del desempeño mediante precisión, recall y matrices de confusión.

---

## 🛠️ Tecnologías Utilizadas

| Herramienta | Uso |
| :--- | :--- |
| **Python** 🐍 | Lenguaje principal de desarrollo. |
| **Pandas** 🐼 | Manipulación y análisis de datos. |
| **Scikit-Learn** ⚙️ | Creación y entrenamiento del modelo de ML. |
| **Matplotlib/Seaborn** 🎨 | Visualización de datos y gráficos del modelo. |
| **Jupyter Notebook** 📓 | Entorno de desarrollo interactivo. |

---

## 🚀 Instalación y Uso

### 1. Clonar el repositorio
```bash
git clone https://github.com/tu-usuario/covid19-arbol-decision.git
cd covid19-arbol-decision
```

### 2. Preparar el entorno
Se recomienda crear un entorno virtual:
```bash
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install pandas scikit-learn matplotlib seaborn
```

### 3. Dataset
El modelo requiere el archivo `Cleaned-Data.csv`. Puedes descargarlo desde Kaggle:
🔗 [COVID-19 Symptoms Checker Dataset](https://www.kaggle.com/datasets/iamhungundji/covid19-symptoms-checker)

### 4. Ejecución
Abre los notebooks en tu entorno favorito (Jupyter Lab o VS Code):
- `ARbol de decision.ipynb`
- `Covid_arbol.ipynb`

---

## 📂 Estructura del Repositorio

- 📓 `ARbol de decision.ipynb`: Notebook principal con el flujo completo de ML.
- 📓 `Covid_arbol.ipynb`: Notebook secundario con enfoques adicionales de visualización.
- 📄 `REPORTE_MEJORAS.md`: Informe detallado sobre mejoras de seguridad y desarrollo.
- 📄 `README.md`: Este archivo informativo.

---

## 💡 Mejoras Sugeridas
Para un análisis más profundo de cómo mejorar este proyecto en términos de **Seguridad** y **Arquitectura**, consulta el archivo [REPORTE_MEJORAS.md](./REPORTE_MEJORAS.md).

---

<p align="center">
  Hecho con ❤️ para la comunidad científica y tecnológica.
</p>
