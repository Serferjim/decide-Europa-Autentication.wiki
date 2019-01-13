Para el despliegue de nuestro proyecto en docker, se han realizado varias modificaciones en función de si se desea desplegar el proyecto con el que estamos desarrollando en local o el desplegado en la rama master de nuestro proyecto.

Si desea desplegar en su docker la rama master de su repositorio, solo necesita cambiar el archivo Dockerfile y modificar el git clone por el repositorio que desee usar.

RUN git clone https://github.com/...

Para el despliegue del proyecto en local, debe realizar una copia de todos los archivos imcluidos en la carpeta docker, copiarlos en el directorio raíz y modificar la dirección del git clone a:

ADD ./

#Despliegue automático

Para el despliegue automático de docker tanto en local como desde el repositorio, se ha desarrollado un script de python llamado Menú.py

<pre>El siguiente programa no tiene captura de errores, si se equivoca en alguna inserción de datos
se cerrará el menú y tendrá que empezar desde cero
------
Pulse el número de la opción a seleccionar
0 -&gt; Desplegar el proyecto local
1 -&gt; Desplegar en docker el proyecto local
2 -&gt; Desplegar en docker el proyecto de master de Decide-Europa-Autenticación
3 -&gt; Salir
</pre>

Dicho simple menú facilita el poder realizar el despliegue y las probar la aplicación de forma rápida y sencilla.

Para poder usar el menú, este se deberá encontrar en la raíz del proyecto y ser ejecudato por consola con la instrucción:

<pre>$ python3 Menu.py

</pre>