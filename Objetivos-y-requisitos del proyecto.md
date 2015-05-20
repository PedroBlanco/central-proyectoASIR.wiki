#2. Objetivos y requisitos del proyecto

##2.1. Encuestas

El objetivo de este sub-proyecto es desarrollar un sistema de encuestas a un grupo de alumnos con las siguientes características:

* El sistema debe automatizar y facilitar:
  * La generación de encuestas.
  * La introducción de los datos.
  * La generación de los informes.
* Debe mantenerse el anonimato.
* El grupo de alumnos viene definido por la plataforma de tele-formación:
  * Se debe controlar quién ha realizado la encuesta y quién falta por realizarla.
* El sistema debe generar un informe con los datos agregados de la encuesta:
  * Los campos de texto (sugerencias, quejas, opiniones, …), deben separarse para no ir junto al resto de datos de la encuesta.

Debido a que el sistema existente sólo cumple los requisitos básicos de forma exigua, debemos plantear las siguientes modificaciones que mejoran considerablemente la utilidad, la usabilidad y la seguridad:

* Utilidad:
  * Estudiar la posibilidad de configuración de los parámetros de la base de datos a partir de parámetros que se pasen al SCORM:
    * Ahora mismo se utiliza un paquete diferente para cada edición del curso (incluso para cada grupo definido en cada curso).
  * Generación de informes:
    * Puede que con una actividad para profesores (¿que se active una vez se haya desactivado la encuesta para los alumnos?).
    * Formato descargable: CSV, XLS, HTML simple.
  * Se podría elegir entre una tabla con una tupla por respuesta o una tabla con tuplas resumen dependiendo de los diferentes datos que tenemos que calcular:
    * En el segundo caso, algunos datos (como media, mediana, desviación) se podrían recalcular cada vez que se realice una encuesta, para aumentar el anonimato. Los comentarios irían a una tabla separada.
      * Hay que comprobar la precisión numérica requerida para los cálculos reiterados con el fin de conservar la exactitud.
      * Este acceso a la BD se haría mediante una transacción.
* Usabilidad:
  * Administrador:
    * Generación automática del paquete contenedor de la encuesta con un interfaz:
      * Elección de las preguntas.
      * Configuración de la BD.
      * Parámetros del archivo PHP, …
  * Usuario:
    * Análisis sobre los elementos de UI a utilizar:
      * Ajustar el tamaño de la letra para que no ocupe tanto espacio (diseño responsive, ajustado a las dimensiones de cada pantalla).
      * Aclarar el uso de la barra de desplazamiento para puntuar, mediante el uso de ayuda contextual (tooltips automáticos mostrados al inicio).
* Seguridad:
  * Control mejorado de acceso en el archivo PHP:
    * ¿OAuth para controlar la autenticidad de los mensajes generados por el SCORM y recibidos por el PHP?

##2.2. Cuestionarios y tests

El campo de aplicación de este sub-proyecto es específicamente la plataforma de tele-formación Moodle, por lo que entre los objetivos principales podemos encontrar la necesidad de conexión con esta plataforma. En cuanto a las funcionalidades que se piden están:

* Interfaz generador de cuestionarios y tests.
* Debe permitir la importación y exportación de preguntas y respuestas.
  * El formato GIFT permite la definición sencilla de cuestionarios y tests con diferentes tipos de preguntas.

##2.3. Documentación a entregar

* Documentación a entregar (¿*deliverables*?)
  * Código documentado - ¿estándares?
  * Procedimiento de instalación.
  * Manual de usuario.
  * Presentación del proyecto.
* Requisitos específicos de los módulos
  * Encuestas
  * Cuestionarios
    * ¿Va a utilizarse en producción?