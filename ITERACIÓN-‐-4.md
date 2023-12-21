# ITERACIÓN 4 ![Version](https://img.shields.io/badge/%20VERSION_1.0-blue)
Para esta iteración se van a desarrollar dos casos de uso de manera simultanea, los cuales son CDU.5 y CDU.69.

CDU.5.Gestionar información de los eventos y de los alumnos (hay 6 opciones). Aumenta la capacidad de administración y organización

CDU.9.Poder generar informes (de actividad organizativa, de actividad asistencial o de eventos). Esencial para los gestores para entender y analizar la participación y asistencia.

## Requisitos ![Version](https://img.shields.io/badge/%20IT_04-green)
`Alejandro Galán` `Alejandro Gutierrez`
[ISS.4.1](https://github.com/JoseFco05/ISOII-BC.05/issues/21)

Para la realización de de la iteración 4 hemos sometido a estos casos de uso a un proceso de captura de requisitos, obteniendo los siguientes requisitos:

### CDU Nº5:
1. Crear listados de los alumnos que han asistido a un determinado evento.
2. Crear listados de todos los eventos a los que ha asistido un determinado alumno.
3. Crear listado de todos los eventos que ha organizado el profesor
4. Consultar la media de asistentes a un determinado evento
5. Consultar la falta de asistencias de un determinado alumno a los diferentes tipos de eventos.
6. Consultar el grado de satisfacción de los asistentes con un determinado evento. 

### CDU Nº9:
7. Generar Informes de Actividad Organizativa
8. Generar Informes de Actividad Asistencial
9. Generar Informes de Eventos
10. Personalización de Informes

## Análisis ![Version](https://img.shields.io/badge/%20IT_04-green)
`Jose Francisco Gómez-Calcerrada` `Jesús García-Peñuela`
[ISS.4.2](https://github.com/JoseFco05/ISOII-BC.05/issues/22)

Ahora vamos a identificar los diferentes tipos de usuarios que van a tomar parte en estos casos de uso y sus clases:

* Alumno(usuario)
* Gestor_Info_Evento(Clase de tipo control)
* Eventos(Clase de tipo entidad)
* IU_Alumno(Clase de tipo interfaz)
* Gen_Informes(Clase de tipo control)

La clase de IU_Alumno sería la clase que trataría el apartado de la interfaz de usuario. La clase de Gestior_Info_Evento engloba todos los requisitos nombrados para crear los listados y consultas de la información de asistencia o satisfacción. La clase Gen_Informes se encargará de gestionar los informes del evento y de las actividades.

![image](https://github.com/JoseFco05/ISOII-BC.05/assets/146329767/118571ec-4cb0-49f7-8f43-67d40ce3ce5a)


# Diseño ![Version](https://img.shields.io/badge/%20IT_04-green)
`Marcos Isabel` `Miguel Gómez`
[ISS.4.3](https://github.com/JoseFco05/ISOII-BC.05/issues/23)

Creamos un diagrama de clase, apoyándonos en el programa Visual Paradigm para su representación. Atributos, métodos y relaciones también definidos.

![image](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/77a89295-401f-4eef-93c6-1a85cfee2dde)




## Implementación ![Version](https://img.shields.io/badge/%20IT_04-green)
`Jose Francisco Gómez-Calcerrada` `Jesús García-Peñuela`
[ISS.4.4](https://github.com/JoseFco05/ISOII-BC.05/issues/24)

Se ha implementado en el branch It4-Desarrollo la implementación de Maven de esta iteración con las clases de Java que se han mencionado en esta Iteración. Para ver el código de la implementación hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It4-Desarrollo/LAB/It4/src/main).

## Pruebas ![Version](https://img.shields.io/badge/%20IT_04-green)
`Marcos Isabel` `Miguel Gómez`
[ISS.4.5](https://github.com/JoseFco05/ISOII-BC.05/issues/25)

Una vez completada toda la implementación de esta iteración, se ha proseguido con las pruebas de cada una de las clases con ayuda de nuevo de la herramienta de JUnit ya utilizada en las iteraciones anteriores, y haciendo uso de diversos casos de prueba con los que corrigiendo todos los fallos encontrados se ha obtenido una cobertura del 100%.

Para ver las clases de prueba hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It4-Desarrollo/LAB/it4/src/test/java).

## Entrega de la iteración
La iteración ha sido finalizada el día 14 de diciembre de 2023 satisfactoriamente. Esta iteración ha sido terminada más tarde de lo debido por los problemas originados en la iteración 3.
Se cierra la milestone [MS.4.0](https://github.com/JoseFco05/ISOII-BC.05/milestone/5).
