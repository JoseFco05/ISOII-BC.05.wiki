Para el desarrollo de este proyecto propuesto, vamos a utilizar una metodología de trabajo como es _PUD_(Proceso Unificado de Desarrollo). Por tanto, debemos seguir su esquema para abordar nuestra planificación.

# Captura de Requisitos Funcionales
[ISS.0.1](https://github.com/JoseFco05/ISOII-BC.05/issues/1)

Organizador de eventos docentes:

* CDU.1. Gestionar información sobre eventos (añadir, editar, borrar y mostrar información).
* CDU.2. Registrar la asistencia de un miembro de la comunidad a un evento (online y presencial, dando la posibilidad de geolocalizar, generar QR, bluetooth)
* CDU.3. Generar documento de asistencia con firma digital del docente.
* CDU.4. Generar y mandar encuestas de calidad sobre el evento.
* CDU.5. Gestionar información de los eventos y de los alumnos (hay 6 opciones).

Requisitos necesarios para los asistentes a un evento:

* CDU.6. Planificar la asistencia y el acceso a un evento (o varios).
* CDU.7. Valorar un evento, si se ha habilitado.

Requisitos necesarios para los gestores de eventos docentes:

* CDU.8. Poder asignar los alumnos y profesores a un determinado curso/asignatura.
* CDU.9. Poder generar informes (de actividad organizativa, de actividad asistencial o de eventos).

# Casos de Uso
Vemos que nuestro problema se basa en un programa cliente-servidor, por tanto haremos 3 aplicaciones, una para los alumnos, otra para los organizadores de eventos docentes y otra para los gestores de estos eventos.

En el siguiente apartado trataremos la prioridad que deben de tener estos requisitos, lo ordenaremos de tal forma que los primeros sean los más complejos o tengan funcionalidades de las que otros requisitos dependan.

# Prioridad de Implementación
[ISS.0.2](https://github.com/JoseFco05/ISOII-BC.05/issues/2)

Vamos a enumerar los distintos requisitos funcionales y de más prioritarios a menos, de tal forma que el primer requisito será lo primero que se aborde en el desarrollo:

RF.1.Gestionar información sobre eventos (añadir, editar, borrar y mostrar información). Sin este requisito, no se podría crear ningún evento, lo que lo hace esencial para la funcionalidad básica de la aplicación.

RF.8.Poder asignar los alumnos y profesores a un determinado curso/asignatura. Es crucial para poder relacionar la asistencia y otros datos con cursos y profesores específicos, es decir, todo el tema de gestión de datos.

RF.2.Registrar la asistencia de un miembro de la comunidad a un evento (online y presencial). Este es el núcleo del registro de asistencia por parte de los alumnos.

RF.6.Planificar la asistencia y el acceso a un evento (o varios). Facilita a los asistentes la organización y asegura que estén informados sobre el evento.

RF.3.Generar documento de asistencia con firma digital del docente. Aporta validez y autenticidad al registro de asistencia, generación de documentos formato PDF.

RF.9.Poder generar informes (de actividad organizativa, de actividad asistencial o de eventos). Esencial para los gestores para entender y analizar la participación y asistencia.

RF.5.Gestionar información de los eventos y de los alumnos (hay 6 opciones). Aumenta la capacidad de administración y organización

RF.4.Generar y mandar encuestas de calidad sobre el evento. Esto ayudará a mejorar la calidad de los eventos futuros.

RF.7.Valorar un evento, si se ha habilitado. Permite a los asistentes dar su opinión sobre el evento, lo que puede ser útil para los organizadores.

La prioridad puede variar según el proyecto se desarrolle y las anteriores funcionalidades vayan cobrando vida.

| Caso de Uso | Requisito Funcional |  Iteración  | Prioridad |
|:-----------:|:-------------------:|:-----------:|:---------:|
|      1      |        RF.1         |     IT.1    |     1     |
|      2      |        RF.2         |     IT.3    |     3     |
|      3      |        RF.3         |     IT.3    |     3     |
|      4      |        RF.4         |     IT.5    |     5     |
|      5      |        RF.5         |     IT.4    |     4     |
|      6      |        RF.6         |     IT.3    |     3     |
|      7      |        RF.7         |     IT.5    |     5     | 
|      8      |        RF.8         |     IT.2    |     2     |
|      9      |        RF.9         |     IT.4    |     4     |

# Estimación de tiempo 
[ISS.0.3](https://github.com/JoseFco05/ISOII-BC.05/issues/3)

| Caso de Uso | Requisito Funcional | Requisitos | Análisis | Diseño | Implementación | Pruebas |
|:-----------:|:-------------------:|:----------:|:--------:|:------:|:--------------:|:-------:|
|      1      |        RF.1         |      3     |     5    |   10   |       23       |    4    |
|      2      |        RF.2         |      3     |     9    |   12   |       22       |    20   |
|      3      |        RF.3         |      2     |     7    |   10   |       18       |    8    |     
|      4      |        RF.4         |      2     |     6    |   8    |       15       |    9    |
|      5      |        RF.5         |      4     |     10   |   22   |       35       |    10   |
|      6      |        RF.6         |      3     |     8    |   13   |       21       |    15   |
|      7      |        RF.7         |      2     |     5    |   6    |       11       |    12   |
|      8      |        RF.8         |      4     |     4    |   12   |       26       |    4    |
|      9      |        RF.9         |      3     |     10   |   20   |       33       |    9    |

# Diagramas de Casos de Uso
[ISS.0.4](https://github.com/JoseFco05/ISOII-BC.05/issues/4)

## Software Alumno
![Captura1](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/86ea8550-2154-49c1-bbc5-d1a73fae3e31)

## Software Gestor de Eventos
![Captura2](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/4673f1a7-a600-41e9-b738-4b7666dbc83f)

## Software Organizador de Eventos
![Captura3](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/902d1b30-e79b-41fe-bd03-cb48439ad7a3)

## Sistema "Asistencia"
![Captura4](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/8ff4d487-be37-48cf-bc73-ff3b46a09cbf)

# Planificación realizada
[ISS.0.5](https://github.com/JoseFco05/ISOII-BC.05/issues/5)

## Versión 1.0
La primera versión de la planificación del trabajo con todas sus iteraciones sería el siguiente:
![Noviembre](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/1f87109c-a552-4040-9f6e-0897bcd192da)
![Diciembre](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/6ea08368-c448-4e26-90f2-4059172bd5b3)

La tabla con los costes y más detalles está en el apartado de código de la iteración 0. También se puede acceder a ella clickando en este [este](https://github.com/JoseFco05/ISOII-BC.05/tree/It0-Desarrollo) enlace.

## Versión 2.0
En esta segunda versión de la planificación, podemos ver el caso Problemas de Planificación. Este retraso se debe a que tuvimos que destinar algo de tiempo para errores que habíamos cometido y la revisión de cada una de las iteraciones hechas hasta ese momento. A continuación, mostramos la planificación actualizada:
![Noviembre 2 0](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/5072fdee-0de9-4ab5-9989-cef0c14a5942)
![Diciembre 2 0](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/1461025b-f027-40cc-96c5-64835053297c)

También, en esta nueva planificación se puede ver que por cada iteración vamos a realizar distintos casos de uso. Por ejemplo, en la iteración 3 se llevaran a cabo los casos de uso 2, 3 y 6, en la iteración 4 los casos de uso 5 y 9, y por último, en la iteración 5 se realizarán los casos de uso 4 y 7.

## Versión 3.0
Se ha hecho una tercera versión de la planificación en la que se ha ampliado unos días la fecha del release y entrega del proyecto debido a que nuestro cliente nos ha pedido realizar varios casos de prueba detallados. Además se han detallado de manera correcta los días en los que se han finalizado las iteraciones 4 y 5 teniendo en cuenta varios días festivos que no habíamos tenido en consideración en las anteriores planificaciones.

![Noviembre 3 0](https://github.com/JoseFco05/ISOII-BC.05/assets/91663380/ca904d38-8a28-4236-adfa-53a3b0b31735)
![Diciembre 3 0](https://github.com/JoseFco05/ISOII-BC.05/assets/91663380/25c62ec7-eb16-40b7-8273-a962e1fbee66)
