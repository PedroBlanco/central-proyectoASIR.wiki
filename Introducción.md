#1. Introducción

Este proyecto trata de desarrollar nuevas y mejores formas de definir actividades de encuestas, cuestionarios y tests para la plataforma de tele-formación Moodle. Aunque a priori pudiéramos intentar abarcar el desarrollo de las actividades mencionadas mediante una aproximación común, debemos distinguir dos tipos principales de ejercicios:

* Encuestas:
  * Actividades cuya finalidad es obtener información sobre el nivel de satisfacción y las opiniones de los alumnos. Suelen ser anónimas para favorecer la sinceridad en las respuestas y evitar el miedo a represalias en caso de expresar opiniones negativas.
* Cuestionarios y tests:
  * Actividades cuya finalidad es evaluar los conocimientos poseídos o adquiridos por los alumnos. Los alumnos deben ser identificados y debe obtenerse una calificación de forma clara y exacta. Se debe entorpecer la posibilidad de copiar las respuestas entre los alumnos.

Como hemos podido comprobar, las características y requisitos de ambos tipos de actividades son bastante diferentes. Además, en el caso de las Encuestas, vamos a partir de la base de un sistema que cumple los objetivos básicos al que se le introducirán varias mejoras. Dicho sistema incluye pocos componentes que puedan utilizarse directamente para el desarrollo de cuestionarios y tests. Por tanto, dividiremos este proyecto en dos sub-proyectos, cada uno centrado en un tipo de actividad, compartiendo algunos elementos relacionados con el interfaz SCORM.

##1.1. Encuestas

En la amplia mayoría de los cursos on-line se suele realizar una encuesta de satisfacción para que los alumnos evalúen los diferentes aspectos del curso, con el fin de promover la mejora de la experiencia y del aprendizaje. Concretamente, en los cursos de tele-formación subvencionados por el Instituto Andaluz de Administración Pública es necesario que los alumnos rellenen un cuestionario de evaluación de la actividad formativa, que debe además ser anónimo. Su redacción y entrega se realiza en la sesión final presencial del curso, en la que también se realiza una prueba de evaluación final. El responsable del curso debe a su vez entregar los datos de esos cuestionarios al finalizar el curso con la memoria del mismo.

La sesión de evaluación es obligatoriamente presencial y debe hacerse en un aula con suficientes ordenadores con conexión a la plataforma de tele-formación. La prueba de evaluación suele consistir en una actividad incluida en la plataforma de tele-formación sólo disponible mediante una contraseña, por lo que la presencia física de los alumnos está asegurada. Después de realizar el examen en los ordenadores del aula los alumnos rellenan el cuestionario en papel y lo entregan al responsable del examen. Por tanto, habilitando un sistema de encuestas on-line integrado en la plataforma de tele-formación se automatizaría el trabajo de grabación de los datos de las encuestas de satisfacción y la elaboración de los informes exigidos por organismo que supervisa el curso.


##1.2. Cuestionarios y tests

La tarea de crear cuestionarios y actividades tipo tests y con preguntas cortas en la plataforma de tele-formación Moodle es bastante tediosa y propensa a dar problemas por diversos errores. El desarrollo de un interfaz para generar este tipo de actividades que facilite el proceso y ayude a evitar los posibles fallos favorecerá en gran medida el uso de estas herramientas en futuros cursos on-line.