# Poker Planning - Sprint 02

## Objetivo
El objetivo de la sesión de Poker Planning fue estimar el esfuerzo de las historias de usuario para el sprint 02. De esta forma en el equipo nos ayudo a estimar de mejor forma el esfuerzo y el tiempo para completar cada tarea, y para la asignación de las mismas. 

## Detalles de la Sesión
- **Fecha**: 31-08-2024
- **Equipo:**
  - Alejandro Hinestroza
  - Nicolás Ruíz
  - Jose Castañeda
- **Herramienta utilizada**: [Backlog del proyecto](https://github.com/users/ahinestrog/projects/7/views/1)

## Resumen de Estimaciones
Los siguientes requisitos basados en las historias de usuario son los que se trabajarán durante todo el sprint

| Historia de Usuario               | Estimación Inicial (Puntos) | Estimación Final (Puntos) | Discusión/Revisión                          |
|-----------------------------------|-----------------------------|---------------------------|---------------------------------------------|
| FR02 - Seleccionar y modificar plantilla    | 5                           | 8                         | Dudas sobre integración con API externa que genere documentos        |
| FR03 - ChatBot de comunicación        | 3                           | 3                         | Integración sencilla con openai desde una apikey    |
| FR05 - Dar datos para hoja de vida| 8                           | 4                         | Prompt desde el home más sencillo con los formularios de Django|
| FR06 - Desde un prompt que te arroje una hoja de vida     | 5                           | 9                         | Duda sobre como generar documentos descargables en .docs que el usuario pueda editar        |
| FR08 - Botón de reporte           | 2                           | 1                         | Implementación muy sencilla desde django directamente en el home, y con pequeño input para indicar el error        |
| FR13 - Iniciar sesión             | 7                           | 3                         | Django nos provee sus propias funciones para el login, signup y logout, y él mismo se encarga de guardar y hacer las autenticaciones de usuarios desde SQLite.        |
| NF03 - Interfaz intuitiva y estética           | 5                           | 3                         | Con la integración que nos provee Django con otros frameworks como Bootstrap y lenguajes como CSS, hacer interfaces visuales es más simple        |
| NF02 - Imágenes generadas de buena calidad           | 8                           | 5                         | La integración de las librerías de openai con una api key permite hacer generación de imágenes con Dall-e de forma sencilla, aunque el proceso es lento        |



## Reflexiones
Durante la sesión se discutió que algunas historias de usuario no estaban definidas claramente, sobre todo aquellas que tenían algo que ver con el tema de las plantillas, pues no tenemos claro que tratamiento le vamos a dar a los dichos **Templates/Plantillas** si serán imágenes que muestren el contenido de lo que es la hoja de vida y el usuario pueda descargar o que simplemente estén ahí para dar una guía de como luciría una si el usuario la pide. 

## Acciones a Tomar
- Revisar la historia de usuario FR02 para aclarar el manejo que se le dará a esos templates.
- Definir mejor los criterios de aceptación para la historia de usuario US02.
- Consultar con el equipo técnico la viabilidad de la integración con APIs externas para la historia US02.
