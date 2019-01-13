# DESPLIEGUE EN HEROKU

### PROBLEMAS DEL DESPLIEGUE

El equipo, aunque ha sido capaz de desplegar la aplicación en la plataforma [Heroku](https://www.heroku.com/), no ha conseguido que la aplicación funcione como estaba prevista, con múltiples errores que no se han podido solucionar por falta de tiempo y conocimientos.

### ERRORES CRÍTICOS

El principal error al que nos hemos enfrentado, es el hecho de que la plataforma sea capaz de hacer login o registrar a usuarios en la aplicación, errores producidos por la incompatibilidad de la forma en la que está implementado el código, el cuál funciona en local, en contra posición con el de la plataforma.

# AUTOMATIZACIÓN DEL DESPLIEGUE

El despliegue automático recomendado por la [documentación de Heroku](https://devcenter.heroku.com/articles/github-integration), es mediante la unión al repositorio de código [GitHub](https://github.com/), de tal forma que se pueda configurar para que en cada push a cierta rama, si este pasa los test de Travis, realice un despliegue automático en la plataforma.

Este tipo de despliegue, no es seguro para la implementación de la autenticación en 2 pasos, tal y como la tenemos implementada, ya que obligaría a mantener público el fichero de configuración del email usado para emitir los mensajes.

La creación de un script de despliegue en la plataforma o el despliegue manual, también produce fallos, al necesitar de acceso a información de Google que impide a Heroku conectarse al correo para emitir los mensajes.