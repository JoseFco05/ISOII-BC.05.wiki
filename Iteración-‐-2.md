# Iteración 2
En esta segunda iteración se va a desarrollar el CDU.2. Registrar la asistencia de un miembro de la comunidad a un evento.

## Requisitos ()

## Análisis ()

## Diseño (Jesús y Alejandro)

## Implementación (Jesús y Alejandro)
```java
public class Comunidad {
    int memberId;
    String name;
    String contactDetails;
}

public class Evento {
    int eventId;
    String name;
    String date;
    String type;
}

public class Asistencia {
    int attendanceId;
    int memberId;
    int eventId;
    String registrationTime;
    String type;
}

public class Geolocalizacion {
    int attendanceId;
    String coordinates;
}

public class QR {
    int attendanceId;
    String qrData;
}

public class Bluetooth {
    int attendanceId;
    String bluetoothData;
}
```
## Pruebas ()