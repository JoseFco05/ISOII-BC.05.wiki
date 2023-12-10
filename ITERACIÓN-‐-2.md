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

Para la fase de analisis de este caso de uso, hemos contemplado las siguientes clases y usuarios:

* Administrador_Académico (usuario)
* IU_GestorAsignaciones
![image](https://github.com/JoseFco05/ISOII-BC.05/assets/102666434/f6cc5a0f-4e07-4d47-b5ad-6f59ed7fa02f)


## Diseño ![Version](https://img.shields.io/badge/%20IT_02-green)

`Alejandro Galán` `Jesús García-Peñuela`

[ISS.2.3](https://github.com/JoseFco05/ISOII-BC.05/issues/13)

Creamos un diagrama de clase, apoyándonos en el programa Visual Paradigm para su representación. Atributos, métodos y relaciones también definidos.

![Diagrama (IT2)](https://github.com/JoseFco05/ISOII-BC.05/assets/91559645/02a8deba-1230-4f8b-b051-a446fc70db72)


## Implementación ![Version](https://img.shields.io/badge/%20IT_02-green)

`Alejandro Galán` `Jesús García-Peñuela`

[ISS.2.4](https://github.com/JoseFco05/ISOII-BC.05/issues/14)

Se ha realizado un ejemplo de código base para la implementación de la iteración 2, de acuerdo a lo generado en el apartado de diseño.
```java
class Usuario {
    protected String idUsuario;
    protected String contraseña;

    public void inscribirCurso(Curso c) {
    }

    public void desvincularCurso(Curso c) {
    }
}

class Alumno extends Usuario {
}

class Profesor extends Usuario {
    public void asignarCurso(Curso c) {
    }

    public void desvincularCurso(Curso c) {
    }
}

class Asignatura {
    private String idAsignatura;
    private String nombre;

    public void añadirAsignatura() {
    }

    public void editarAsignatura() {
    }

    public void borrarAsignatura() {
    }
}

class Curso {
    private String idCurso;
    private String horario;
    private String sala;

    public void mostrarAsignaciones() {
    }
}

class GestorCursos {
    public void añadirCurso(Curso c) {
    }

    public void editarCurso(Curso c) {
    }

    public void borrarCurso(Curso c) {
    }

    public void asignarProfesor(Profesor p, Curso c) {
    }

    public void asignarAlumno(Alumno a, Curso c) {
    }
}

```
## Pruebas ![Version](https://img.shields.io/badge/%20IT_02-green)

`José Francisco Gómez-Calcerrada` `Miguel Gómez`

[ISS.2.5](https://github.com/JoseFco05/ISOII-BC.05/issues/15)