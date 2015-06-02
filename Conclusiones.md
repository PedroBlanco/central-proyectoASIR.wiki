#8. Conclusiones

> **TODO**

##8.1. Grado de consecución de objetivos

> **TODO**: *Para cada objetivo, grado de consecución (totalmente terminado, parcialmente realizado, no abordado, no implementado...) y justificación en caso de que no esté totalmente terminado.*

##8.2. Problemas encontrados

> **TODO**: *Descripción de los principales problemas encontrados, las soluciones propuestas y la solución adoptada, justifcando su elección.*

* La dificultad de estimación del coste de ciertas características impidió una correcta temporalización de las tareas.
  * p.e. la implementación de la gestión mejorada de las pestañas y preguntas en el paso "Definir preguntas" requirió de un esfuerzo y tiempo extras, debido a la complejidad de la interconexión entre componentes. El resultado, aunque satisfactorio, no justifica completamente los recursos invertidos.
* El uso de diversos lenguajes y tecnologías a diferentes capas exige un gran esfuerzo de diseño e introduce una complejidad adicional tanto al hacer modificaciones como al modularizar los componentes y dividir las tareas.
  * El script en PHP usa plantillas Smarty para mostrar de forma condicional y parametrizada componentes HTML y JavaScript, por lo que para modificar el comportamiento de un aspecto de diseño hay que tener claro su relación con las plantillas. En algunos casos hubo que modificar el comportamiento del script PHP, lo que se tradujo en una cascada de modificaciones en el resto de niveles. Los ahorros en un nivel conllevan el aumento de complejidad en otros.

##8.3. Futuras mejoras

> **TODO**: *Posibilidades de ampliación o mejora del proyecto.*

* Exportación de los datos en formatos específicos para su análisis estadístico.
* Ampliación del tipo de preguntas utilizadas.
* Sistema de intercambio de preguntas y configuraciones entre usuarios (sin tener que exportar/importar).
