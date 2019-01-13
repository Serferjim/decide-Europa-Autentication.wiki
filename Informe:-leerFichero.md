# Lectura de ficheros

### Motivaciones

El propósito de este código, es el de mejorar la seguridad de la aplicación, para impedir la publicación de información sensible para el correcto funcionamiento de "decide-Europa-Autentication", dicha información en principio, son el usuario y contraseña del correo usado para el envío automático de correos tanto para la activación de las cuentas registradas como para el doble factor de autenticación.


### FLUJO DE DATOS

Al registrarse el usuario o loguearse en la aplicación, se realiza el proceso correspondiente a dicho proceso, se genera el código que se va a enviar mediante email y se guarda un objeto de tipo TwoStepsAuth, que almacena la petición de activación, es decir, almacena tanto el usuario que ha realizado la petición como el código que se ha enviado al usuario para poder activar su cuenta. Dicho correo se envía accediendo a decide/decide/settings.py, donde se encuentra la información necesaria para el uso del correo.

### DETALLES DE LA IMPLEMENTACIÓN

En settings.py, se importa leerFichero.py y se usa la función "ficheroCorreoContrasena()", que devuelve dos listas, una de correos y otra de contraseñas, de las cuales, la posición [0], está reservada para el doble factor de autenticación.
Dichos email y contraseña, se usan en:
**EMAIL_HOST_USER** y **EMAIL_HOST_PASSWORD**


