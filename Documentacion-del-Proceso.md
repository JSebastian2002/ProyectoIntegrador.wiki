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

### Estadisticas Basicas(máximom,íinimo,promedio)

### Frecuencias

### Análisis  de valores nulos y ceros 

### Graficas(Representaciónes en diagrama de barras,histogramas,etc)


Todos estos análisis se harán en las columnas de tipo numérico y texto (String y JSON).

### Análisis Columnas Numericas(Estadisticas Basicas)

Para hacer las estadísticas básicas de las columnas numéricas, debemos transformarlas a un valor de tipo numérico (Int, Double, Long), para realizar esto, primero con nuestro val "data" (aquí se almacenan todo el conjunto de datos del dataset), debemos asignarle un nuevo val que puede tomar el nombre de la columna a la que vamos a analizar, por ejemplo: val "budget" = data que corresponde al presupuesto de la película, luego con la función "map", mapear para acceder a los valores de la columna "budget", luego hacer otro "map" para transformar los valores a entero (Int).

Ejemplo:

val presupuesto = data // asignamos

.map(elemento => elemento("budget")) // mediante el mapeo accedemos a la columna "budget"

.map(_.toInt) // Convertimos a Int.

Ojo: Algunas columnas deben ser convertidas a un valor numérico con "Try", ya que pueden contener excepciones, por ejemplo:

val ingresos = data // ingresos (valores numéricos muy grandes: "250000000000", se requiere transformar a "toLong")

.map(elem => elem("revenue")) // Accediendo a la columna "revenue"

.map(elem => Try {
elem.toLong // Se hace un "try" mediante el mapeado de la columna

})
.filter(f => f.isSuccess) // Filtra todos los elementos transformados correctamente

.map(_.get) // Obtenemos los valores mediante la función "map" y la función "get"

Y en este ejemplo observamos las sentencias generales para tener listo nuestros valores para realizar la respectiva estadística, siguiendo con el primer ejemplo:

val maxPre = presupuesto.max // creamos una variable "maxPre" que será igual a "presupuesto" mapeado a "max" que devuelve el valor más alto de la columna.

val minPre = presupuesto.filter(_ != 0).min // creamos una variable "minPre" que será igual a "presupuesto" filtrado para que solo devuelva todo aquello cuyo valor sea diferente de 0 y se aplica la función "min" (devuelve el valor mínimo de la columna).

Valor sumPre = presupuesto.map(_.).sum(); //Mapea y aplica la función suma (suma todos los elementos de la colección (valores de la columna).

Valor lenPre = presupuesto.map(_.).length(); // Mapea y aplica la función length (devuelve la longitud de la columna).

Valor avgPre = sumaPresupuesto / longitudPresupuesto; // Se crea un valor promedioPresupuesto que será el resultado de la suma y la división de la columna (sumPre y lenPre).

Y utilizamos estas sentencias como referencia para las estadísticas de las demás columnas (existen variaciones, algunas deben ser convertidas a real o long (número entero grande) dependiendo de la naturaleza de los valores de la columna.

### Análisis Columnas Texto(Frecuencias)

En las columnas de tipo texto cómo original_language, original_title, keywords y etc, no podemos realizar estadisticas basicas , ya que estas solo corresponden con el analisis de valores tipo numericos, entonces para este caso, haremos frecuencia(Numero de veces que repite un elemento).

Para sacar las frecuencias de cada columna usaremos como referencia estas sentencias:

    flatMap(elem => elem.get("nombredelacolumna_texto"))   //Accedemos a los elementos de la columna especificá

    groupBy(identity)     // Agrupamos los elementos mediante un groupby identity(expresión lamda = x => x)

    map { case (keyword, lista) => (keyword, lista.size) }       //Keyword(elemento), lista.size(veces que se repitio)

    toList // Transformamos a Lista

    sortBy(_._2) // Con esta función ordenamos los elementos de menor a mayor

    reverse // Se pasa a ordenar de mayor a menor

Nota: En algunas columnas de tipo texto, existen palabras sin separador definido, las cuales son: "keywords" y "genres" , para solucionar este problema con las siguientes sentencias:

//Keywords

  val keywords = data

    .flatMap(elem => elem.get("keywords"))

    .flatMap(elem => elem.split("\\s")) //Funcion Split para remplazar los espacios en blanco

    .filter(f1 => f1 != "on")

    .filter(f1 => f1 != "of")

    .filter(vacios => vacios.trim.nonEmpty) 

//Genres

  val genres = data

    .flatMap(elem => elem.get("genres")) 

    .flatMap(elem => elem.split("\\s"))  //Funcion Split para remplazar los espacios en blanco

    .map {
      case "Science" => "Science Fiction"           
      case "Fiction" => null
      case x => x
    }
    .filter(f => f != null)

    .groupBy(identity)

    .map { case (keyword, lista) => (keyword, lista.size) }

    .toList

    .sortBy(_._2)

    .reverse


### Frecuencias en columnas tipo JSON

En este dataset existen 4 columnas JSON que son las siguientes:

### ProductionCompanies:  Arreglo de Objetos(JSONArray): 

[
   {
      "name":"Ingenious Film Partners",
      "id":289
   },
   {
      "name":"Twentieth Century Fox Film Corporation",
      "id":306
   },
   {
      "name":"Dune Entertainment",
      "id":444
   },
   {
      "name":"Lightstorm Entertainment",
      "id":574
   }
]

### Production Countries: JSON De tipo Arreglo(JSONArray):


[{"iso_3166_1": "US", "name": "United States of America"}, {"iso_3166_1": "GB", "name": "United Kingdom"}]

### Spoken Languages: JSON De tipo Arreglo(JSONArray):

[{"iso_639_1": "en", "name": "English"}]


### Crew: JSON De tipo Arreglo(JSONArray):

[
   {
      "name":"Andrew Stanton",
      "gender":2,
      "department":"Writing",
      "job":"Screenplay",
      "credit_id":"52fe479ac3a36847f813eaa3",
      "id":7
   },
   {
      "name":"Andrew Stanton",
      "gender":2,
      "department":"Directing",
      "job":"Director",
      "credit_id":"52fe479ac3a36847f813ea65",
      "id":7
   }
]

Para sacar la frecuencia de este tipo de datos, a continuación como referencia las sentencias de análisis en unos de los 4 JSON que hay:

  val productionCountries = data

    .flatMap(row => row.get("production_countries"))

    .map(row => Json.parse(row))

    .flatMap(jsonData => jsonData \\ "name")


    .map(jsValue => jsValue.as[String])

Accedemos a la columna JSON "production_countries" luego parseamos esta columna , con la funcion flatMap, sacamos el elemento de la clave "name"
mapeamos y tratamos nuestro jsValue como un String.

------------------------------------------------------------------------------
    .groupBy(identity)
    .map { case (keyword, lista) => (keyword, lista.size) }
    .toList
    .sortBy(_._2)
    .reverse
    .take(10)
  println(productionCountries)



### Análisis de valores nulos y ceros 

En este análisis trataremos de determinar cuantos 0 existen en las columnas numericas y cuantos vacios existen las columnas no numericas y JSON

A continuación el codigo referencial para nuestro análisis:

  val budgetnys = data

    .map(elem => elem("budget"))

    .map(_.toInt)

    .groupBy {
      case 0 => None      //Si existen 0 en la columna , 0 pasará a None(Nulos)

      case (_) => Some    // Los valores que son diferentes de 0 pasaran a Some(Presentes)

    }

    .map { case (keyword, lista) => (keyword, lista.size) } 

    .toList

Este codigo nos sirve para todas las columnas numericas.

A continuación el codigo referencial para las columnas de tipo texto(String):

  val directorv = data

    .map(row => row("director"))

    .groupBy {
      case "" => None  //Si existen espacios vacion en la columna ,  pasarán a None(Nulos)


      case (_) => Some  // Los valores que son diferentes de espacio vacio pasaran a Some(Presentes)

    }
    .map { case (keyword, lista) => (keyword, lista.size) }
    .toList

  println("Director: " + directorv)

Este codigo nos sirve para todas las columnas texto.

Finalmente, el codigo referencial para las columnas tipo JSON:

  val productionCountriesg = data

    .flatMap(row => row.get("production_countries"))

    .groupBy {

      case "[]" => None  //Si existen  [] en la columna ,  pasarán a None(Nulos)

      case (_) => Some   // Los valores que son diferentes de [] pasaran a Some(Presentes)

    }
    .map { case (keyword, lista) => (keyword, lista.size) }

    .toList

  println("Production Countries :" + productionCountriesg)

### Graficas(Representaciónes en diagrama de barras,histogramas,etc)

### Graficas(Columnas Numericas)

*  Budget

![budgetnys](https://user-images.githubusercontent.com/73602805/217966483-80a6c1a3-0106-4f3e-b7d5-3acc16901b48.png)


![budgetop5](https://user-images.githubusercontent.com/73602805/217966486-49a523c7-e21b-4695-9231-4a82cf974dde.png)

*  Popularity

![poputop10](https://user-images.githubusercontent.com/73602805/217966965-66e8c22d-63e2-4a4f-b5de-ec3172b3ed41.png)

*  Revenue

![revenuetnys](https://user-images.githubusercontent.com/73602805/217967144-891a03e0-51bc-4408-9923-105ed7be5211.png)


![revetop10](https://user-images.githubusercontent.com/73602805/217967148-9d521307-1146-498f-82e1-1929d216f7fb.png)

*  VoteAverage

![voteavgtop10](https://user-images.githubusercontent.com/73602805/217968411-c03a752f-1783-4767-b7c8-f76aca4c26a3.png)

* VoteCount

![votecountnys](https://user-images.githubusercontent.com/73602805/217968498-8ad5cad8-f665-4ec5-a8b9-d9e44e62f520.png)


![votecountop10](https://user-images.githubusercontent.com/73602805/217968502-d625c2d0-2795-4ca6-9688-253be14150c0.png)


### Graficas(Columnas Texto)

* Original_Languages

![originallan](https://user-images.githubusercontent.com/73602805/217968628-272d85ad-4e8f-486f-96a8-7fa69ae92358.png)

* HomePage

![homepagev](https://user-images.githubusercontent.com/73602805/217969069-4a19c24e-cf8d-455c-b37d-f713ad132c7f.png)


* Genres

![genres](https://user-images.githubusercontent.com/73602805/217969042-ec2377dc-37dd-464b-bca6-656c3e2a2b8d.png)


![Genresv](https://user-images.githubusercontent.com/73602805/217969046-362afeb1-f7ba-4be0-b91a-bc9bd2455703.png)


* Director

![directores](https://user-images.githubusercontent.com/73602805/217969099-1f0ab66c-afeb-48e6-8fcb-1830f1cad660.png)


![directorsn](https://user-images.githubusercontent.com/73602805/217969101-7a65d351-e363-4c6d-8e22-2a3bcd547a19.png)

* Keywords

![keywords](https://user-images.githubusercontent.com/73602805/217969145-5b92e8e7-4b88-451e-b2cf-872938331160.png)

![keywordsv](https://user-images.githubusercontent.com/73602805/217969149-1e3ccdea-3253-445b-a547-19a52ac5dfbb.png)

* Overview

![overviewsyn](https://user-images.githubusercontent.com/73602805/217969511-5a24caa4-01f3-4b2f-b940-eecb46d25365.png)

* Taglines

![taglinessyn](https://user-images.githubusercontent.com/73602805/217969566-d9dd2732-fc23-492f-9dec-7e52e4dfa635.png)


### Graficas(Columnas JSON)

* Production Companies

![productcom](https://user-images.githubusercontent.com/73602805/217969945-7db32d75-9599-46e6-9c5a-dd31be59eeec.png)

![proudctioncompanies](https://user-images.githubusercontent.com/73602805/217969947-89a3acf2-4d2f-480c-b0cc-6f69428731cf.png)

* Production Countries

![productcont](https://user-images.githubusercontent.com/73602805/217970012-2b2ee345-4dc0-4f5a-bec4-0cde33882e7e.png)

![proudctioncontries](https://user-images.githubusercontent.com/73602805/217970015-2042d852-1b7a-4cd4-9ef1-4ad63ae42325.png)

* Spoken Languages

![spokenlang](https://user-images.githubusercontent.com/73602805/217970090-eddf65ac-ff28-41ec-b76f-22d24a155f22.png)

![spokenlanguages](https://user-images.githubusercontent.com/73602805/217970091-b465d7c8-3603-4d07-a8b0-1a8d6dc8799b.png)



* Crew

![crewsn](https://user-images.githubusercontent.com/73602805/217970115-93a3b560-78ae-42aa-8dfe-6562224539e5.png)


![departments](https://user-images.githubusercontent.com/73602805/217970120-1b190d04-2037-4318-83be-1d41b019462e.png)


![gender](https://user-images.githubusercontent.com/73602805/217970123-47b9835d-729f-49a1-b85a-1ce48ded8465.png)


![jobs](https://user-images.githubusercontent.com/73602805/217970125-8b03d44a-24c3-4327-8f37-4a0aba93d8eb.png)


Una vez finalizado el Análisis de las columnas numericas,no numericas y columnas Json con sus respectivas graficas, se procede al siguiente apartado, la limpieza especial de las columna "Crew"
 

## **Limpieza**

### Librerias Necesarias:

* import com.github.tototoshi.csv._

* import java.io.File

* import play.api.libs.json._

* import scala.util.{Failure, Success, Try}

* import scala.util.matching.Regex

Codigo: 

![Crew Codigo Scala](https://user-images.githubusercontent.com/73602805/217971978-15044cee-38bd-4b89-bd74-bf117dd0edae.png)

EL codigo proporcionado por el docente realiza la limpieza del JSON no  valido.

1. Busqueda de patrones y remplazo mediante expresiones regulares (Se crean 3 funciones que realizan la tarea de limpieza)

2.   val crew = data

    .map(row => row("crew"))

    .map(replacePattern2)

    .map(replacePattern)

    .map(replacePattern3)

    .map(text => text.replace("'", "\""))

    .map(text => text.replace("-u0027", "'"))

    .map(text => text.replace("-u0022", "\\\""))

    .map(text => Try(Json.parse(text)))

    .filter(_.isSuccess)

Mapea y llama a las tres funciones creadas previamente y luego mediante mapeos se hace el respectivo remplazo y parseo y se filtra los elementos 
correctos

## **Trabajo con base de datos**

* Modelo Relacional:

![Modelo Moviedataset](https://user-images.githubusercontent.com/73602805/217976414-fc378b64-fe5e-433a-a9a6-6310fef94c83.png)

* Imports:
  
   *import play.api.libs.json._

   *import scalikejdbc._

   *import scalikejdbc.{AutoSession, ConnectionPool, DBSession}

   *import java.nio.charset.StandardCharsets

   *import java.nio.file.{Files, Paths, StandardOpenOption}

   *import scala.util.matching.Regex
   
Para la población de datos , se hizo de dos maneras:

* SCRIPTS

* LIBRERIA INSERT TO

1. SCRIPTS: Para la población mediante Scrips se hizo principalmente en tablas que solo conténian claves primarias, en este caso en base al modelo relacional, se pobló la tabla "director" y la tabla "Película"

A continuacion el codigo con el que se realizo la población mediante scripts:

![mediantescrip](https://user-images.githubusercontent.com/73602805/217978159-760b65d4-6a7e-4d60-a070-ebb2ac646e10.png)



Este codigo genera un archivo .sql que se carga en la base de datos mysql y hace la tarea de poblar las tablas selecionadas.
PD: Para un correcta generación de Scripts y no tener incovenientes con la población, debemos en nuestros campos String, aplicar la funcion EscapeMySql

2.LIBRERIA INSER TO: Para la población mediante libreria scalikejdbc se hizo en tablas JSON y tablas intermedias o relaciones y tablas con claves foraneas

A continuación el codigo con el que se realizo la población mediante Libreria INSERT To

![LIBRERIABASE](https://user-images.githubusercontent.com/73602805/217978314-be8e614c-ca18-4d61-9a88-e41b58fcf184.png)

Primeramente la libreria nos ayudara a conectarnos a nuestra base de datos y luego mediante las setencias vamos realizando el codigo para poblar la tabla que queramos, una vez realizado esto, ejecutamos el Main y el programa se encargara automaticamente de la población en la base de datos.



