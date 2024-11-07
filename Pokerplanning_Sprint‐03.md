# Poker Planning - Sprint 03

## Objetivo
El objetivo de la sesión de Poker Planning fue estimar el esfuerzo de las historias de usuario para el sprint 03. De esta forma en el equipo nos ayudo a estimar de mejor forma el esfuerzo y el tiempo para completar cada tarea, y para la asignación de las mismas. 

## Detalles de la Sesión
- **Fecha**: 05-10-2024
- **Equipo:**
  - Alejandro Hinestroza
  - Nicolás Ruíz
  - Jose Castañeda
- **Herramienta utilizada**: [Backlog del proyecto](https://github.com/users/ahinestrog/projects/7/views/1)

## Resumen de Estimaciones
Los siguientes requisitos basados en las historias de usuario son los que se trabajarán durante todo el sprint

| Historia de Usuario               | Estimación Inicial (Puntos) | Estimación Final (Puntos) | Discusión/Revisión                          |
|-----------------------------------|-----------------------------|---------------------------|---------------------------------------------|
| FR02 - Seleccionar y modificar plantilla    | 8                           | 4                         |  Integración con API key de openai vista en la materia de proyecto Integraodr I, debido a ellos, fue sencillo implementarlo en JobMaster + IA       |
| FR14 - Soporte de dos lenguajes        | 3                           | 1                         | Como el prompt es mandado a través de la api key a chatGPT y la máquina es la que se encarga de generar el texto escrito que se escribe en el .md luego, segú el lenguaje con el que ponga la información el usuario es fácil cambiarlo de idioma    |
| FR12 - Plantilla con diferentes formatos| 6                           | 4                         | Según el sector laboral y la vacante a la que se aplico la web se encarga de generar una hoja de vida con un formato e información diferente|
| FR09 - Exportar hoja de vida en (.docx)     | 5                           | 5                         | Una vez se tenga el archivo .md es sencillo convertirlo a .docx, a través de alguna librería o herramienta        |
| NF05 - Sistema estable           | 6                           | 3                         | Desplegar la app con herramientas como GCP (Google Cloud Platform) es muy seguro y muy estable, así que si desplegamos la app se utilizaría esa herramienta| 7                           | 3                         | Django nos provee sus propias funciones para el login, signup y logout, y él mismo se encarga de guardar y hacer las autenticaciones de usuarios desde SQLite.        |
| NF03 - Interfaz intuitiva y estética           | 5                           | 3                         | Con la integración que nos provee Django con otros frameworks como Bootstrap y lenguajes como CSS, hacer interfaces visuales es más simple        |
| NF02 - Imágenes generadas de buena calidad           | 8                           | 5                         | La integración de las librerías de openai con una api key permite hacer generación de imágenes con Dall-e de forma sencilla, aunque el proceso es lento        |



## Reflexiones
Durante la sesión se discutió que algunas historias de usuario no estaban definidas claramente, sobre todo aquellas que tenían algo que ver con el tema de las plantillas, pues no tenemos claro que tratamiento le vamos a dar a los dichos **Templates/Plantillas** si serán imágenes que muestren el contenido de lo que es la hoja de vida y el usuario pueda descargar o que simplemente estén ahí para dar una guía de como luciría una si el usuario la pide. 

## Acciones a Tomar
- Revisar la historia de usuario FR02 para aclarar el manejo que se le dará a esos templates.
- Aclarar mejor los criterios de aceptación para la historia FR06, pues hasta el momento desconocemos como hacer que a través de la api esta te entregue un archivo descargable. 