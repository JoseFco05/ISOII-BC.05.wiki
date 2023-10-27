Para el desarrollo de este proyecto propuesto, vamos a utilizar una metodología de trabajo como es _PUD_(Proceso Unificado de Desarrollo). Por tanto, debemos seguir su esquema para abordar nuestra planificación.

# Captura de Requisitos Funcionales
Organizador de eventos docentes:

1. Gestionar información sobre eventos (añadir, editar, borrar y mostrar información).
1. Registrar la asistencia de un miembro de la comunidad a un evento (online y presencial, dando la posibilidad de geolocalizar, generar QR, bluetooth)
1. Generar documento de asistencia con firma digital del docente.
1. Generar y mandar encuestas de calidad sobre el evento.
1. Gestionar información de los eventos y de los alumnos (hay 6 opciones).

Requisitos necesarios para los asistentes a un evento:

5. Planificar la asistencia y el acceso a un evento (o varios).
6. Valorar un evento, si se ha habilitado.

Requisitos necesarios para los gestores de eventos docentes:

7. Poder asignar los alumnos y profesores a un determinado curso/asignatura.
8. Poder generar informes (de actividad organizativa, de actividad asistencial o de eventos).

# Casos de Uso
Vemos que nuestro problema se basa en un programa cliente-servidor, por tanto haremos 3 aplicaciones, una para los alumnos, otra para los organizadores de eventos docentes y otra para los gestores de estos eventos.

En el siguiente apartado trataremos la prioridad que deben de tener estos requisitos, lo ordenaremos de tal forma que los primeros sean los más complejos o tengan funcionalidades de las que otros requisitos dependan.

# Prioridad de Implementación
Vamos a enumerar los distintos requisitos funcionales y de más prioritarios a menos, de tal forma que el primer requisito será lo primero que se aborde en el desarrollo:

1. Gestionar información sobre eventos (añadir, editar, borrar y mostrar información).

7. Poder asignar los alumnos y profesores a un determinado curso/asignatura.

5. Planificar la asistencia y el acceso a un evento (o varios).

2. Registrar la asistencia de un miembro de la comunidad a un evento.

3. Generar documento de asistencia con firma digital del docente.
