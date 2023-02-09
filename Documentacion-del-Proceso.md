## **Descripción de los Datos**
La descripción de los datos que formaron parte del proceso para la realizacion del proyecto se pueden visualizar en la pagina que le antecede a esta, puede ver el analisis de cada tipo de dato(columnas) , como su nombre,tipo,proposito y observaciones.
## **Lectura del CSV**

Primeramente para  la obtención del archivo moviedataset.csv para su lectura, fue mediante las siguientes asignaturas:
1. Asignatura Programación Funcional y Reactiva: Taller Grupal Semana 10 2Bimestre (GitHub)
2. Practicum 1.1: Anuncio del Docente por la plataforma EVA

Para su respectiva lectura, se requerió crear un Proyecto SBT del lenguaje de programación Scala en los entornos de desarrollo Intellijidea o GitPud.
En nuestro proyecto SBT, nos ubicamos en "build.sbt" y agregamos las siguiente dependencia: 

### "libraryDependencies += "com.github.tototoshi" %% "scala-csv" % "1.3.10"" 

con la finalidad de poder acceder a sus metodos y clases que nos permitirá hacer la respectiva Lectura del dataset.
Luego creamos una clase de tipo Object con el nombre "Main" la cual heredera la clase App.

Añadimos los siguientes imports en nuestro Main:
### import com.github.tototoshi.csv._
### import java.io.File

La siguiente sentencia va al inicio de nuestro programa, esta sentencia permite la lectura del archivo CSV

val reader = CSVReader.open(new File("<ruta_a>/movie_dataset.csv"))
val data = reader.allWithHeaders()
reader.close()

PD:

"val reader = CSVReader.open(new File("<ruta_a>/movie_dataset.csv"))" : Se debe colocar la ruta especifica en donde se ubica nuestro archivo CSV

Ya realizada la lecutura del CSV, estamos listos para el siguiente apartado, el analisis exploratorio de los datos

## **Analisis Exploratorio**