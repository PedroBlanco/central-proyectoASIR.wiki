#3. Estudio previo
##3.1. Estado actual
Aunque este proyecto se denomina “Desarrollo de encuestas, cuestionarios y tests en Moodle”, sólo el desarrollo de cuestionarios y tests está orientado a la plataforma Moodle de forma específica. El sistema de generación de encuestas puede usarse en cualquier plataforma de tele-formación que soporte el estándar SCORM, si bien se utilizará Moodle como plataforma de referencia.

###3.1.1. Encuestas
El sistema actual consiste en un formulario hecho en HTML, encapsulado en una actividad SCORM. Esta actividad se añade en la plataforma de tele-formación al curso en cuestión y se configura de la siguiente manera:

* Contraseña de acceso.
* Período de acceso restringido igual al de la evaluación final.
* Límite de intentos de realización de la actividad por alumno: 1.

El formulario HTML transmite los datos a un script PHP en el mismo servidor que a su vez los graba en una base de datos.

La generación de los paquetes de encuestas es complicada y debe hacerse de forma manual, pues cada curso (y cada grupo del que queremos un resultado agregado por separado) necesita un paquete configurado sólo para él, pero cumple los objetivos básicos de automatización,  anonimato y control de acceso.

La versión funcional que se describe ha sido usada en producción en varias ediciones de cursos (todos ellos usando la plataforma Moodle), en varios de los cuales los alumnos debía separarse en grupos de Andalucía Occidental y Andalucía Oriental a efectos de estadísticas, por lo que se definió una actividad para cada grupo, cada una con un paquete configurado de forma diferente.

###3.1.2.- Cuestionarios y tests
>Por desarrollar.

La plataforma de referencia que vamos a utilizar, Moodle, tiene varios módulos encargados de la realización de cuestionarios: Quiz, Question engine y Question bank. El primero de estos módulos (Quiz) se encarga de las siguientes funciones:

* Permite que los profesores definan cuestionarios mediante el uso del banco de preguntas/repuestas.
* Controla el acceso de los estudiantes a los cuestionarios.
* Permite que los estudiantes comprueben sus respuestas a los cuestionarios y su posible retroalimentación.
* Proporciona informes de resultados a los profesores.

Por otra parte, el módulo Question engine está previsto que tenga mucho más alcance que sólo participar en la realización de cuestionarios, con planes de ser utilizado en las lecciones (módulo Lesson) y varios otros módulos en el futuro. Tiene las siguientes funciones:
* Mostrar las preguntas.
* Procesar las respuestas.

>**TODO**: Enumerar los tipos de preguntas (aquí o más adelante).

Por último, el módulo Question bank (aunque no es realmente un módulo) es el encargado de crear, editar y previsualizar las preguntas almacenadas en una base de datos de categorías de preguntas. Podemos definir una jerarquía de categorías que se relacionen entre sí al definir subcategorías por debajo de categorías principales. Además, estas categorías pueden compartirse entre cursos mediante los llamados contextos, que son controlados por medio del sistema de permisos de Moodle. En las funciones de crear y editar preguntas de este módulo podemos distinguir la posibilidad de exportar e importar preguntas/respuestas en el banco de datos en los siguientes formatos:

* GIFT.
* AIKEN.
* Moodle XML.

En un primer momento vamos a trabajar con el formato GIFT, el cual es bastante sencillo y presenta las suficientes capacidades como para ser útil.

##3.2. Estudio de soluciones existentes

>**TODO**: Búsqueda y descripción de soluciones a ese problema ya instaladas en otros sitios. 

##3.3. Estudio de soluciones propuestas
###3.3.1. Encuestas

1. Aparte del método manual, existe una aplicación web sencilla utilizada en producción, para ejecutar en local (sin control de acceso de usuario) y que permite la generación del paquetes SCORM y del resto de los archivos necesarios para el uso y despliegue de la encuesta. Tras un (ligero) proceso de limpieza, está disponible en el siguiente repositorio:
   * https://github.com/PedroBlanco/scorm-encuesta
2. Como prueba de concepto y experimentación con diferentes tecnologías, existe una versión en desarrollo del generador de encuestas, basado en los mismos principios y conceptos, pero por ahora menos funcional:
   * https://github.com/PedroBlanco/generator-yo-scorm-encuesta


###3.3.2. Cuestionarios y tests

1. Podría ser una aplicación HTML5, con frontend en jQueryUI / jQueryMobile / Bootstrap, posibilidad de almacenamiento en la nube, o en un servidor SQL (¿empaquetada?), ¿JSON?, ¿localStorage?. El backend puede variar entre PHP+SQL, PHP+JSON, JavaScript+JSON, ...
2. También podría ser una aplicación o extensión para Google Chrome, con almacenamiento distribuido en la nube asociado a la cuenta de Google, con lo que nos permitiría acceder a los datos desde varios dispositivos conectados a la misma cuenta (navegador en ordenadores, tablets, móviles, …).