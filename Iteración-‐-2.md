# Iteración 2
En esta segunda iteración se va a desarrollar el CDU.2. Registrar la asistencia de un miembro de la comunidad a un evento.

## Requisitos ()

## Análisis ()

## Diseño (Jesús y Alejandro)

## Implementación (Jesús y Alejandro)
Se ha realizado la implementación del código correspondiente a la iteración 2, de acuerdo a lo generado en el apartado de diseño.
```java
public class Usuario {
    int id;
    String nombre;
    String email;
}

public class Evento {
    int eventId;
    String nombre;
    String fecha_y_hora;
    String asignatura;
}

public class Asistencia {
    int id_usuario;
    int id_evento;
    String hora_registro;
    String asignatura;
}
```
## Pruebas ()