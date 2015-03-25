# Aplicación para gestionar los bancos de preguntas de Moodle
## Concepto
Aplicación que nos permita gestionar los bancos de preguntas de Moodle mediante las siguientes operaciones:
* Gestión de preguntas
 * Crear
 * Modificar
 * Validar/Corregir
   * p.e. comprobar porcentajes
* Gestión de grupos de preguntas
 * Mover/copiar preguntas entre grupos diferentes

## Propuestas de implementación
Las siguientes propuestas de implementación comparten algunos aspectos (p.e. uso de javascript), por lo que se podría estudiar el desarrollo de componentes comunes.

### Propuesta 1: Extensión de Google Chrome
La aplicación podría ser una extensión de Google Chrome con almacenamiento sincronizado con Google Sync.

#### Recursos
http://www.phase2technology.com/blog/so-you-want-to-build-a-chrome-extension/

### Propuesta 2: Aplicación en Node.js
La aplicación podría implementarse mediante un Node.js, teniendo soporte multiusuario y posibilidad de compartir bancos de preguntas.
