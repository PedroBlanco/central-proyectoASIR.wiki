#5. Diseño

##5.1. Diseño general

El proyecto base del cual partimos tiene la siguiente estructura:

* Formulario HTML para introducir los parámetros de la encuesta.
* Script PHP que recibe los parámetros y genera los siguientes archivos:
  * Paquete SCORM con un conjunto y estructura fijos de preguntas.
  * Archivos SQL con la definición de la base de datos y del usuario necesario para el acceso.
  * Script PHP receptor de los datos de la encuesta.

La apariencia del formulario PHP es muy simple, sin apenas control de errores. Tampoco tiene flexibilidad alguna en cuanto a la definición de la encuesta, pues las preguntas y la forma de estructurarlas no puede editarse.

A continuación vamos a definir las líneas generales de mejora y desarrollo de nuevas funcionalidades:

* Interfaz del generador:
  * Aplicación de principos de diseño *responsive*.
  * Capacidad de personalización de la estructura y las preguntas que componen la encuesta mediante el interfaz.
  * Mejora estética del interfaz mediante un diseño moderno y atractivo.
  * Ayuda contextual y mensajes de retroalimentación útiles.
  * Posibilidad de reutilización de configuraciones y encuestas por el mismo usuari, permitiendo la exportación e importación de las mismas.
* Modelo de datos:
  * Definición de un modelo de datos portable, al margen de que exista una plataforma de referencia.
  * Diseño documentado y compatible para facilitar la interconexión con otros sistemas.
* Documentación:
  * Diseño y elaboración de un manual de usuario basado en historias de usuario.
  * Análisis detallado de requerimientos y del proceso de instalación.
  * Listado exhaustivo de características implementadas junto con posibles peculiaridades a tener en cuenta.
  * Recomendaciones de configuración del paquete SCORM en Moodle como plataforma de referencia.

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
