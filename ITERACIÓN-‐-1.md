# ITERACIÓN 1 ![Version](https://img.shields.io/badge/%20VERSION_1.0-blue)
En esta primera iteración se va a desarrollar el CDU.1. Gestionar información sobre eventos.

## Requisitos ![Version](https://img.shields.io/badge/%20IT_01-green)

`Miguel Gómez` `José Francisco Gómez-Calcerrada`

[ISS.1.1](https://github.com/JoseFco05/ISOII-BC.05/issues/6)

Para este caso de uso se han captado los siguientes requisitos, los cuales forman parte del mismo grupo funcional:
* Añadir información sobre los eventos.
* Editar información sobre los eventos.
* Borrar información sobre los eventos.
* Mostrar información sobre los eventos.
* Planificar horarios de los eventos.

## Análisis ![Version](https://img.shields.io/badge/%20IT_01-green)

`Miguel Gómez` `José Francisco Gómez-Calcerrada`

[ISS.1.2](https://github.com/JoseFco05/ISOII-BC.05/issues/7)

Para la fase de análisis de este caso de uso, hemos contemplado las siguientes clases y usuarios:
* Organizador_eventos (usuario)
* IU_Gestor (Clase de tipo interfaz)
* Gestionar_evento (Clase de tipo control)
* Planificar_horario (Clase de tipo control)
* Eventos (Clase de tipo entidad)

La clase de IU_Gestor sería la clase que trataría el apartado de la interfaz de usuario.
La clase de Gestionar_evento engloba todos los requisitos nombrados en el apartado anterior relativos a gestionar la información de un evento y la clase Planificar_horario.

Diagrama de análisis:
![Diagrama _análisis_IT1](https://github.com/JoseFco05/ISOII-BC.05/assets/91663380/f053a0f3-2ede-43d1-8675-1d0f9d5aba0d)

## Diseño ![Version](https://img.shields.io/badge/%20IT_01-green)

`Marcos Isabel` `Alejandro Gutiérrez`

[ISS.1.3](https://github.com/JoseFco05/ISOII-BC.05/issues/8)

En la fase de diseño, se crearán las distintas clases que hemos mencionado, así como los atributos de cada una de las clases, las relaciones entre ellas y los métodos:
![DISEÑO IT1](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/93f947fe-9fc6-44c1-aacb-557a94445aa7)

## Implementación ![Version](https://img.shields.io/badge/%20IT_01-green)

`Marcos Isabel` `Alejandro Gutiérrez`

[ISS.1.4](https://github.com/JoseFco05/ISOII-BC.05/issues/9)

Se ha implementado en el branch It1-Desarrollo la implementación de Maven de esta iteración con las clases de Java que se han mencionado en esta iteración.

## Pruebas ![Version](https://img.shields.io/badge/%20IT_01-green)

`Alejandro Galán` `Jesús García-Peñuela`

[ISS.1.5](https://github.com/JoseFco05/ISOII-BC.05/issues/10)

Durante la fase de pruebas en nuestro entorno de programación (java), hemos realizado un testeo de cada una de las clases y con eso hemos mejorado la gestión de excepciones, detectado fallos, etc. Además incorporamos mecanismos de control más sólidos y optimizamos nuestro código para futuras implementaciones.
```java
public class TestOrganizadorEventos {

    // Método de prueba para la clase Gestionar_evento
    static void testGestionarEvento() {
        Gestionar_evento gestor = new Gestionar_evento();
        gestor.crearEvento(); 
        gestor.modificarEvento(); 
    }

    // Método de prueba para la clase Planificar_horario
    static void testPlanificarHorario() {
        Planificar_horario planificador = new Planificar_horario();
        planificador.establecerHorario(); 
    }

    // Método de prueba para la clase Eventos
    static void testEventos() {
        Eventos evento = new Eventos("Laboratorio ISO II", "2023-12-01");
        evento.mostrarDetalles(); 
    }

    // Método de prueba para la clase Organizador_eventos
    static void testOrganizadorEventos() {
        Organizador_eventos organizador = new Organizador_eventos();
        organizador.organizarEvento(); 
    }

    public static void main(String[] args) {
        testGestionarEvento();
        testPlanificarHorario();
        testEventos();
        testOrganizadorEventos();
    }
}
```