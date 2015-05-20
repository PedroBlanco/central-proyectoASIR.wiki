#5. Diseño
##5.1. Diseño general

Podemos identificar los siguientes elementos comunes a los dos sub-proyectos que vamos a ejecutar:

* Posibilidad de exportación hacia archivos con formato SCORM.
  * La implementación de referencia del reproductor SCORM será la incluida en la versión de la plataforma Moodle.
  * Pueden compartir la implementación de conexión al API de SCORM:
    * **TODO**: Elegir la versión de la API SCORM a utilizar (la 2004r4 no está completamente soportada por Moodle y requiere un plugin propietario)
* Generan uno o más documentos HTML:
  * Pueden compartir la configuración de CSS para ofrecer una imagen consistente:
    * Mediante la definición de un tema CSS propio.
    * Mediante el uso del tema existente en la plataforma de tele-formación (Moodle como referencia).


###5.1.1. Encuestas

Al margen de los elementos comunes que hemos enumerado en el epígrafe superior, vamos a definir las líneas generales de este sub-proyecto incluyendo los siguientes componentes:

* Actividad SCORM de encuesta:
  * Hay que configurar de una forma determinada esta actividad SCORM en Moodle:
    * Mediante la definición de una actividad para cada grupo objetivo de las encuestas se puede obtener la granularidad apropiada.
    * En especial, hay que forzar que un alumno sólo pueda realizar una única vez la actividad y el paquete SCORM debe mandar la señal a Moodle de que el alumno ha acabado la actividad en cuanto se haya hecho el envío de los datos de la encuesta. Así nos aseguramos de que un alumno no pueda enviar dos veces la misma encuesta.
  * En el estado actual, esto se controla internamente mediante el paquete SCORM, por lo que no ofrece seguridad total.
  * El paquete SCORM consiste principalmente en un archivo xhtml que contiene el formulario y que utiliza Jquery-UI para los widgets a utilizar.
  * Los paquetes SCORM deben ser autocontenidos (sin usar componentes externos al paquete), por lo que la versión de Jquery y los gráficos asociados van encapsulados.
* BD en MySQL con una tabla para cada encuesta.
* Archivo PHP en servidor que recibe los datos de la actividad SCORM mediante un POST y tras procesarlos los graba en la BD.
  * El archivo PHP no comprueba el origen de los datos.
  * Hay un archivo PHP diferente para cada encuesta.
* Configuración del servidor web Apache que deshabilita los logs para el directorio del archivo PHP y para la actividad SCORM.


###5.1.2. Cuestionarios y tests

* Interfaz:
  * Web basado en PHP:
    * Almacenamiento en BD.
    * ¿Almacenamiento en localStorage?
  * ¿Web basado en NodeJS?
* Tal vez se pueda extender TCExam para soportar las características que queremos:
  * ¿Se podría conectar con Moodle a través de un LTI/VLE (o como sea)?
  * Conexión con los usuarios de Moodle a través de CAS, LDAP o RADIUS.
  * Exportación en TCExam del cuestionario/test en formato SCORM:
    * Resuelve bastantes problemas, pero hay que estudiar el modo de calificar las preguntas cortas.
* Formatos de importación:
  * CSV / XLS
  * ¿FreeMind/FreePlane?
    * ¿Tiene FreePlane soporte de plugins?
  * ¿Formato .gift?
* Formatos de exportación:
  * CSV / XLS
  * ¿SCORM?
  * ¿Importación directa a Moodle?
  * PDF (pasar examen a papel y generar una plantilla de respuestas).
  * ¿Formato .gift?
  * ...


##5.2. Diseño detallado

*Todos los detalles de la solución propuesta.*

Estructura de los menús:

Página principal:

* Encuestas
  * Contenido
    * Editar preguntas
  * Parámetros
    * Editar parámetros
  * Generar
    * ¿Formato de generación?
* Cuestionarios/tests
  * Importar banco de preguntas
  * Exportar banco de preguntas
  * Banco de preguntas (actual)
    * Añadir pregunta
    * Consultar pregunta
    * Editar pregunta
    * Eliminar pregunta
