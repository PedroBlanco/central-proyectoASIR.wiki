#3. Estudio previo

##3.1. Estado actual

En la amplia mayoría de los cursos on-line y en gran cantidad de cursos presenciales y semi-presenciales se busca mejorar la calidad de la formación impartida mediante mecanismos de evaluación del curso, los materiales, la metodología, los docentes y demás aspectos. Entre otros mecanismos, se suele realizar una encuesta de satisfacción para que los alumnos evalúen los diferentes aspectos del curso, con el fin de captar la opinión de quienes han recibido el curso y promover la mejora de la experiencia y del aprendizaje.

Concretamente, podemos tomar como ejemplo los cursos de teleformación subvencionados por el Instituto Andaluz de Administración Pública. En ellos es necesario que los alumnos rellenen un cuestionario de evaluación de la actividad formativa, que debe además ser anónimo. Su redacción y entrega se realiza en la sesión final presencial del curso, en la que también se realiza una prueba de evaluación final. El responsable del curso debe a su vez entregar los datos de esos cuestionarios al finalizar el curso con la memoria del mismo.

La prueba de evaluación es obligatoriamente presencial y debe hacerse en un aula con suficientes ordenadores con conexión a la plataforma de teleformación. La prueba de evaluación suele consistir en una actividad incluida en la plataforma de teleformación sólo disponible mediante una contraseña, por lo que la presencia física de los alumnos está asegurada. Después de realizar el examen en los ordenadores del aula los alumnos rellenan el cuestionario en papel y lo entregan al responsable del examen. Por tanto, habilitando un sistema de encuestas on-line integrado en la plataforma de teleformación se automatizaría el trabajo de grabación de los datos de las encuestas de satisfacción y la elaboración de los informes exigidos por organismo que supervisa el curso.

Este proyecto parte de la base de un sistema utilizado en el escenario descrito para sustituir las encuesta anónimas en papel y que cumple sus objetivos básicos. El objetivo es introducir varias mejoras y características adicionales para ampliar su utilidad y campo de aplicación.

Analizando el punto de partida, el sistema actual consiste en un formulario hecho en HTML, encapsulado en paquete SCORM. Este paquete se añade como actividad en la plataforma de teleformación al curso en cuestión y se configura de la siguiente manera:

* Contraseña de acceso.
* Período de acceso restringido igual al de la evaluación final.
* Límite de intentos de realización de la actividad por alumno: 1.

El formulario HTML transmite los datos a un script PHP en el mismo servidor que a su vez los graba en una base de datos.

La generación de los paquetes de encuestas es complicada y debe hacerse de forma manual, pues cada curso (y cada grupo del que queremos un resultado agregado por separado) necesita un paquete configurado sólo para él, pero cumple los objetivos básicos de automatización,  anonimato y control de acceso.

La versión funcional que se describe ha sido usada en producción en varias ediciones de cursos (todos ellos usando la plataforma Moodle), en varios de los cuales los alumnos debía separarse en grupos de Andalucía Occidental y Andalucía Oriental a efectos de estadísticas, por lo que se definió una actividad para cada grupo, cada una con un paquete configurado de forma diferente. Aquí vemos un ejemplo de la poca flexibilidad del proceso, puesto que hubo que generar y probar por separado encuestas con muchos datos en común.

##3.2. Estudio de soluciones existentes

La necesidad de la evaluación de las acciones formativas es común a todas las formas de formación, por lo que la realización de encuestas anónimas de satisfacción y valoración se encuentra presente de forma uniforme en la totalidad de los cursos de teleformación. La realización de dichas encuestas se ejecuta normalmente una vez ya ha finalizado el curso en cuestión.

Podemos distinguir entre aquellos sistemas implementados directamente por la entidad que ha impartido el curso y aquellas entidades sin relación directa con la acción formativa y que ofrecen encuestas anónimas de carácter genérico a las anteriores. En el primer caso, además debemos tener en cuenta los sistemas diseñados a medida y las instalaciones de paquetes de software como los siguientes:
* https://www.limesurvey.org/

Entre las entidades que han puesto en marcha sus propios sistemas de encuestas podemos encontrar:
* IAAP: https://ws168.juntadeandalucia.es/encuestas/

La principal ventaja de implantar un sistema propio, tanto a medida como mediante un paquete de software ya desarrollado es el control sobre los datos y el uso de recursos propios, por lo que puede ser una buena forma de evitar gastos en la contratación de entidades externas.

Por otra parte, muchas entidades prefieren no invertir sus recursos en implantar sus propios sistemas de encuestas, por lo que "subcontratan" la realización de las mismas a empresas que ofrecen este servidio de forma profesional.

Entre las entidades que ofrecen servicios de encuestas a terceros están:
* https://es.surveymonkey.com/
* http://www.qualtrics.com/
* http://www.surveygizmo.com/

Todas estas entidades compiten entre sí para ofrecer el producto en factores clave como:
* Facilidad de diseño y de uso de las encuestas.
* Posibilidades de conexión con los sistemas de la entidad.
* Gestión de la información generada.

A los anteriores factores que son percibidos como ventajas que estas entidades potencian, hay que añadir que la entidad formadora no tiene invertir recursos propios más allá de la definición de las encuestas y el análisis de resultados.

Los principales inconvenientes son el coste de estas soluciones, la falta de control sobre la implementación y ejecución (disminuida por la capacidad de personalización de los sistemas mencionados) y sobre los datos generados, ya que en algunos casos puede existir normativa que exija que todas las partes de la acción formativa debe ser ejecutada por la entidad que la imparte.

De entre todos los sistemas descritos, hay que destacar LimeSurvey, puesto que es el único sistema que potencialmente cubre las necesidades que se presentaron en el apartado anterior. Por otra parte, en el momento de la implementación del sistema del que partimos, se descartó usarlo pues no era posible la integración con el sistema existente y el cumplimiento de la normativa a seguir.

Dada la carencia de Moodle en el ámbito de las encuestas anónimas, se decidió desarrollar un sistema propio que cumpliera con los requisitos impuestos, tanto técnicos como normativos.

##3.3. Estudio de soluciones propuestas

1. Aparte del método manual, existe una aplicación web sencilla utilizada en producción, para ejecutar en local (sin control de acceso de usuario) y que permite la generación del paquetes SCORM y del resto de los archivos necesarios para el uso y despliegue de la encuesta. Tras un (ligero) proceso de limpieza, está disponible en el siguiente repositorio:
   * https://github.com/PedroBlanco/scorm-encuesta
2. Como prueba de concepto y experimentación con diferentes tecnologías, existe una versión en desarrollo del generador de encuestas, basado en los mismos principios y conceptos, pero por ahora menos funcional:
   * https://github.com/PedroBlanco/generator-yo-scorm-encuesta
