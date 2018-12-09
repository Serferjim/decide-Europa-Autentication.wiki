Para el despliegue de nuestro proyecto en docker, se han realizado varias modificaciones en función de si se desea desplegar el proyecto con el que estamos desarrollando en local o el desplegado en la rama master de nuestro proyecto.

Si desea desplegar en su docker la rama master de su repositorio, solo necesita cambiar el archivo Dockerfile y modificar el git clone por el repositorio que desee usar.

RUN git clone https://github.com/...

Para el despliegue del proyecto en local, debe realizar una copia de todos los archivos imcluidos en la carpeta docker, copiarlos en el directorio raíz y modificar la dirección del git clone a:

ADD ./

