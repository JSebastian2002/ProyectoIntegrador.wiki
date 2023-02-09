## **Descripción de los Datos**
La descripción de los datos que formaron parte del proceso para la realizacion del proyecto se pueden visualizar en la pagina que le antecede a esta, puede ver el analisis de cada tipo de dato(columnas) , como su nombre,tipo,proposito y observaciones.
## **Lectura del CSV**

Que es un CSV?

Archivo de texto plano que separa valores con comas, para representar datos tabulares. Fácil de importar y exportar en hojas de cálculo y bases de datos.

Primeramente para  la obtención del archivo moviedataset.csv para su lectura, fue mediante las siguientes asignaturas:
1. Asignatura Programación Funcional y Reactiva: Taller Grupal Semana 10 2Bimestre (GitHub)
2. Practicum 1.1: Anuncio del Docente por la plataforma EVA

Para su respectiva lectura, se requerió crear un Proyecto SBT del lenguaje de programación Scala en los entornos de desarrollo Intellijidea o GitPud.
En nuestro proyecto SBT, nos ubicamos en "build.sbt" y agregamos las siguiente dependencia: 

### "libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10"" 

Con la finalidad de poder acceder a sus metodos y clases que nos permitirá hacer la respectiva Lectura del dataset.
Luego creamos una clase de tipo Object con el nombre "Main" la cual heredera la clase App.

Añadimos los siguientes imports en nuestro Main:
### import com.github.tototoshi.csv._
### import java.io.File

Las siguientes sentencias van al inicio de nuestro programa, permiten la lectura del archivo CSV

val reader = CSVReader.open(new File("<ruta_a>/movie_dataset.csv"))
val data = reader.allWithHeaders()
reader.close()

(new File("<ruta_a>/movie_dataset.csv")) : En esta linea se debe colocar la ruta especifica en donde se ubica nuestro archivo CSV

Ya realizada la lecutura del CSV, estamos listos para el siguiente apartado, el analisis exploratorio de los datos

## **Analisis Exploratorio**

El analisis exploratorio de estos datos, se basara en lo siguiente: 

### Estadisticas Basicas(maximo,minimo,promedio)

### Frecuencias

### Graficas(Representaciónes en diagrama de barras,histogramas,etc)

### Analisis acompañado de graficas de valores nulos y ceros 

Todos estos analisis se haran en las columnas de tipo numerico y texto(String y JSON).

Para hacer las estadisticas basicas de las columnas numericas, debemos transformarlas a un valor de tipo numerico(Int,Double,Long) , para realizar esto primeramente con nuestro val data(aqui se almacenan todo el cojunto de datos del dataset) , debemos asignarle un nuevo val que puede tomar el nombre de la columna a la que vamos analizar, por ejemplo:   val budget = data  que corresponde a el presupuesto de la pelicula, luego con la funcion map, mapear para acceder a los valores de la columna "budget", luego hacer otro map para transformar los valores a entero(Int).

Ejemplo:

  val presupuesto = data //asignamos 

    .map(elemento => elemento("budget") mediante el mapeo accedemos a la columna budget

    .map(_.toint) //Convertimos a Int

Y en este ejemplo observamos las sentencias generales para tener listo nuestros valores para realizar la respectiva estadistica, siguiendo con el ejemplo: 

  val maxpre = presupuesto.map(_.).max  //creamos una variable maxpre que sera igual a presupuesto mapeado a max que devuelve el valor mas alto de la columna 

  val minpre = presupuesto.map(_.).filter(_ != 0).min  //creamos una variable minpre que sera igual a presupuesto mapeado a y luego filtrado para que solo devuelva todo aquellos valores diferente de 0 y aplica la funcion min(devuelve el valor minimo de la columna


  val sumpre = presupuesto.map(_.).sum

  val lenpre = presupuesto.map(_.).length

  val avgpre = sumpre / lenpre




