## 1. Instalacion
Axes es una forma fácil que provee a django de las herramientas necesarias para controlar los intentos de acceso a a la aplicación para el sistema de login del administrador y de los usuarios
**$ pip install django-axes**

## 2. Configuracion

Modificaciones necesarias
INSTALLED_APPS = (
    ...
    'axes',
    ...
)

AUTHENTICATION_BACKENDS = [

    'axes.backends.AxesModelBackend',

    ...
]

## 3. Problemas de cache
CACHES = {

    'default': {

        'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',

    },

    'axes_cache': {

        'BACKEND': 'django.core.cache.backends.dummy.DummyCache',

    }
}

## 4. Editar settings.py:

Debemos decir a AXES que use esta cache añadiendo **AXES_CACHE = 'axes_cache'**

## 5. Personaliza AXES
Puedes personalizar el funcionamiento de AXES desde setting.py


AXES_CACHE: El nombre de la caché para los ejes a utilizar. Defecto:'default'

AXES_FAILURE_LIMIT: El número de intentos de inicio de sesión permitidos antes de que se cree un registro para los inicios de sesión fallidos. Defecto:3

AXES_LOCK_OUT_AT_FAILURE: Después de que se exceda la cantidad de intentos de inicio de sesión permitidos, ¿debemos bloquear esta IP (y el agente de usuario opcional)? Defecto:True

AXES_USE_USER_AGENT: Si True, bloquear / iniciar sesión basado en una dirección IP Y un agente de usuario. Esto significa que las solicitudes de diferentes agentes de usuario, pero de la misma IP se tratan de manera diferente. Defecto:False

AXES_COOLOFF_TIME: Si se establece, define un período de inactividad después del cual se olvidarán los intentos de inicio de sesión fallidos. Se puede establecer en un objeto timedelta de python o en un entero. Si es un entero, se interpretará como un número de horas. Defecto:None

AXES_LOGGER: Si está configurado, especifica un mecanismo de registro para que lo utilicen los ejes. Defecto:'axes.watch_login'
AXES_LOCKOUT_TEMPLATE: Si está configurado, especifica una plantilla para renderizar cuando un usuario está bloqueado. La plantilla recibe cooloff_time y failure_limit como variables de contexto. Defecto:None

AXES_LOCKOUT_URL: Si está configurado, especifica una URL para redirigir al bloqueo. Si se configuran 

AXES_LOCKOUT_TEMPLATE y AXES_LOCKOUT_URL, se utilizará la plantilla. Defecto:None

AXES_VERBOSE: Si True, verás un poco más de registro para los ejes. Defecto:True

AXES_USERNAME_FORM_FIELD: el nombre del campo de formulario que contiene los nombres de usuario de sus usuarios. 
Defecto:username

AXES_USERNAME_CALLABLE: Una función llamable que toma uno o dos argumentos: AXES_USERNAME_CALLABLE(request)o . El es un HttpRequest como objeto y el es un diccionario como objeto. son los que se pasaron a Django en el flujo de inicio de sesión. Si no se proporciona ninguna función, axes obtiene el nombre de usuario de o los diccionarios basados ​​en . 
Defecto:

AXES_USERNAME_CALLABLE(request, credentials)requestcredentialscredentialsauthenticate()credentialsrequest.POSTAXES_USERNAME_FORM_FIELDNone

AXES_PASSWORD_FORM_FIELD: el nombre del campo de formulario o credenciales que contiene la contraseña de su usuario. Defecto:password

AXES_LOCK_OUT_BY_COMBINATION_USER_AND_IP: Si Trueimpide el inicio de sesión desde IP bajo un usuario en particular si se ha excedido el límite de intentos, de lo contrario, el bloqueo se basa en IP. Defecto:False

AXES_ONLY_USER_FAILURES: Si Truesolo los bloqueos se basan en la identificación del usuario y nunca se bloquean por IP si se exceden los intentos, de lo contrario, utilice la IP existente y la lógica de bloqueo del usuarioFalse

AXES_NEVER_LOCKOUT_WHITELIST: Si True, los usuarios siempre pueden iniciar sesión desde direcciones IP en la lista blanca. Defecto:False

AXES_IP_WHITELIST: Es imposible incluir en una lista blanca las direcciones IP. Por ejemplo: . Defecto:AXES_IP_WHITELIST = ['0.0.0.0']None

AXES_DISABLE_ACCESS_LOG: Si True, deshabilita todo el registro de acceso, la interfaz de administración estará vacía. Defecto:False

AXES_DISABLE_SUCCESS_ACCESS_LOG: Si los Trueinicios de sesión correctos no se registrarán, el registro de acceso que se muestra en la interfaz de administración solo mostrará los intentos de inicio de sesión fallidos. Defecto:False

AXES_RESET_ON_SUCCESS: Si True, un inicio de sesión exitoso restablecerá el número de inicios de sesión fallidos. Defecto:False
