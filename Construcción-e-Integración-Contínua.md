## Información general
Para el correcto uso de Travis se ha utilizado el archivo `.travis.yml` que contiene el siguiente código:
```
language: python

python: 
- "3.6"
env: 
- DJANGO=2.0 DB=postgres

before_install: 
- cd decide
install: 
- pip install -r ../requirements.txt
script: 
- python manage.py test
services:
  - postgresql
addons:
  postgresql: "9.6"
global:
  - PGPORT=5432

before_script:
 - cp local_settings.travis.py local_settings.py
 - psql -c "create user decide with password 'decide'" 
 - psql -c "create database decide owner decide"
 - python manage.py makemigrations
 - python manage.py migrate
```
## Estado de las ramas principales del proyecto
Ha continuación se muestra el estado de los estados de Travis CI para cada una de las ramas principales del repositorio:
### Ramas Principales

| Branch        | Status           |
| ------------- |:-------------:|
| master        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=master)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|
| integration        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=master)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|

### Ramas de trabajo:
| Branch        | Status           |
| ------------- |:-------------:|
| serferjim        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=serferjim)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|
| integration        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=master)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|
| joslopcar        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=joslopcar)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|
| jhointpon        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=jhointpon)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|
| pablo        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=pablo)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|
| testmigcamrom1        |[![Build Status](https://travis-ci.org/Serferjim/decide-Europa-Autentication.svg?branch=testmigcamrom1)](https://travis-ci.org/Serferjim/decide-Europa-Autentication)|

Para ver más información sobre ellas ver:

https://travis-ci.org/Serferjim/decide-Europa-Autentication/branches