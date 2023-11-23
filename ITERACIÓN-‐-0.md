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
|      1      |         Rº1         |   It nºx    |     1     |
|      2      |         Rº2         |   It nºx    |     3     |
|      3      |         Rº3         |   It nºx    |     5     |
|      4      |         Rº4         |   It nºx    |     8     |
|      5      |         Rº5         |   It nºx    |     7     |
|      6      |         Rº6         |   It nºx    |     4     |
|      7      |         Rº7         |   It nºx    |     9     | 
|      8      |         Rº8         |   It nºx    |     2     |
|      9      |         Rº9         |   It nºx    |     6     |

# Estimación de tiempo 
[ISS.0.3](https://github.com/JoseFco05/ISOII-BC.05/issues/3)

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

La planificación del trabajo con todas sus iteraciones sería el siguiente:
![Noviembre](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/1f87109c-a552-4040-9f6e-0897bcd192da)
![Diciembre](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/6ea08368-c448-4e26-90f2-4059172bd5b3)

