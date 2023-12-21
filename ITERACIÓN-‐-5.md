# ITERACIÓN 5 ![Version](https://img.shields.io/badge/%20VERSION_1.0-blue)
Para esta iteración se van a desarrollar tres casos de uso de manera simultanea, los cuales son CDU.2, CDU.3 y CDU.6.

CDU.2.Registrar la asistencia de un miembro de la comunidad a un evento (online y presencial). Este es el núcleo del registro de asistencia por parte de los alumnos.

CDU.6.Planificar la asistencia y el acceso a un evento (o varios). Facilita a los asistentes la organización y asegura que estén informados sobre el evento.

CDU.3.Generar documento de asistencia con firma digital del docente. Aporta validez y autenticidad al registro de asistencia, generación de documentos formato PDF.

## Requisitos ![Version](https://img.shields.io/badge/%20IT_05-green)
`Marcos Isabel` `Alejandro Galán`
[ISS.5.1](https://github.com/JoseFco05/ISOII-BC.05/issues/27)

Para la realización de la iteración 5 se desarrollarán dos casos de uso de manera simultánea, los cuales son CDU.4 y CDU.7. Estos se enfocan en la gestión y valoración de las encuestas de calidad sobre el evento y la posibilidad de valorar el evento por parte de los asistentes si se ha habilitado, respectivamente.

### CDU Nº4: Generar y Enviar Encuestas de Calidad sobre el Evento
1. Diseño de Encuestas:
	Identificación de Encuestas: El sistema debe proporcionar una identificación única para cada encuesta creada.
	Creación de Encuestas: Permitir a los organizadores diseñar encuestas con preguntas personalizables y tipos de respuesta variados.
2. Distribución de Encuestas: 
	Envío de Encuestas: Facilitar a los organizadores el envío de encuestas a los asistentes del evento, con opciones de envío inmediato o programado.
3. Análisis de Respuestas: 
	Recolección de Respuestas: Recopilar las respuestas de las encuestas de forma automática.
	Herramientas de Análisis: Proveer funcionalidades para el análisis estadístico de las respuestas.

### CDU Nº7:
1. Interfaz de Valoración: 
	Acceso a Valoración: El sistema debe mostrar una interfaz para que los asistentes puedan valorar el evento.
	Proceso de Valoración: Permitir a los asistentes emitir una valoración y comentarios.
2. Gestión de Valoraciones:
	Habilitación de Valoraciones: Los organizadores deben poder habilitar o deshabilitar la función de valoración para cada evento.
	Almacenamiento de Valoraciones: Almacenar las valoraciones de forma segura y asociada al evento correspondiente.

## Análisis ![Version](https://img.shields.io/badge/%20IT_05-green)
`Jesús García-Peñuela` `Alejandro Gutiérrez`
[ISS.5.2](https://github.com/JoseFco05/ISOII-BC.05/issues/28)

En esta fase de análisis, identificaremos los distintos tipos de usuarios y clases que serán parte de los casos de uso 4 y 7. Estos son esenciales para la generación y envío de encuestas de calidad del evento (RF4) y para permitir la valoración del evento (RF7).

	* Encuestado (usuario): Representa a los asistentes del evento que responderán a las encuestas generadas.
	* Organizador (usuario): Es el usuario que diseña la encuesta y habilita la valoración del evento.
	* Gestor_Encuestas (Clase de tipo control): Se encarga de la lógica detrás de la creación, distribución y análisis de las encuestas.
	* IU_Encuestado (Clase de tipo interfaz): La interfaz a través de la cual los asistentes interactúan con las encuestas.
	* Encuesta (Clase de tipo entidad): Representa la estructura de la encuesta, incluyendo preguntas y opciones de respuesta.
	* Gestor_Valoraciones (Clase de tipo control): Administra la habilitación de la función de valoración y el almacenamiento de las mismas.
	* IU_Valoración (Clase de tipo interfaz): La interfaz que permite a los asistentes valorar un evento.
	* Valoración (Clase de tipo entidad): Representa la valoración que tiene un determinado evento.

La clase Gestor_Encuestas gestionará todo el ciclo de vida de la encuesta, desde su creación hasta la recopilación de respuestas y su posterior análisis. Por otro lado, la clase Gestor_Valoraciones se ocupará de la activación de la valoración de eventos y de la recopilación de los datos de valoración para su análisis y reporte.

En el diagrama de clases asociado, se representarán las relaciones entre estas clases y los usuarios, mostrando cómo interactúan entre sí para cumplir con los requisitos funcionales de la Iteración 5.






![AnálisisIt5](https://github.com/JoseFco05/ISOII-BC.05/assets/91744045/c84443e8-349c-4bfb-9476-cc83edff3e19)








# Diseño ![Version](https://img.shields.io/badge/%20IT_05-green)
`Marcos Isabel` `Alejandro Galán`
[ISS.5.3](https://github.com/JoseFco05/ISOII-BC.05/issues/29)

El diagrama de clase representa las cinco clases creadas con sus atributos, métodos y relaciones para una buena implementación de los casos de uso requeridos anteriormente.


![DiseñoIt5](https://github.com/JoseFco05/ISOII-BC.05/assets/91744045/6e7fbd09-4094-4b0b-b6a3-baa58a58c9f7)



## Implementación ![Version](https://img.shields.io/badge/%20IT_05-green)
`Jose Francisco Gómez-Calcerrada` `Miguel Gómez`
[ISS.5.4](https://github.com/JoseFco05/ISOII-BC.05/issues/30)

Se ha implementado en el branch It5-Desarrollo la implementación de Maven de esta iteración con las clases de Java que se han mencionado en esta Iteración. Para ver el código de la implementación hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It5-Desarrollo/LAB/It5/src/main).

## Pruebas ![Version](https://img.shields.io/badge/%20IT_05-green)
`Jesús García-Peñuela` `Alejandro Gutiérrez`
[ISS.5.5](https://github.com/JoseFco05/ISOII-BC.05/issues/31)

Una vez completada toda la implementación de esta iteración, se ha proseguido con las pruebas de cada una de las clases con ayuda de nuevo de la herramienta de JUnit ya utilizada en las iteraciones anteriores, y haciendo uso de diversos casos de prueba con los que corrigiendo todos los fallos encontrados se ha obtenido una cobertura del 100%.

Para ver las clases de prueba hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It5-Desarrollo/LAB/it5/src/test/java).

## Entrega de la iteración
La iteración ha sido finalizada el día 18 de diciembre de 2023 satisfactoriamente. Esta iteración ha sido terminada más tarde de lo debido por los problemas originados en la iteración 3.
Se cierra la milestone [MS.5.0](https://github.com/JoseFco05/ISOII-BC.05/milestone/6).