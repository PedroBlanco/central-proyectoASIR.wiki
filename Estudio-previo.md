#3. Estudio previo

##3.1. Estado actual

En la amplia mayoría de los cursos on-line se suele realizar una encuesta de satisfacción para que los alumnos evalúen los diferentes aspectos del curso, con el fin de promover la mejora de la experiencia y del aprendizaje.

Concretamente, podemos tomar como ejemplo los cursos de teleformación subvencionados por el Instituto Andaluz de Administración Pública. En ellos es necesario que los alumnos rellenen un cuestionario de evaluación de la actividad formativa, que debe además ser anónimo. Su redacción y entrega se realiza en la sesión final presencial del curso, en la que también se realiza una prueba de evaluación final. El responsable del curso debe a su vez entregar los datos de esos cuestionarios al finalizar el curso con la memoria del mismo.

La prueba de evaluación es obligatoriamente presencial y debe hacerse en un aula con suficientes ordenadores con conexión a la plataforma de teleformación. La prueba de evaluación suele consistir en una actividad incluida en la plataforma de teleformación sólo disponible mediante una contraseña, por lo que la presencia física de los alumnos está asegurada. Después de realizar el examen en los ordenadores del aula los alumnos rellenan el cuestionario en papel y lo entregan al responsable del examen. Por tanto, habilitando un sistema de encuestas on-line integrado en la plataforma de teleformación se automatizaría el trabajo de grabación de los datos de las encuestas de satisfacción y la elaboración de los informes exigidos por organismo que supervisa el curso.

Este proyecto parte de la base de un sistema utilizado en el escenario descrito para sustituir las encuesta anónimas en papel y que que cumple sus objetivos básicos. El objetivo es introducir varias mejoras y características adicionales para ampliar su utilidad y rango de acción.

El sistema actual consiste en un formulario hecho en HTML, encapsulado en una actividad SCORM. Esta actividad se añade en la plataforma de teleformación al curso en cuestión y se configura de la siguiente manera:

* Contraseña de acceso.
* Período de acceso restringido igual al de la evaluación final.
* Límite de intentos de realización de la actividad por alumno: 1.

El formulario HTML transmite los datos a un script PHP en el mismo servidor que a su vez los graba en una base de datos.

La generación de los paquetes de encuestas es complicada y debe hacerse de forma manual, pues cada curso (y cada grupo del que queremos un resultado agregado por separado) necesita un paquete configurado sólo para él, pero cumple los objetivos básicos de automatización,  anonimato y control de acceso.

La versión funcional que se describe ha sido usada en producción en varias ediciones de cursos (todos ellos usando la plataforma Moodle), en varios de los cuales los alumnos debía separarse en grupos de Andalucía Occidental y Andalucía Oriental a efectos de estadísticas, por lo que se definió una actividad para cada grupo, cada una con un paquete configurado de forma diferente.

##3.2. Estudio de soluciones existentes

>**TODO**: Búsqueda y descripción de soluciones a ese problema ya instaladas en otros sitios.

##3.3. Estudio de soluciones propuestas

1. Aparte del método manual, existe una aplicación web sencilla utilizada en producción, para ejecutar en local (sin control de acceso de usuario) y que permite la generación del paquetes SCORM y del resto de los archivos necesarios para el uso y despliegue de la encuesta. Tras un (ligero) proceso de limpieza, está disponible en el siguiente repositorio:
   * https://github.com/PedroBlanco/scorm-encuesta
2. Como prueba de concepto y experimentación con diferentes tecnologías, existe una versión en desarrollo del generador de encuestas, basado en los mismos principios y conceptos, pero por ahora menos funcional:
   * https://github.com/PedroBlanco/generator-yo-scorm-encuesta
