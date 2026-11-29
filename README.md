# Producto 1 · Proyecto Integrador: Predicción de Criminalidad Violenta con k-NN

**Asignatura:** Machine Learning y Deep Learning

**Programa:** Escuela de Posgrado – UPG de Ingeniería y Arquitectura · Universidad Peruana Unión (UPeU)

**Docente:** Dr. Johann A. Ospina-Galindez

**Autor:** Ing. Andrés Marcelo Yauricasa Céspedes

## 1. Descripción del problema

Este repositorio contiene la implementación del **Producto 1** del proyecto integrador, orientado a formular un problema de aprendizaje supervisado en el dominio de la **justicia penal y seguridad ciudadana**, aplicar un flujo reproducible de preparación de datos sin fuga de información (*data leakage*) y construir un modelo de referencia basado en *k* vecinos más cercanos (`KNeighborsRegressor`).

* **Pregunta de investigación:** ¿Cómo predecir la tasa normalizada de delitos violentos per cápita (`ViolentCrimesPerPop`) de una jurisdicción o comunidad a partir de sus indicadores socioeconómicos, demográficos, familiares y de capacidad policial?

* **Tipo de tarea:** Regresión supervisada.

* **Métrica principal:** **RMSE** (Raíz del Error Cuadrático Medio), seleccionada porque penaliza desviaciones severas y se expresa en la misma escala $[0, 1]$ de la variable objetivo.

* **Resultados principales en prueba ($k_{\text{ópt}} = 7$):** Reducción del RMSE de `0.2335` (modelo trivial de la media) a `0.1549` (-33.66 %), alcanzando un $R^2 = 0.5596$.

## 2. Fuente y descripción de los datos

* **Conjunto de datos:** *Communities and Crime Data Set* (Redmond, 2002).

* **Repositorio oficial:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/183/communities+and+crime)

* **Licencia:** Creative Commons Attribution 4.0 International (CC BY 4.0).

* **Dimensiones utilizadas:** `1,994` observaciones (comunidades/jurisdicciones) y `13` predictores seleccionados (12 variables numéricas socioeconómicas, demográficas y policiales, más 1 variable categórica territorial derivada `tipo_zona`), sin datos personales identificables.

* **Carga automatizada:** El notebook descarga los archivos `communities.data` y `communities.names` directamente desde los servidores públicos de UCI sin requerir descarga manual.

## 3. Estructura del repositorio

* `S01_Producto1_Justicia_KNN.ipynb`: Notebook principal de Google Colab ejecutado de principio a fin con análisis exploratorio, particiones 60/20/20, preprocesamiento (`SimpleImputer` y `StandardScaler` ajustados solo en entrenamiento), selección de $k$, análisis de variabilidad en 5 semillas y evaluación final en prueba.

* `README.md`: Documentación general del problema, los datos y los pasos de reproducción.

* `requirements.txt`: Versiones exactas de las bibliotecas de Python empleadas en la ejecución.

## 4. Instrucciones de ejecución

### Opción A: Ejecución en Google Colab (recomendada)

1. Abrir el archivo `S01_Producto1_Justicia_KNN.ipynb` en [Google Colab](https://colab.research.google.com/).

2. Seleccionar en el menú superior **Entorno de ejecución → Reiniciar sesión y ejecutar todo**.

3. El cuaderno descargará los datos desde UCI y reproducirá todas las tablas y figuras automáticamente.

### Opción B: Ejecución local

1. Clonar este repositorio:

   ```bash
   git clone https://github.com/Andres261993/ml-producto1-justicia-knn.git
   cd ml-producto1-justicia-knn
   ```

2. Crear un entorno virtual e instalar las dependencias exactas:

   ```bash
   pip install -r requirements.txt
   ```

3. Iniciar Jupyter Notebook o JupyterLab y ejecutar todas las celdas de `S01_Producto1_Justicia_KNN.ipynb`:

   ```bash
   jupyter notebook S01_Producto1_Justicia_KNN.ipynb
   ```