## Configuracion necesaria

## decide-Europa-Autentication/setup.py con el contenido:

import os
from setuptools import find_packages, setup

with open(os.path.join(os.path.dirname(__file__), 'README.rst')) as readme:
    README = readme.read()

os.chdir(os.path.normpath(os.path.join(os.path.abspath(__file__), os.pardir)))

setup(
    name='decide-Europa-Autentication',
    version='0.1',
    packages=find_packages(),
    include_package_data=True,
    license='BSD License',  # example license
    description='A simple Django app to conduct Web-based polls.',
    long_description=README,
    url='https://www.example.com/',
    author='Your Name',
    author_email='yourname@example.com',
    classifiers=[
        'Environment :: Web Environment',
        'Framework :: Django',
        'Framework :: Django :: 2.0',  # replace "X.Y" as appropriate
        'Intended Audience :: Developers',
        'License :: OSI Approved :: BSD License',  # example license
        'Operating System :: OS Independent',
        'Programming Language :: Python',
        'Programming Language :: Python :: 3.5',
        'Programming Language :: Python :: 3.6',
        'Topic :: Internet :: WWW/HTTP',
        'Topic :: Internet :: WWW/HTTP :: Dynamic Content',
    ],
)

## decide-Europa-Autentication/MANIFEST.in con el contenido a añadir:

recursive-include authentication *

## Archivos recomendables a añadir:
-decide-Europa-Autentication/README.rst (con breve descripción de la app)

-decide-Europa-Autentication/LICENSE (con la que se considere oportuna)

esto archivos no se añadirán al script final si no se añaden en el  manifest:

recursive-include README.rst *

recursive-include LICENCE *

### EL SIGUIENTE COMANDO GENERA LA APP INSTALABLE 
python setup.py sdist

Esto crea un directorio llamado dist y crea su nuevo paquete,

### Para instalar el paquete:
pip install --user decide-Europa-Autentication-0.1.tar.gz




