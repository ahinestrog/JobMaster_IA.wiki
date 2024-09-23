### 1. ¿Qué trabajo completaste en el sprint-01?

Durante este sprint se trabajó en los requisitos que en el backlog teníamos propuestos para esta entrega. Se realizó el user login, el user logout utilizando las mismas funciones que te da django de "login","logout" y "authenticate", además, se realizó un pequeño registro de usuario, que lo que hace es registrar en la tabla user del admin a todos los usuarios.

El mapa interactivo que fue otro de los requisitos que se implementó, fue nuestro principal foco en este sprint, pues se quería que el usuario al entrar en la página pueda interactuar con el mapa de la ciudad de Medellín y con todos los restaurantes que estaban dentro de Ñomy. Para ello se utilizó la librería propia de JavaScript LeaFlet y la página web de OpenStreetMap. En el mismo mapa se incluyó lo de catalogar restaurantes como favoritos.

Además, se trabajó en toda la parte de estructura y arquitectura de software, esto con la realización de los distintos diagramas (Componentes, despliegue y de datos).

### 2. ¿Te enfrentaste a algún problema en la realización o entrega del sprint-01?

Por el lado del cumplimiento de los requisitos sí, pues hubo dos requisitos que no pudimos completar principalmente porque todavía no se ha implementado el buscador de los restaurantes, y tampoco las recomendaciones a través de el motor de IA, lo que nos imposibilitó la realización de los dos requisitos que quedaron pendientes. Que fueron el de filtrar la búsqueda por distancia, por precio y por rating, y en el que los usuarios pueden dar reviews y ratings a restaurantes.

Por el lado de la implementación nos enfrentamos a distintos problemas. El primero, a la hora de realizar el login con las funciones de django, pues después de habernos registrados con usuario y contraseña y de que esta información se guardara en la tabla user del admin, nos mostraba un problema de que a la función del login le faltaba el parámetro de “User” que el authenticate ya se encargaba de comprobar en el SQLite.
El segundo, estuvo enfocado hacía la implementación del mapa interactivo, pues tuvimos algunos problemas a la hora de ponerlo en el home.html del proyecto, ya que en algunas ocasiones nos aparecían cuadros muy grandes o pequeños del mapa, y esto se debía porque debíamos en vez de tenerlo en un contenedor “div” tenerlo en una sección “section” dentro del mismo home.html. 

### 3. ¿Qué has planeado para la próxima entrega (Sprint-02)?

Se planea continuar con el desarrollo del proyecto empezando primero por los requisitos que quedaron faltando para esta entrega.
Luego seguiremos con los de la próxima entrega teniendo en cuenta el nivel de dependencia puesto que hay unos requisitos que dependen de otros para poder funcionar correctamente. 