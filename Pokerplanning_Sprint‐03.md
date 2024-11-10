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
| NF05 - Sistema estable           | 6                           | 3                         | Desplegar la app con herramientas como GCP (Google Cloud Platform) es muy seguro y muy estable, así que si desplegamos la app se utilizaría esa herramienta
| NF06 - Cambiar fuente de letra de CV | 5                           | 2                         | Una vez se convierta el .md a .docs a través de una librería podemos darle al usuario la opción de que pueda descargar el archivo y que lo manipule a su antojo|
|  Samuel + Mari == Love                                |         Mari va a llevar cacho                              |  Que pesar mari |  hola



## Reflexiones
Durante la sesión se discutió las historias de usuario que se trabajarían en el sprint, al igual que aclaramos el enfoque le daríamos a algunas historias de usuario que quizás no teníamos muy claro cómo se abordarían. Las historias de usuario de este sprint son las que en conjunto con las trabajadas en el sprint anterior nos darían nuestro MVP (Producto mínimo viable), ya que algunas las dejamos por fuera principalmente porque creímos que por tema de conocimientos y tiempo no podríamos llevar a cabo, pero creemos que estas que estamos trabajando traería a la vida un producto sólido. 

## Acciones a Tomar
- Revisar la historia de usuario FR14 para aclarar el manejo que se le dará a la gestión de los dos lenguajes con la api de openai
- Aclarar mejor los criterios de aceptación para la historia FR12, pues los formatos dependerán del tipo de vacante que el usuario escogió, no que directamente el usuario interactúo y que manualmente la elija. 