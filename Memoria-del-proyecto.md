## Índice
1. [Introducción](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#1-introduccion)
2. [Requisitos](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#2-requisitos)   
    2.1 [Requisitos no funcionales](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#22-requisitos-no-funcionales)
3. [Sprints](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#3-sprints)    
    3.1 [Primer Sprint](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#primer-sprint)    
    3.2 [Segundo Sprint](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#segundo-sprint)    
    3.3 [Tercer Sprint](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#tercer-sprint)  
4. [Calidad del Software](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#4-Calidad)    
5. [Pruebas](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#5-pruebas)
6. [Mantenimiento](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#6-mantenimiento)
7. [Manual de usuario](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#7-manual-de-usuario)
8. [Incidencias](https://github.com/ivyncm/ProyectoISO2/wiki/Memoria-del-proyecto#7-incidencias)

## 1. Introducción.
Debido a la necesidad de llevar el control sobre el proceso de vacunación en España frente a la Covid, el Sistema Nacional de Salud del Ministerio de Sanidad se propone desarrollar un nuevo sistema de información para gestionar lo relativo a la entrega de lotes desde las farmacéuticas, distribución entre comunidades autónomas, y registro de vacunación.   
El sistema de información será empleado por dos tipos de usuarios, los trabajadores del Sistema Nacional de Salud (SNS) a nivel nacional, y los sanitarios responsables en los diferentes sistemas regionales de salud (SRS).
Se ha utilizado maven como software de gestión y construcción del proyecto, esto permitió introducir dependencias de otros módulos y componentes externos y abrió un abanico de comandos para ejecutar herramientas y compilar de forma correcta cada paso.

## 2. Requisitos.
Desde el SNS, se podrá realizar la siguiente operativa:
* Dar de alta la recepción de un nuevo lote de vacunas, para lo que se deberá conocer el número de vacunas recibidas, el tipo de vacuna (nombre y proveedor), así como la fecha de recepción. Al dar de alta el lote el sistema generará un identificador de lote único.
* Calcular el reparto de vacunas entre las diferentes comunidades autónomas dado un grupo prioritario de vacunación, que tendrá en cuenta diferentes criterios para realizar el cálculo de las diferentes entregas.
* Consultar estadísticas a nivel nacional, o de forma excepcional por cada comunidad autónoma, tanto del número total de vacunados, como del porcentaje de vacunados respecto a las vacunas entregadas.   

Desde el SRS (nivel regional), se podrá realizar la siguiente operativa:
* Dar de alta una nueva entrega de vacunas donde constará la fecha, tipo de vacuna, lote, cantidad y grupo prioritario para el que se hace la entrega.
* Registrar vacunaciones donde constará, el paciente al que se le administra, la fecha, el tipo de vacuna y el número de dosis.
* Consultar las estadísticas para su comunidad autónoma tanto del total de vacunas inoculadas, como el porcentaje sobre las dosis recibidas.

### 2.2 Requisitos no funcionales
El sistema será desarrollado en java utilizando el entorno de desarrollo Eclipse en conjunto con el servicio GitHub.   
Para la base de datos hemos hecho uso de JDLC (Java Database Connectivity).
El proyecto será desarrollado utilizando una metodología de desarrollo ágil (scrum).

## 3. Sprints.
### Primer Sprint
En el primer sprint el grupo contaba con dos miembros por lo que se añadieron dos tareas.    
Por una parte Iván se encargo de la implementación de la base de datos, mientras que Jesús comenzaba con el desarrollo del esqueleto de nuestro programa.

### Segundo Sprint
Para este sprint se incorporó un nuevo miembro por lo que cada reparto de tareas incluía un CDU más.
A Rafa se le asignó la tarea de dar de alta una nueva entrega de vacunas.
La tarea de dar de alta un nuevo lote se le encomendó a Jesús. Tanto este CDU como el que realizó Rafa forman parte de la pantalla Nacional.
Por su lado Iván se encargó del registro de vacunaciones de la pantalla regional.
![Sprint 2](https://github.com/ivyncm/ProyectoISO2/blob/9e396733d9b85a1378bb603807ccbea183202630/images/sprint2.png)
### Tercer Sprint
Rafa se encargó de la implementación en la pantalla nacional de un sistema para calcular el reparto de los lotes en las distintas regiones.
La consulta de estadísticas fue realizada en conjunto por Iván y Jesús, posteriormente Iván se encargo de su implementación desde la pantalla nacional y Jesús desde la regional con sus consiguientes limitaciones.  
![Sprint 3](https://github.com/ivyncm/ProyectoISO2/blob/9e396733d9b85a1378bb603807ccbea183202630/images/Sprint3.png)

## 4. Calidad.
Para medir la calidad del software utilizamos la herramienta de sonarcloud. La primera vez que hicimos un análisis a nuestro proyecto, nos dio una seria de valores que tendríamos que mejorar para hacer las cosas mejor.
Estos fueron los resultados del primer análisis.
![Calidad1](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/PrimerAnalisis.jpeg)

Se trabajó en lo primero de todo en eliminar los _bugs_ que es lo principal, una vez se tenía esa tarea, se siguió con el _security hostpot_, que se trataba de un fallo con la función random.
Una vez realizadas esas dos tareas, se procedió a crear una clase auxiliar y así eliminar toda la duplicación, ya que venía especialmente de métodos repetidos en diferentes clases. Por último al hacer las otras labores, el _code smell_ se redujo un poco, por lo que se trató de reducir lo máximo posible. En esta tarea se unieron entre los tres integrantes.
Así quedó el código antes de realizar las pruebas.
![Calidad2](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/AntesTestAnalisis.jpeg)

Atendiendo a las indicaciones de la herramienta y revisando el código, se llegó a una duplicación de código nula. El _code smell_, en cambio se consiguió que fuera en tendencia bajista. Se tenían 13 bugs que se consiguieron reducir, la mayoría venían de la parte de persistencia, por lo que estaban focalizados y se solventaron con ligereza.

## 5. Pruebas.
El objetivo de las pruebas es encontrar fallos antes del paso a producción, eso se hizo. Probamos todas las combinaciones válidas e inválidas y todos los puntos de entrada de ejecución.
Se realizaron pruebas unitarias en el código, ayudándonos de la herramienta _surefire_, se sacaron informes con la herramienta _jacoco_ y se comprobó la cobertura con la ayuda de _sonarcloud_.
Tras realizar los _test_ y conseguir la cobertura que se deseaba se procedió a analizar el codigo con _sonarcloud_. Salieron diferentes _bugs_, _code smell_ y duplicaciones dicionales, tras realizar tareas de mantenimiento se consiguió esta estadística.
Se consiguió pasar todos los parámetros de calidad, ya que es un principal objetivo estratégico para las organizaciones. 
![Pruebas](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/analisisFinal.png)

Además se realizaron las pruebas de algunos métodos forma teórica. Principalmente son métodos de clases controladoras.
![Pruebas1](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/testAltaEntregaVacunas.png)
![Pruebas2](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/testAltaNuevoLote.png)
![Pruebas3](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/testCalcularEntregasRegion.png)
![Pruebas4](https://github.com/ivyncm/ProyectoISO2/blob/recursos/Images/testRegistrarVacunacion.png)

## 6. Mantenimiento.
Se realizó mantenimiento correctivo a la hora de controlar lo del dni, en la primera versión se podía una cadena cualquiera en el campo dni, con la corrección realizada se controló que tuviera el formato español.
En relación al mantenimiento adaptativo, que trata de adaptar cambios al entorno, corregimos la versión de _jacoco_ ya que con la versión de java que se usaba era incompatible. Hablando sobre el mantenimiento preventivo también se trabajó en ello, de manera que la duplicación prácticamente venia de métodos repetidos en varias clases, por lo que se creó una clase Auxiliar y se encapsularon todos ahí. También todo lo tratado en calidad se podría introducir como mantenimiento preventivo.

## 7. Manual de usuario.
Para ejecutar la pantalla nacional, se ejecuta a través de pantallaGestionSistemaSaludNacional.java. Si se quisieran revisar las estadísticas nacionales se puede acceder desde esta pantalla
Para ejecutar la pantalla regional, se ejecuta a través de pantallaGestionSistemaRegionalSalud.java. Si se quisieran revisar las estadísticas regionales, se puede acceder desde esta pantalla, se elige región al iniciar la pantalla y muestra sus estadísticas.
Ambas pantallas constan de un menú que funciona mediante la introducción de números.  

## 8. Incidencias.
A la hora de hacer _check out_ y trasladar el código del repositorio remoto al repositorio local, nos encontramos con que el JRE no era el mismo en todos nuestros entornos, eso nos hizo perder tiempo en encontrar el problema. Llegamos a un acuerdo y nos instalamos la versión 11, cada vez que queríamos ejecutar el programa teníamos que confirmar que estuviera esa versión.
También tuvimos problemas con una de las clases, concretamente vacunación.java, no revisamos bien cuando creamos el esqueleto con la ayuda de _visual paradigm_ y en los primeros pasos del proyecto y la utilización de Github para compartir el código dio bastantes problemas.
También en la segunda parte de las prácticas se tuvieron bastantes problemas con la herramienta _jacoco_, la versión de java y la de _jacoco_ no eran compatibles, además cuando arreglamos ese problema, surgió otro. Esta vez fue que nos sobraban líneas en el pom.
