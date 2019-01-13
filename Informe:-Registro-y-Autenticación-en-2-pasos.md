# REGISTRO DE USUARIO

### EXPERIENCIA DE USUARIO

Para registrarse, el usuario accede a la URL host:port/authentication/register/, en la que le aparecerá un formulario en el que podrá solicitar el registro dando su nombre, apellido, email e insertando un nombre de usuario y una contraseña. Si ha dado unos datos válidos, se creará la cuenta del usuario y se le enviará un correo con un código para la activación de su cuenta.

Una vez en la página de activación, ubicada en la URL host:port/authentication/activate-account/, aparece un formulario que el usuario puede usar para activar su cuenta. Para activarla, el usuario debe dar el nombre de usuario de su cuenta, la contraseña y el código de activación que ha recibido mediante correo. Si ha dado unos datos correctos, entonces el sistema marcará la cuenta del usuario como activa y lista para usar.

### FLUJO DE DATOS

Al registrarse el usuario, se comprueba que ambos campos de contraseña coinciden y se hashea la contraseña. Posteriormente, se crea el usuario, se genera el código que se va a enviar mediante email y se guarda un objeto de tipo TwoStepsAuth, que almacena la petición de activación, es decir, almacena tanto el usuario que ha realizado la petición como el código que se ha enviado al usuario para poder activar su cuenta. También crea un objeto de tipo UserStatus que relaciona el usuario con su estado en la aplicación, e indica si la cuenta del usuario está disponible o no.

Cuando el usuario activa su cuenta, primero se comprueba que la cuenta introducida existe y que el estado del usuario es ‘recientemente registrado’. Posteriormente, se elimina la petición de activación correspondiente y se cambia el estado de la cuenta del usuario a ‘activa’.



# AUTENTICACIÓN DE USUARIO

### EXPERIENCIA DE USUARIO

Para autenticarse en el sistema, el usuario debe acceder a la URL host:port/authentication/request-auth-email-code/, en la que dispondrá de un formulario que le pedirá tanto su nombre como su contraseña. En el caso de que la cuenta dada sea válida, se enviará al propietario de la cuenta un email con un código que podrá usar para autenticarse en el sistema. Si todo ha salido bien, se le manda al usuario un correo con el código.

Tras esto, el usuario puede acceder al formulario de login mediante la URL host:port/authentication/login-auth-email/, en el que proporcionando su nombre de usuario, su contraseña y el código que ha recibido mediante correo, el usuario se puede autenticar y comenzar a usar el sistema.

Esta funcionalidad requiere que el usuario no esté autenticado en el sistema, por lo que en caso de estarlo, el usuario no podrá acceder a esta funcionalidad y se verá redirigido a una página de error.

### FLUJO DE DATOS

Al acceder a la URL de petición de autenticación, host:port/authentication/request-auth-email-code/, o enviar el correspondiente formulario, el sistema comprueba que el usuario no está autenticado mirando en las variables de sesión del usuario. La variable de sesión que mira es la variable ‘token’, que coincide con el código que genera el sistema al crear un token de autenticación para APIs. Al realizar la petición de autenticación, el sistema comprueba que la cuenta de usuario dada existe y está en estado ‘activa’. Después, se eliminan las peticiones de autenticación que el usuario haya realizado anteriormente y se crea una petición nueva. Por último, se envía un correo al usuario con el código para la autenticación.

Al acceder a la URL de autenticación, host:port/authentication/login-auth-email/, o enviar el correspondiente formulario, el sistema comprueba que el usuario no está autenticado mirando en las variables de sesión del usuario, de la misma forma que en el caso anterior. Al realizar la autenticación, el sistema comprueba que la cuenta de usuario dada existe y está en estado ‘activa’. Después, se elimina el token de autenticación que tuviera el usuario previamente, se sustituye por otro nuevo, y se elimina la solicitud de autenticación empleada. Una vez terminado este proceso, el sistema usa el código del token de autenticación para generar la variable de sesión ‘token’ del usuario.



# LOGOUT

### EXPERIENCIA DEL USUARIO

El usuario, al acceder a la página de logout del sistema se desautentica del mismo.

Si el usuario no está autenticado o su cuenta no está activa, el usuario será redirigido a una página de error si intenta desautenticarse.

### FLUJO DE DATOS

Al acceder a la URL de logout, host:port/authentication/logout-session/, el sistema comprueba que el usuario está autenticado mirando en las variables de sesión del usuario, al igual que en en la autenticación, y además comprueba que la cuenta del usuario esté activa. Tras esto, el sistema elimina el token de autenticación del usuario y elimina sus variables de sesión.





## DETALLES DE IMPLEMENTACIÓN Y CONFIGURACIÓN

Para que el sistema pudiera enviar los emails adecuadamente, se han debido de añadir parámetros adicionales, los cuales son:

**EMAIL_USE_TLS** -> debe aparecer como 'True'.

**EMAIL_HOST** -> indica el servidor de correo que se usa para enviar los emails. En este caso, es el servidor 'smtp.gmail.com', que se corresponde con el servicio de Gmail.

**EMAIL_PORT** -> debe ser 587.

**EMAIL_HOST_USER** -> El nombre de usuario empleado para la autenticación del emisor en el servidor de correo, Gmail en este caso. En la implementación dada se obtiene de un fichero 'emails.txt', mediante un script de Python llamado 'leerFichero.py'.

**EMAIL_HOST_PASSWORD** -> La contraseña empleada para la autenticación del emisor en el servidor de correo, Gmail en este caso. En la implementación dada se obtiene de un fichero 'emails.txt', mediante un script de Python llamado 'leerFichero.py'.

Adicionalmente, se han añadido los siguientes modelos de datos:

**TwoStepsAuth** -> registra las peticiones de activación de cuenta y las de autenticación en el sistema. Almacena tanto el usuario que ha realizado la petición como el código que se le envía al usuario mediante email para que pueda autenticarse o activar su cuenta.

**UserStatus** -> registra el estado de los usuarios en el sistema. Almacena tanto al usuario como a una cadena que indica su estado en el sistema. Los estados pueden ser, 'ACTIVE', 'RECENTLY_REGISTERED', o 'LOCKED'. 'ACTIVE' indica que se puede usar la cuenta, 'RECENTLY_REGISTERED' indica que la cuenta no se puede usar debido a que el usuario debe activarla, 'LOCKED' se reserva para indicar que la cuenta del usuario ha sido bloqueada por otro usuario.

También cabe destacar que, aunque al autenticarse un usuario se generan tanto un objeto de tipo Token como una variable de sesión, el sistema emplea la variable sesión para comprobar a qué secciones del sistema puede acceder el usuario.

Por último, los tests de esta funcionalidad no recogen el envío del email con el código debido a que daría problemas al ejecutarlos en Travis, al no poderse disponer de los datos de la cuenta de Gmail compartida por el equipo de trabajo en Travis por motivos de confidencialidad.