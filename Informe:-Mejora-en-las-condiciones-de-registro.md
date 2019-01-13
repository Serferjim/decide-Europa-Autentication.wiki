Este informe trata sobre la Issue #12

## ¿Dónde se encuentra el cambio?
El cambio puede observarse en el archivo views.py, en el método form_valid de la clase RegisterUserView.

## ¿En qué consiste el cambio?
Para mejorar las condiciones de registro se han añadido comprobaciones en backend del formulario, impidiendo que una llamada directa al método permita introducir datos erróneos para el registro de usuario.