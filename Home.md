# Informe del Proyecto Final

## 1. Introducción

En el presente proyecto se desarrolla una aplicación de inteligencia artificial orientada al análisis de datos de actividad física en un entorno de gimnasio. El objetivo principal es aplicar librerías de software libre y herramientas colaborativas para realizar un procesamiento integral de datos, desde la carga y limpieza hasta el modelado predictivo. Este trabajo no solo hace uso de datos en formato CSV, sino que también integra información desde una base de datos en SQLite, permitiendo una evaluación más completa de los patrones de ejercicio y gasto calórico de los usuarios. El desarrollo se realiza en Google Colab, lo cual permite la colaboración remota, la reutilización del código y el acceso a recursos computacionales en la nube que facilitan la experimentación con modelos de aprendizaje automático.

## 2. Marco teórico de las tecnologías y librerías usadas

El análisis de datos con enfoque en inteligencia artificial se sustenta en una serie de tecnologías y librerías que permiten manejar grandes volúmenes de información, realizar transformaciones, generar visualizaciones y aplicar modelos predictivos. En este proyecto se hace uso de:

**Pandas**, una de las librerías más importantes en el ecosistema de Python para el manejo de datos tabulares. Su estructura principal, los DataFrames, permite una manipulación eficiente y expresiva de los datos, facilitando tareas como la limpieza, filtrado, agregación y combinación de diferentes fuentes.

**NumPy** proporciona soporte para operaciones numéricas de bajo nivel, como la manipulación de arreglos multidimensionales, esenciales para el cálculo científico y para mejorar la eficiencia computacional de algoritmos que requieren operaciones vectorizadas.

**Matplotlib** y **Seaborn** son librerías especializadas en visualización de datos. Matplotlib permite construir gráficos personalizados desde cero, mientras que Seaborn extiende su funcionalidad con una sintaxis más sencilla y estéticamente agradable, siendo útil para detectar patrones y relaciones entre variables.

**Scikit-learn** es una librería de referencia para la implementación de algoritmos de machine learning clásicos. Proporciona herramientas para la división de datos, escalamiento, entrenamiento de modelos, validación cruzada y ajuste de hiperparámetros, además de métricas de evaluación como la matriz de confusión o el reporte de clasificación.

**SQLite3** permite la creación y consulta de bases de datos relacionales de manera local, sin necesidad de servidores externos. En este trabajo se usó para construir una fuente secundaria de datos que complementa y enriquece el dataset original.

**Google Colab**, por su parte, ofrece un entorno basado en notebooks donde es posible ejecutar código Python en la nube, facilitando la documentación del análisis y el trabajo colaborativo. Esta herramienta resulta especialmente útil en contextos académicos y de investigación aplicada.

## 3. Descripción de los datasets usados

El primer conjunto de datos, en formato CSV, contiene 973 registros de usuarios que han realizado ejercicios físicos. Incluye variables como edad, peso, altura, BPM promedio y máximo, calorías quemadas, tipo de entrenamiento (`Workout_Type`), porcentaje de grasa corporal e ingesta de agua. Esta información permite caracterizar el rendimiento fisiológico de los usuarios en función de sus rutinas de ejercicio. Sacados de Kaggle: https://www.kaggle.com/datasets/valakhorasani/gym-members-exercise-dataset 

El segundo dataset fue generado mediante una base de datos SQLite, en la cual se construyó una tabla `ejercicios` que contiene el nombre de la actividad (Yoga, Trote, Ciclismo, Pesas) y su respectiva estimación de calorías quemadas por sesión. Este dataset se usó para enriquecer el primero mediante una relación semántica entre el tipo de ejercicio y el gasto energético esperado, mejorando así la interpretación de los resultados.

## 4. Descripción de los pasos realizados en el proyecto

El flujo de trabajo comenzó con la carga del dataset principal en formato CSV, seguido de una inspección exploratoria para comprender la estructura de los datos. Se implementó un proceso de limpieza basado en la eliminación de valores atípicos (outliers), especialmente en columnas numéricas, utilizando el método del rango intercuartílico (IQR), lo cual redujo la distorsión causada por datos extremos.

Posteriormente, se creó la base de datos SQLite con una tabla de ejercicios y sus correspondientes calorías estimadas. Se empleó un mapeo entre los valores de `Workout_Type` en el CSV y los nombres de ejercicios en la tabla SQL. Mediante la función `merge` de Pandas, se combinó ambas fuentes, lo que permitió construir una nueva variable con calorías estimadas que sirvió como referencia comparativa frente a las calorías registradas.

Se abordó también el balanceo de clases en la variable objetivo mediante técnicas como sobremuestreo (SMOTE o RandomOverSampling) en caso de ser necesario, lo cual es crucial para evitar sesgos en la predicción de modelos de clasificación.

Finalmente, se entrenaron tres modelos de clasificación: Random Forest, K-Nearest Neighbors (KNN) y Support Vector Machine (SVM). Para cada modelo se utilizó `GridSearchCV` con el fin de identificar los mejores hiperparámetros, utilizando validación cruzada para evitar sobreajuste. Se evaluó el desempeño de cada modelo mediante matrices de confusión y reportes de clasificación.

### 4.1 Visualizaciones generadas

Entre las visualizaciones destacadas se encuentra el gráfico de dispersión entre las calorías reales y estimadas, que permitió explorar la correlación entre ambas variables. Además, se generaron gráficos de barras para comparar el promedio de calorías quemadas por tipo de ejercicio y por género, lo cual reveló diferencias fisiológicas y de rendimiento. También se construyeron histogramas para analizar la distribución de variables clave como BPM promedio, duración de la sesión y porcentaje de grasa corporal. Las matrices de confusión mostraron visualmente el desempeño de cada modelo, permitiendo identificar patrones de clasificación errónea y aciertos.

## 5. Conclusiones

El proyecto demuestra que la integración de diferentes fuentes de datos y el uso de herramientas colaborativas permiten obtener resultados significativos en el análisis de patrones de comportamiento físico. La limpieza de datos, especialmente la eliminación de outliers y el balanceo de clases, resultó esencial para mejorar la precisión y estabilidad de los modelos. El uso de SQLite proporcionó un contexto adicional para estimar calorías teóricas, que pudieron ser contrastadas con las calorías registradas empíricamente, lo cual enriquece el análisis.

En cuanto al rendimiento de los modelos, Random Forest se destacó por su capacidad de generalización y su robustez ante ruido, mientras que KNN y SVM ofrecieron un desempeño competitivo bajo determinadas configuraciones de hiperparámetros. La capacidad de interpretar los resultados a través de visualizaciones fue fundamental para comunicar los hallazgos de manera clara.

## 6. Bibliografía
- Hunter, J. D. (2007). *Matplotlib: A 2D graphics environment*. Computing in Science & Engineering, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

- McKinney, W. (2010). *Data Structures for Statistical Computing in Python*. In S. van der Walt & J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 51–56). https://doi.org/10.25080/Majora-92bf1922-00a

- Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., ... & Duchesnay, E. (2011). *Scikit-learn: Machine Learning in Python*. Journal of Machine Learning Research, 12, 2825–2830. http://jmlr.org/papers/v12/pedregosa11a.html

- Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., ... & Oliphant, T. E. (2020). *Array programming with NumPy*. Nature, 585(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2

- Hipp, D. R. (n.d.). *SQLite Documentation*. SQLite. https://sqlite.org/docs.html

- Google. (n.d.). *Welcome to Colaboratory*. Google Colab. https://colab.research.google.com/

