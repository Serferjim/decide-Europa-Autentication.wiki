# Decide Europa Autentication
## Resumen
En este proyecto se han realizado diversos cambios sobre el módulo de autenticación del proyecto decide relacionados con los conceptos de login y registro de los usuarios al sistema. La primera parte se ha implementado para dar algo más de seguridad al proyecto y la segunda para no sobrecargar a los administradores del sistema a la hora de introducir nuevos usuarios en la aplicación. Para éste proyecto se ha implementado un registro de usuario, una activación de cuenta y la autenticación en dos pasos mediante código.

## Introducción y contexto
A día de hoy, la seguridad es un aspecto fundamental en internet, sobre todo si se tratan datos sensibles como, es en este caso, el voto electrónico, de vital importancia que se use un sistema que no manipule las votaciones realizadas. Para este proyecto, se ha decidido implementar una funcionalidad que permita a un usuario crear una cuenta propia sin necesidad de contactar con un administrador del sistema para ello. Además, las cuentas recién creadas no estarán operativas hasta que se activen mediante un código de activación enviado vía email. También se ha elaborado un sistema de login en dos pasos para evitar posibles robos de cuentas e incidencias similares. Relacionada con ésta última, se ha establecido un límite de intentos de login antes de que la cuenta se bloquee temporalmente.

## Descripción del sistema
Decide Europa es una aplicación web destinada a realizar votaciones mediante voto electrónico programada en Python utilizando el framework de desarrollo Django. El proyecto está dividido en distintos módulos, cada uno de ellos con una funcionalidad específica:
* Base: implementa las funcionalidades comunes, similar a una librería.
* Authentication: módulo encargado de la autenticación de los usuarios.
* Census: se encarga de guardar quién puede votar y quién ha votado.
* Voting: en este módulo se definen aspectos relacionados con las votaciones como las preguntas, las opciones y el tipo de votación.
* Cabina: se encarga de la interfaz donde los votantes emiten sus votos.
* Mixnet: es el encargado de la parte criptográfica del sistema.
* Postprocesado: este módulo realiza el recuento de los votos y genera un resultado de cada votación.
* Visualizer: se encarga de visualizar los resultados emitidos por Postprocesado.

En este proyecto, trabajamos sobre el módulo de Authentication. Los cambios introducidos en este módulo son los siguientes:

* Registro de usuario
  * Para esta funcionalidad también se ha implementado un sistema por el cual la cuenta no se activa hasta que se introduce en la plataforma un código enviado por email.
* Una vista de login propia para los usuarios
  * Para esta funcionalidad también se ha implementado un sistema que bloquee la cuenta durante unos segundos en caso de que se realicen varios intentos de login fallidos.
* Autenticación en dos pasos
  * Esta funcionalidad hace que loguearse en la aplicación requiera de la introducción de un código enviado al email del usuario, el login de admin no se ve afectado por esta modificación.
* El módulo de Mixnet solicitó que los métodos implementados en sus modificaciones sólo pudiesen acceder los usuarios que estuviesen logueados en la aplicación. Debido a graves problemas técnicos durante la integración entre módulos esta modificación finalmente no se realizó.

Además de estas modificaciones se ha trabajado en una navegabilidad del sistema sencilla y en el estilo CSS de la aplicación.

## Planificación del proyecto
Para este trabajo, se ha realizado una repartición de tareas acorde a la implicación de los miembros del equipo en el proyecto, dichas ponderaciones son las siguientes:
* [Campos Romero, Miguel](https://github.com/mjack3) 65%
* [Fernández Jiménez, Sergio](https://github.com/Serferjim) 55%
* [Intriago Ponce, Jhosue Ider](https://github.com/jhointpon) 65%
* [Lopez Carnicer, Jose Manuel](https://github.com/McAllisterDTur) 65%
* [Pino Jiménez, Pablo](https://github.com/Pablo-Pino) 70%

Para ver en más detalle cómo se han repartido las tareas en el proyecto véase el [Tablero Kanbam](https://github.com/Serferjim/decide-Europa-Autentication/projects/1) del equipo alojado en éste mismo repositorio. Para conocer cómo se ha realizado dicho reparto puede consultarse en la segunda sección de la página de [Gestión de Incidencias](https://github.com/Serferjim/decide-Europa-Autentication/wiki/Gesti%C3%B3n-de-Incidencias) alojada en ésta wiki.

## Entorno de desarrollo
En éste proyecto hemos utilizado el siguiente entorno de desarrollo:
* SO: [Ubuntu](https://www.ubuntu.com/download/desktop)
* Lenguaje de Programación: [Python 3.6](https://www.python.org/downloads/)
* IDE: [Pycharm Professional](https://www.jetbrains.com/pycharm/download/#section=linux)
* Framework: [Django 2.0](https://www.djangoproject.com/)

Para instalar el sistema operativo Ubuntu se han seguido los pasos de [esta guía.](https://tutorials.ubuntu.com/tutorial/tutorial-install-ubuntu-desktop?_ga=2.53747183.657990604.1547142104-1612985452.1547142104#0)

Para instalar Python en el sistema operativo se ha seguido los pasos recomendados por Ubuntu. ( [Link](http://ubuntuhandbook.org/index.php/2017/07/install-python-3-6-1-in-ubuntu-16-04-lts/) )

Para la instalación del IDE Pycharm, se ha descargado el archivo correspondiente de la página mencionada arriba. Después se ha descomprimido dicho archivo. Para ejecutar el IDE basta con abrir una terminal, navegar a la carpeta `bin` dentro de la carpeta descomprimida anteriormente y ejecutar el siguiente comando:
`./pycharm.sh`
Una vez hecho esto, será necesario crear un entorno virtual para Pycharm, para ello seguimos los siguientes pasos:
1. Una vez abierto el proyecto, accedemos al menú "File>Settings".
1. Se nos abrirá una pestaña nueva. En caso de que no halla ninguno creado por defecto deberemos pulsar en el símbolo del engranaje que se muestra en la parte superior derecha y seleccionaremos la opción "Add".
1. Tras ello, se abrirá una última ventana en la que tendremos que pulsar sobre "Virtualenv Enviroiment".
1. Por último, elegiremos la ubicación donde deseamos crear el entorno virtual y pulsaremos el botón "OK" salvo que queramos especificar alguna configuración adicional.

Tras seguir estos pasos, bastará con abrir el proyecto Decide y seleccionar en el menú "Settings" el entorno virtual previamente creado y abrir un archivo de Python cualquiera. Pycharm debería mostrar un pequeño mensaje en color amarillo en la parte superior del editor indicando que se ha detectado el archivo "requirements.txt" y si queremos instalar las librerías descritas en él. Pulsando en la opción de "Install" Pycharm se encargará sólo de buscar e instalar las librerías en el entorno virtual que habíamos creado con anterioridad.
En caso de que no se muestre el mensaje anterior, habrá que navegar desde la consola de Pycharm hasta la carpeta donde se encuentra el archivo "requirements.txt" y ejecutar el siguiente comando:
`pip install -r requirements.txt`

# Gestión de Incidencias
El proceso de gestión de incidencias internas del equipo de desarrollo se explica detalladamente en este [enlace](https://github.com/Serferjim/decide-Europa-Autentication/wiki/Gesti%C3%B3n-de-Incidencias).
Para la gestión de incidencias provenientes de otro módulo de Decide se publicará una Issue primero en el fork de la organización creada para labores de organización de Decide-Europa, posteriormente se procede a crear una Issue en el repositorio propio del equipo siguiendo el procedimiento anterior. [Enlace a las incidencias de Decide-Europa](https://github.com/decide-europa/decide-europa/issues).

# Gestión de la Depuración
## Gestión del código
Para este apartado se ha desarrollado el siguiente procedimiento descrito en este [enlace](https://github.com/Serferjim/decide-Europa-Autentication/wiki/Gesti%C3%B3n-del-c%C3%B3digo).

## Gestión de la construcción e integración continua
Para la integración continua del proyecto se ha utilizado la herramienta [Travis CI](https://travis-ci.org/) para ejecutar las pruebas pertinentes al proyecto. Para más detalle sobre la configuración de este proyecto consultar este [enlace](https://github.com/Serferjim/decide-Europa-Autentication/wiki/Construcci%C3%B3n-e-Integraci%C3%B3n-Cont%C3%ADnua).
## Gestión de liberaciones, despliegue y entregas
Para desplegar la aplicación se ha planteado utilizar la herramienta Heroku. Sin embargo, debido a problemas que fuimos incapaces de resolver la aplicación se desplegaba pero no funcionaban ni las funcionalidades del proyecto base de Decide. Respecto a la generación de entregables, se nos llamó la atención en el Milestone 2, por lo que sólo existe un entregable ejecutable para todo el proyecto siendo la última versión del mismo.
Para ver el proceso de cómo se ha generado el entregable ver el siguiente [enlace](https://github.com/Serferjim/decide-Europa-Autentication/wiki/Informe:-Hacer-a-la-app-Authentication-reusable-en-otros-proyectos). Una vez generado el entregable se procederá a realizar una release utilizando la herramienta de GitHub para ello.

EL nombrado de los entregables se realizará de la siguiente forma "Decide-Europa-Authentication_v.X.Y", donde X corresponde a la versión del entregable e Y a la subversión del mismo.

Dada la naturaleza del proyecto, consideramos que la mejor licencia a elegir es la conocida como Copyleft.
## Mapa de herramientas
![404](https://drive.google.com/uc?id=1h9yoZMkY_nAl_eBrkjQbQR2uaFD3yWjU) 
> Imagen 1: Mapa de herramientas.

Como puede observarse, las herramientas integradas para el desarrollo de este proyecto son Travis CI, GitHub, Heroku, Python y Django.

* Travis CI: es la herramienta encargada de gestionar la construcción continúa, cada vez que se hace un push al repositorio de GitHub, contruye automáticamente un entorno virtual y prueba todos los tests que halla programados en la aplicación.
* GitHub: utilizada para la gestión del código fuente y como herramienta de planificación del proyecto.
* Heroku: es la herramienta encargada del despliegue de la aplicación de Decide.
* Python y Django: son el lenguaje de programación y framework elegidos para el desarrollo de este proyecto.
## Ejercicio de propuesta de cambio
Para el ejemplo de propuesta de cambio se muestra el correspondiente a la Issue [#9: Login mediante email](https://github.com/Serferjim/decide-Europa-Autentication/issues/9) en la cual se implementa la autenticación en dos pasos mediante el envío de un código por correo que deberá ser introducido el la página antes de hacer login. El informe correspondiente es [éste](https://github.com/Serferjim/decide-Europa-Autentication/wiki/Informe:-Registro-y-Autenticaci%C3%B3n-en-2-pasos).
## Conclusiones y trabajo futuro
En este trabajo hemos aprendido ha utilizar diversas herramientas que se suelen usar en un entorno laboral real cómo GitHub, Travis y Heroku. También hemos sido conscientes de la dificultad a la hora de coordinarnos con otros grupos e incluso entre nosotros debido a pequeños desentendidos en los cambios propuestos. Además, debido a que tratamos de integrar todo el trabajo realizado en una sola subida al repositorio de la organización nos hemos dado cuenta de lo complicado que es resolver los conflictos tan grandes que surgieron a la hora de intentar integrar los cambios, que finalmente no conseguimos resolver y decidimos abandonar la integración con otros submódulos.

Como trabajo futuro se plantea implementar las funcionalidades de las Issues cerradas por falta de tiempo.
A saber:
* [#35 Autenticación mediante Telegram](https://github.com/Serferjim/decide-Europa-Autentication/issues/35)
* [#34 Autenticación mediante Redes Sociales](https://github.com/Serferjim/decide-Europa-Autentication/issues/34)
* [#33 Autenticación mediante Gmail](https://github.com/Serferjim/decide-Europa-Autentication/issues/33)
* [#32 Autenticación mediante certificado](https://github.com/Serferjim/decide-Europa-Autentication/issues/32)