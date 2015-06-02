#2. Objetivos y requisitos del proyecto

El objetivo de este proyecto es desarrollar un sistema generador de de encuestas anónimas a un grupo de alumnos con las siguientes características:

* El sistema debe automatizar y facilitar:
  * La generación de encuestas.
  * La introducción de los datos.
  * La exportación de los datos.
* Debe mantenerse el anonimato.
* El grupo de alumnos vendrá definido por la plataforma de teleformación:
  * Es labor de la plataforma controlar quién ha realizado la encuesta y quién falta por realizarla.
* El sistema debe facilitar la exportación de los datos obtenidos en la encuesta:
  * Los datos exportados deberían poder asegurar el anonimato de las respuestas individuales.
* Las encuestas generadas vendrán empaquetadas en formato SCORM 1.2, cumpliendo todas las normas del estándar que sean posibles.
  * El estándar SCORM establece que los paquetes deben contener todos los recursos que necesiten para su ejecución, pero en nuestro caso haremos una excepción con la transmisión de los datos a receptor que grabará las respuestas en una base de datos.
  * Al utilizar el estándar SCORM, las encuestas generadas pueden usarse en cualquier plataforma de teleformación que soporte dicho estándar y que no restrinja las peticiones al exterior de los paquetes, si bien se utilizará [Moodle] como plataforma de referencia.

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
      * Elección y personalización de las preguntas.
      * Configuración del Receptor y de la base de datos.
      * Reutilización de configuraciones y conjunto de preguntas.
  * Usuario:
    * Análisis sobre los elementos de UI a utilizar:
      * Diseño *responsive*, ajustado a las dimensiones y capacidades de los diversos dispositivos utilizables.
      * Uso de ayuda contextual para ayudar y orientar en la ejecución de la encuesta.
* Seguridad:
  * **TODO** Control mejorado de acceso en el archivo PHP:
    * Referers
    * ¿OAuth para controlar la autenticidad de los mensajes generados por el SCORM y recibidos por el PHP?

[Moodle]: https://moodle.org/
