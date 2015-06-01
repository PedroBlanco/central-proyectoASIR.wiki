#1. Introducción

El objetivo principal de este proyecto es desarrollar un generador de encuestas anónimas para la plataforma de teleformación [Moodle], en forma de paquete SCORM.

Para entender el alcance del proyecto, vamos a definir y delimitar ciertos conceptos utilizados a lo largo de este documento:

Encuesta anónima
: Actividad cuya finalidad es obtener información de una población de sujetos encuestados sin revelar suficiente información como para identificar el origen individual de las respuestas. Su carácter anónimo favorece la sinceridad en las respuestas, evitando el miedo a represalias en caso de expresar opiniones negativas.

Sistema de Gestión de Aprendizaje / Plataforma de Teleformación / Learning Management System (LMS)
: Es un sistema (normalmente basado en un servidor web) que nos permite gestionar el proceso de aprendizaje de un colectivo, ya sea como apoyo a la enseñanza presencial, a la teleformación o algún punto intermedio.

Paquete SCORM
: Las siglas SCORM significan Sharable Content Object Reference Model (ver [SCORM 1.2 Specification]), lo que se puede traducir por Modelo de Referencia de Objetos de Contenido Compartible. Es un conjunto de estándares que definen un sistema (basado en la web) de Modelo de Agregación de Contenidos y un Entorno de Ejecución, con el fin de permitir el intercambio de  objetos pedagógicos entre sistemas de eLearning (Learning Management Systems). Vamos a usar la versión 1.2 del estándar [SCORM][SCORM 1.2 Specification] debido al soporte incompleto en [Moodle] de la versión más actualizada del estándar (SCORM 2004) y a la falta de características adicionales que resulten interesantes.

Receptor
: En este proyecto, entendemos como Receptor al componente que se encarga de recibir las respuestas de las diferentes ejecuciones del Paquete SCORM de Encuesta y grabar esas respuestas en la base de datos configurada a tal efecto. Concretamente será un archivo PHP situado en un directorio de un sevidor web Apache configurados el archivo y el servidor para no guardar registros de acceso a su dirección.

En resumen, podemos decir que el objetivo de este proyecto es habilitar la ejecución de encuestas anónimas desde un Sistema de Gestión del Aprendizaje, tomando como plataforma de referencia el sistema [Moodle].

[Moodle]: https://moodle.org/
[SCORM 1.2 Specification]: http://adlnet.gov/wp-content/uploads/2011/07/SCORM_1_2_pdf.zip
