## 1. Aplicacion de autenticacion de django
Para usar la authaplicación necesitamos agregarla a nuestro urls.py

from django.urls import path, include # new

urlpatterns = [
    ...
    path('/', include('django.contrib.auth.urls')), # new
]

## 2. Página de inicio de sesion

Django por defecto buscará dentro de una carpeta de plantillas llamada registration para plantillas de autenticación. La plantilla de inicio de sesión se llama login.html

TEMPLATES = [
    {
        ...
        'DIRS': [os.path.join(BASE_DIR, 'templates')],
        ...
    },

## 3. Logout

suficiente con proporcional el enlace **url 'logout'** e indicar a donde redireccionar con REDIRECT_URL_LOGOUT desde setting.py
