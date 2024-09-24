### 1. ¿Qué trabajo completaste la semana pasada?

En la presente semana se realizaron varias cosas referentes a la implementación, y fue montar el user login, user register y el user logout de nuestra página web con las mismas funciones que te da Django de "Authenticate", esto con la ayuda de un video de YouTube que lo explicaba muy bien [Login, Signup & Logout](https://youtu.be/tUqUdu0Sjyc?si=L1nGQUZVuefHV__y).

Por otra parte, montamos un front sencillo de la página que contaba con diferentes vistas, aquella donde el usuario se registra, aquella donde el usuario inicia sesión y el home (Que es la página principal del programa). Para ello, se utilizó Bootstrap y CSS para darle un aire un poco más estético. [Bootstrap](https://getbootstrap.com/docs/5.3/getting-started/introduction/).

### 2. ¿Te enfrentaste a algún problema?

Sí, a la hora de la implementación del login, signup y logout, puesto que me estaba presentando problemas el tema de las migraciones a la base de datos y el "authenticate" de cuando un usuario ya registrado hacia el login, pues no estaba haciendo correctamente el authenticate en la base de datos y a la hora de correr el servidor nos salía un error de que le faltaban parámetros de ejecución a la función login.

Error que tras revisar mucho y ver los pasos del video nuevamente se pudo solucionar, y resulta que era porque a la hora de llamar el authenticate desde el urls.py de nuestra app principal no lo estábamos haciendo con nuestra función de views.py en nuestra app secundaria sino con la función de Django directamente lo que hacía que se ocasionara el problema.   

### 3. ¿Qué has planeado para esta semana?

Para la próxima semana tenemos planeado empezar a dar nuestros primeros pasos con el manejo de las API´s de openai y gemini para la implementación de la generación de imágenes (Templates de hoja de vida) y con la generación de archivos descargables desde la API. Asimismo, trabajar en la construcción de un front un poco más pulido.