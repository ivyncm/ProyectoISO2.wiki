## Índice
1. [Introducción](https://github.com/ivyncm/ProyectoISO2/wiki/Home/_edit#introducción)
2. [Requisitos](https://github.com/ivyncm/ProyectoISO2/wiki/Home/_edit#requisitos)   
    2.1 [Requisitos no funcionales](https://github.com/ivyncm/ProyectoISO2/wiki/Home/_edit#requisitos-no-funcionales)

## Introducción
Debido a la necesidad de llevar el control sobre el proceso de vacunación en España frente a la Covid, el Sistema Nacional de Salud del Ministerio de Sanidad se propone desarrollar un nuevo sistema de información para gestionar lo relativo a la entrega de lotes desde las farmacéuticas, distribución entre comunidades autónomas, y registro de vacunación.   
El sistema de información será empleado por dos tipos de usuarios, los trabajadores del Sistema Nacional de Salud (SNS) a nivel nacional, y los sanitarios responsables en los diferentes sistemas regionales de salud (SRS).

## Requisitos
Desde el SNS, se podrá realizar la siguiente operativa:
* Dar de alta la recepción de un nuevo lote de vacunas, para lo que se deberá conocer el número de vacunas recibidas, el tipo de vacuna (nombre y proveedor), así como la fecha de recepción. Al dar de alta el lote el sistema generará un identificador de lote único.
* Calcular el reparto de vacunas entre las diferentes comunidades autónomas dado un grupo prioritario de vacunación, que tendrá en cuenta diferentes criterios para realizar el cálculo de las diferentes entregas.
* Consultar estadísticas a nivel nacional, o de forma excepcional por cada comunidad autónoma, tanto del número total de vacunados, como del porcentaje de vacunados respecto a las vacunas entregadas.   

Desde el SRS (nivel regional), se podrá realizar la siguiente operativa:
* Dar de alta una nueva entrega de vacunas donde constará la fecha, tipo de vacuna, lote, cantidad y grupo prioritario para el que se hace la entrega.
* Registrar vacunaciones donde constará, el paciente al que se le administra, la fecha, el tipo de vacuna y el número de dosis.
* Consultar las estadísticas para su comunidad autónoma tanto del total de vacunas inoculadas, como el porcentaje sobre las dosis recibidas.

## Requisitos no funcionales
El sistema será desarrollado en java utilizando el entorno de desarrollo Eclipse.   
Para la base de datos hemos hecho uso de JDLC (Java Database Connectivity).
El proyecto será desarrollado utilizando una metodología de desarrollo ágil (scrum)


