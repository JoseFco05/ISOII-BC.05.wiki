# ITERACIÓN 2 ![Version](https://img.shields.io/badge/%20VERSION_1.0-blue)
En esta segunda iteración se va a desarrollar el CDU.2. Registrar la asistencia de un miembro de la comunidad a un evento.

## Requisitos ![Version](https://img.shields.io/badge/%20IT_02-green)
`Marcos Isabel` `Alejandro Gutierrez`
[ISS.2.1](https://github.com/JoseFco05/ISOII-BC.05/issues/11)

Para la realización de la iteración 2, hemos capturado los siguientes requisitos:

1. Registro de asignaturas
2. Registro de usuarios (Profesores y alumnos)
3. Asignación de profesores a cursos.
4. Asignación de alumnos a cursos.
5. Visualización de asignaciones.
6. Modificación de asignaciones.

## Análisis ![Version](https://img.shields.io/badge/%20IT_02-green)
`Marcos Isabel` `Alejandro Gutierrez`
[ISS.2.2](https://github.com/JoseFco05/ISOII-BC.05/issues/12)

Para la fase de análisis de este caso de uso, hemos contemplado las siguientes clases y usuarios:

* Administrador_Académico (usuario)
* IU_GestorAsignaciones (Clase de tipo interfaz)
* Gestionar_Asignaciones (Clase de tipo control)
* Registrar_Usuario (Clase de tipo control)
* Registrar_Curso (Clase de tipo control)
* Curso (Clase de tipo entidad)
* Usuario (Clase de tipo entidad)

En este caso, la clase IU_GestorAsignaciones sería la clase que trataría el apartado de la interfaz de usuario. La clase Registrar_Usuario y Registrar_Curso son las encargadas de añadir a un curso determinado el usuario que lo desee, mientras que 
Gestionar_Asignaciones se encarga de gestionar los usuarios que se asignan a los cursos.

Diagrama de análisis:
![image](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/f6cc5a0f-4e07-4d47-b5ad-6f59ed7fa02f)


## Diseño ![Version](https://img.shields.io/badge/%20IT_02-green)
`Alejandro Galán` `Jesús García-Peñuela`
[ISS.2.3](https://github.com/JoseFco05/ISOII-BC.05/issues/13)

Creamos un diagrama de clase, apoyándonos en el programa Visual Paradigm para su representación. Atributos, métodos y relaciones también definidos.

![Diagrama (IT2)](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/02a8deba-1230-4f8b-b051-a446fc70db72)


## Implementación ![Version](https://img.shields.io/badge/%20IT_02-green)
`Alejandro Galán` `Jesús García-Peñuela`
[ISS.2.4](https://github.com/JoseFco05/ISOII-BC.05/issues/14)

Se ha implementado en el branch It2-Desarrollo la implementación de Maven de esta iteración con las clases de Java que se han mencionado en esta iteración.

Para ver el código de la implementación hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It2-Desarrollo/LAB/It2/src/main).

## Pruebas ![Version](https://img.shields.io/badge/%20IT_02-green)
`José Francisco Gómez-Calcerrada` `Miguel Gómez`
[ISS.2.5](https://github.com/JoseFco05/ISOII-BC.05/issues/15)

Tras realizar la implementación, se ha proseguido testeando cada una de las clases implementadas con la herramienta de JUnit en eclipse y con diversos casos de prueba con los que corrigiendo todos los fallos encontrados se ha obtenido una cobertura del 100%.

Para ver las clases de prueba hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It2-Desarrollo/LAB/it2/test/src/java).

## Entrega de la iteración
La iteración ha sido finalizada el día 17 de noviembre de 2023 satisfactoriamente. Se cierra la milestone [MS.2.0](https://github.com/JoseFco05/ISOII-BC.05/milestone/3).
