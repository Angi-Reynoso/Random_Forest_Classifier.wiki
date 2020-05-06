# Bienvenido a Random Forest Classifier Wiki
## Índice
* [Introducción](#introducción)
* [Descripción](#descripción)  
* [¿Cómo funciona Random Forest Classifier?](#cómo-funciona-random-forest-classifier)  
* [Vídeo](#vídeo) 
* [Ejemplo en Spark Scala](#ejemplo-en-spark-scala)     
* [Referencias](#referencias)  

<br>

## Introducción
En Random Forest se ejecutan varios algoritmos de árbol de decisiones en lugar de uno solo. Para clasificar un nuevo objeto basado en atributos, cada árbol de decisión da una clasificación y finalmente la decisión con más “votos” es la predicción del algoritmo. Para regresión, se toma el promedio de las salidas (predicciones) de todos los árboles.  
<img src="https://images2.imgbox.com/38/cb/E915UsHK_o.jpeg" alt="Title" width="50%">
<br>

## Descripción
Random Forest es un método versátil de aprendizaje automático capaz de realizar tanto tareas de regresión como de clasificación. También lleva a cabo métodos de reducción dimensional, trata valores perdidos, valores atípicos y otros pasos esenciales de exploración de datos. Es un tipo de método de aprendizaje por conjuntos, donde un grupo de modelos débiles se combinan para formar un modelo poderoso.    
<br>

## ¿Cómo funciona Random Forest Classifier?
### Paso 1  
Primero se dividen los datos para los diferentes árboles:
* El proceso de muestreo de los datos con reemplazo se denomina bootstrap.
* Un tercio de los datos no se usan para el entrenamiento y pueden ser usados para test.
* Este conjunto se denomina out of bag (OOB) samples.
<br>
<img src="https://github.com/Angi-Reynoso/Random_Forest_Classifier/blob/master/traningandtest.PNG" 
alt="Title" width="70%">
<br>

### Paso 2  
* Después de dividir los datos se crean los árboles de decisión utilizando los datos previamente divididos, los bootstrap (Training set) con sus OOB (Test set) hasta que cada árbol arroje un resultado.
* Después los resultados de cada árbol se convierten en un voto, al tener varios votos iguales provenientes de diferentes árboles tendremos nuestra predicción.   
<br>
<img src="https://github.com/Angi-Reynoso/Random_Forest_Classifier/blob/master/diagram.PNG" 
alt="Title" width="70%">

<br><br>

## Vídeo

[![RandomForestVideo](http://img.youtube.com/vi/J4Wdy0Wc_xQ/0.jpg)](http://www.youtube.com/watch?v=J4Wdy0Wc_xQ "RandomForest")  
[StatQuest: Random Forests Part 1 - Building, Using and Evaluating.](https://www.youtube.com/watch?v=J4Wdy0Wc_xQ)  

<br>

## Ejemplo en Spark Scala
[Código en Documentación de Spark](http://spark.apache.org/docs/latest/ml-classification-regression.html#random-forest-classifier)  

**Ruta en repositorio de Spark Scala**
* Para Windows: 
  * Ejemplo: `C:\spark-2.3.4-bin-hadoop2.7\examples\src\main\scala\org\apache\spark\examples\ml\RandomForestClassifierExample.scala`  
  * Dataset: `C:\spark-2.3.4-bin-hadoop2.7\data\mllib\sample_libsvm_data.txt`  

* Para Linux: 
  * Ejemplo: `/opt/spark/examples/src/main/scala/org/apache/spark/examples/ml/RandomForestClassifierExample.scala`  
  * Dataset: `/opt/spark/data/mllib/sample_libsvm_data.txt`  

<br>

## Referencias
> González, L. (2018). Aprendizaje Supervisado: Random Forest Classification - Ligdi González. Ligdi González. Recuperado 4 Mayo 2020, a partir de https://ligdigonzalez.com/aprendizaje-supervisado-random-forest-classification/  

> Orellana Alvear, J. (2020). Arboles de decision y Random Forest. Bookdown.org. Recuperado 4 Mayo 2020, a partir de https://bookdown.org/content/2031/ensambladores-random-forest-parte-i.html#random-forest  

> Starmer, J. (2018). StatQuest: Random Forests Part 1 - Building, Using and Evaluating. Recuperado a partir de https://www.youtube.com/watch?v=J4Wdy0Wc_xQ  

> Classification and regression - Spark 2.4.5 Documentation. (2020). Spark.apache.org. Recuperado 4 Mayo 2020, a partir de http://spark.apache.org/docs/latest/ml-classification-regression.html#random-forest-classifier

> [Presentación en Google Drive](https://docs.google.com/presentation/d/1HcRkAjw0k0L949Ei3qgcIal5DDcmGKJg12dTOfC2YoE/edit?usp=sharing)  

> [Código con Comentarios (Ejemplo Random Forest Classifier)](https://github.com/Angi-Reynoso/Random_Forest_Classifier/wiki/C%C3%B3digo-Comentado)