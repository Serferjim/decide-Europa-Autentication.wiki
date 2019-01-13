## 1. La reusabilidad

Requiere mucho trabajo diseñar, crear, probar y mantener una aplicación web. Muchos proyectos de Python y Django comparten problemas comunes.

## 2. Instalación previa

Vamos a utilizar setuptools para generar nuestro paquete instalable
**pip install setuptools**

## 3. Empaquetar la app

Se ha generado el archivo README.rst con una descripción del funcionamiento de la app authentication

Se ha generado el archivo setup.py que proporciona al sistema información detallada sobre cómo compilar e instalar la aplicación.

Para incluir archivos adicionales, como plantillas, se ha generado un archivo MANIFEST.in

Generamos el paquete en el directorio dist:
**python setup.py sdist**

## 4. Usar el paquete

**pip install --user appName.tar.gz**