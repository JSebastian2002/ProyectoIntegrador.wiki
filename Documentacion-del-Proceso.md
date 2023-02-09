## **Descripción de los Datos**
La descripción de los datos que formaron parte del proceso para la realización del proyecto se puede visualizar en la página que le antecede a esta. Se puede ver el análisis de cada tipo de dato (columnas), como su nombre, tipo, propósito y observaciones.
## **Lectura del CSV**

Que es un CSV?

Archivo de texto plano que separa valores con comas, para representar datos tabulares. Fácil de importar y exportar en hojas de cálculo y bases de datos.

Primeramente para la obtención del archivo "moviedataset.csv" para su lectura, fue mediante las siguientes asignaturas:
1. Asignatura Programación Funcional y Reactiva: Taller Grupal Semana 10 2Bimestre (GitHub)
2. Practicum 1.1: Anuncio del Docente por la plataforma EVA

Para su respectiva lectura, se requirió crear un proyecto SBT del lenguaje de programación Scala en los entornos de desarrollo IntelliJ IDEA o GitHub.
En nuestro proyecto SBT, nos ubicamos en "build.sbt" y agregamos la siguiente dependencia:

### "libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10"" 

Con la finalidad de poder acceder a sus métodos y clases que nos permitirán hacer la respectiva lectura del dataset. Luego creamos una clase de tipo Object con el nombre "Main", la cual heredará la clase App.

Añadimos los siguientes imports en nuestro Main:

### import com.github.tototoshi.csv._
### import java.io.File

Las siguientes sentencias van al inicio de nuestro programa y permiten la lectura del archivo CSV:

val reader = CSVReader.open(new File("<ruta_a>/movie_dataset.csv"))
val data = reader.allWithHeaders()
reader.close()

(new File("<ruta_a>/movie_dataset.csv")) : En esta línea se debe colocar la ruta específica en donde se ubica nuestro archivo CSV.

Ya realizada la lectura del CSV, estamos listos para el siguiente apartado, el análisis exploratorio de los datos.

## **Análisis Exploratorio**

El análisis exploratorio de estos datos se basará en lo siguiente:

### Estadisticas Basicas(máximo,íinimo,promedio)

### Frecuencias

### Graficas(Representaciónes en diagrama de barras,histogramas,etc)

### Analisis acompañado de graficas de valores nulos y ceros 

Todos estos analisis se haran en las columnas de tipo numerico y texto(String y JSON).

Para hacer las estadisticas basicas de las columnas numericas, debemos transformarlas a un valor de tipo numerico(Int,Double,Long) , para realizar esto primeramente con nuestro val data(aqui se almacenan todo el cojunto de datos del dataset) , debemos asignarle un nuevo val que puede tomar el nombre de la columna a la que vamos analizar, por ejemplo:   val budget = data  que corresponde a el presupuesto de la pelicula, luego con la funcion map, mapear para acceder a los valores de la columna "budget", luego hacer otro map para transformar los valores a entero(Int).

Ejemplo:

     val presupuesto = data //asignamos.

    .map(elemento => elemento("budget") mediante el mapeo accedemos a la columna budget.

    .map(_.toint) //Convertimos a Int.

Ojo: Algunas columnas deben ser convertidas a un valor numerico con Try , ya que pueden contener exepciones, por ejemplo:

  
  val revenue = data //Ingresos(valores numericos muy grandes: "250000000000" , se requiere transformar a toLong

    .map(elem => elem("revenue")) //Accediendo a la columna "revenue" 

    .map(elem => Try {
      (elem.toLong
//Se hace un try mediante el mapeado de la columna
    })

    .filter(f => f.isSuccess)   // Filtra todos los elementos transoformados correctamente.

    .map(_.get)  // Obtenemos los valores mediante la funcion maeo y la funcion get

Y en este ejemplo observamos las sentencias generales para tener listo nuestros valores para realizar la respectiva estadistica, siguiendo con el primer ejemplo: 

  val maxpre = presupuesto.map(_.).max  //creamos una variable maxpre que sera igual a presupuesto mapeado a max que devuelve el valor mas alto de la columna.

  val minpre = presupuesto.map(_.).filter(_ != 0).min  //creamos una variable minpre que sera igual a presupuesto mapeado a y luego filtrado para que solo devuelva todo aquellos valores diferente de 0 y aplica la funcion min(devuelve el valor minimo de la columna.


  val sumpre = presupuesto.map(_.).sum  //Mapea y aplica la funcion sum (suma todos los elementos de la colección(valores de la columna).

  val lenpre = presupuesto.map(_.).length // Mapea y aplica la funcion length(devuelve la logintud de la columna).

  val avgpre = sumpre / lenpre // Se crea una val avgpre que sera el promedio siendo resultado de la suma y division de la columna (sumpre y lenpre).

Y usamos estas sentencias como referencia para las estadisticas de las demas columnas(exixten variaciónes, algunas deben ser convertidas a real o Long(numero entero grande) dependiendo de la naturaleza de los valores de la columna.





