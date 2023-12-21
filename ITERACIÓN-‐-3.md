# ITERACIÓN 3 ![Version](https://img.shields.io/badge/%20VERSION_1.0-blue)
Para esta iteración se van a desarrollar tres casos de uso de manera simultanea, los cuales son CDU.2, CDU.3 y CDU.6.

CDU.2.Registrar la asistencia de un miembro de la comunidad a un evento (online y presencial). Este es el núcleo del registro de asistencia por parte de los alumnos.

CDU.6.Planificar la asistencia y el acceso a un evento (o varios). Facilita a los asistentes la organización y asegura que estén informados sobre el evento.

CDU.3.Generar documento de asistencia con firma digital del docente. Aporta validez y autenticidad al registro de asistencia, generación de documentos formato PDF.

## Requisitos ![Version](https://img.shields.io/badge/%20IT_03-green)
`Alejandro Galán` `Jesús García-Peñuela`
[ISS.3.1](https://github.com/JoseFco05/ISOII-BC.05/issues/16)

Para la realización de de la iteración 3 hemos sometido a estos casos de uso a un proceso de captura de requisitos, obteniendo los siguientes requisitos:

### CDU Nº2:
1. Identificación de Usuarios: El sistema debe poder identificar y autenticar a los miembros.
2. Registro de Asistencia: Habilitar una función para que los usuarios puedan marcar su asistencia a un evento específico.
3. Reporte de Asistencia: Generar reportes de asistencia para los organizadores del evento.

### CDU Nº3:
4. Visualización de Eventos: Mostrar una lista de eventos próximos disponibles para asistir.
5. Información del Evento: Proveer detalles completos del evento, incluyendo fecha, hora, ubicación (física o enlace en línea), etc.

### CDU Nº6:
6. Generación de Documentos: Crear documentos de asistencia (en formato PDF) para cada evento.
7. Firma Digital: Integrar una función para que los docentes puedan firmar digitalmente los documentos de asistencia.
8. Almacenamiento de Documentos: Facilitar el envío o la descarga de documentos de asistencia por parte de los alumnos.


## Análisis ![Version](https://img.shields.io/badge/%20IT_03-green)
`Marcos Isabel` `Alejandro Gutierrez`
[ISS.3.2](https://github.com/JoseFco05/ISOII-BC.05/issues/17)

Ahora vamos a identificar los diferentes tipos de usuarios que van a tomar parte en estos casos de uso y sus clases:

* Alumno(usuario)
* Gestor_Asistencia(Clase de tipo control)
* Eventos(Clase de tipo entidad)
* IU_Alumno(Clase de tipo interfaz)
* Aut_Firma(Clase de tipo control)

La clase de IU_Alumno sería la clase que trataría el apartado de la interfaz de usuario. La clase de Gestior_Asitencia engloba todos los requisitos nombrados para mostrar los eventos y su información, así como la generación de reportes y documentos acreditativos. La clase Aut_Firma se encargará de gestionar las firmas digitales de los organizadores de eventos.

![Analisis IT3](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/139ec75d-dd76-4dad-808d-c6cd3dcc0a54)

# Diseño ![Version](https://img.shields.io/badge/%20IT_03-green)
`Alejandro Galán` `Miguel Gómez`
[ISS.3.3](https://github.com/JoseFco05/ISOII-BC.05/issues/18)

El diagrama de clase representa las cinco clases creadas con sus atributos, métodos y relaciones para una buena implementación de los casos de uso requeridos anteriormente.

![Diseño IT3](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/5c1e2d60-dc2c-4fe5-9f8f-88e9320d2fb1)

## Implementación ![Version](https://img.shields.io/badge/%20IT_03-green)
`Jose Francisco Gómez-Calcerrada` `Jesús García-Peñuela`
[ISS.3.4](https://github.com/JoseFco05/ISOII-BC.05/issues/19)

Se ha implementado en el branch It3-Desarrollo la implementación de Maven de esta iteración con las clases de Java que se han mencionado en esta Iteración.
Para ver el código de la implementación hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It3-Desarrollo/LAB/It3/src/main).

## Pruebas ![Version](https://img.shields.io/badge/%20IT_03-green)
`Miguel Gómez` `Alejandro Gutierrez`
[ISS.3.5](https://github.com/JoseFco05/ISOII-BC.05/issues/20)

Tras realizar la implementación de esta iteración, se ha proseguido con las pruebas de cada una de las clases implementadas con ayuda la herramienta de JUnit ya utilizada en las iteraciones anteriores, y haciendo uso de diversos casos de prueba con los que corrigiendo todos los fallos encontrados se ha obtenido una cobertura del 100%.

Para ver las clases de prueba hacer click [aquí](https://github.com/JoseFco05/ISOII-BC.05/tree/It3-Desarrollo/LAB/it3/src/test/java).

## Entrega de la iteración
La iteración ha sido finalizada el día 11 de diciembre de 2023. En esta iteración se han presentado bastantes problemas de organización, principalmente por la falta de conocimiento de los miembros del proyecto del uso de herramientas como Maven y JUnit, por lo que se ha atrasado 2 semanas más de lo que debería. 
Se cierra la milestone [MS.3.0](https://github.com/JoseFco05/ISOII-BC.05/milestone/4).
