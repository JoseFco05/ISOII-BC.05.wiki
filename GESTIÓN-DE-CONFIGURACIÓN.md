# Gestión de configuración
[ISS.9.1](https://github.com/JoseFco05/ISOII-BC.05/issues/34)
##  INTRODUCCIÓN

En este apartado, trataremos la gestión de configuración de software encargado de la configuración de un entorno donde el desarrollo evoluciona en iteraciones sucesivas. En el contexto de nuestro proyecto, nos centraremos en el desarrollo en Java y la automatización de la construcción con Maven, por lo que, la gestión de configuración pasa a ser un pilar fundamental para garantizar la coherencia, trazabilidad y calidad del software resultante.

En definitiva, este apartado trata de proporcionar una comprensión detallada de las decisiones tomadas y las prácticas empleadas para garantizar el éxito en el ciclo de desarrollo iterativo.

## GESTIÓN DE CAMBIOS

En el caso de que tengamos que realizar algún tipo de cambio, se creará un nuevo apartado con el siguiente formato: "< NombreApartado > X.Y", indicando a la vez la razón del cambio que vamos a realizar. 

## HERRAMIENTAS 

Las herramientas utilizadas para la realización del trabajo son las siguientes:

- GIT, para la gestión de versiones utilizamos la versión `2.38.1.windows.1`.
- Maven, para la gestión de las dependencias y los versionados en la versión `apache-maven-3.9.6`.
- Java, para la realización de la implementación y pruebas de cada una de las iteraciones en la versión `2023-03`.
- Visual Paradigm, para la realización de diseño y análisis del proyecto en la versión `17.0`.

## BRANCHING & VERSIONING

La estructura del proyecto será la siguiente:

- Creación de un proyecto maven padre inicial.
- Por cada una de las iteraciones del proyecto, se creará un submódulo de maven.
- Cada uno de los submódulos tendrá su propio versionado, análisis, diseño implementación y pruebas.

La gestión del versionado será la siguiente:

- La numeración de las versiones será la siguiente: <V.minor.patch>
  * Minor: la versión dependerá de la iteración en la que se encuentre.
  * Patch: dependerá de la versión de esa iteración, que irá aumentando a la vez que vamos modificando o añadiendo cosas nuevas.

- Las distintas iteraciones se irán creando por separado, y una vez realizada se añadirán al programa principal.

## PROCESO DE CONSTRUCCIÓN DEL SISTEMA

Utilizaremos Maven para la construcción del sistema ejecutable a partir de los distintos componentes generados. Maven simplifica esta tarea, ya que, proporciona una estructura de proyecto estándar y automatiza muchas de las tareas asociadas con la construcción del sistema.
