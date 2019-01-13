# Estructura del repositorio
Para empezar, Decide Europa Autenticación, será creada con un fork de Decide Europa, que a su vez es un fork de EGCETSII/decide, el cual es gestionado por una organización formada por un representante de cada subsistema.
Para mantener un control sobre el fork, el representante de Decide Europa, Sergio Fernández Jiménez quien es también el dueño del repositorio donde se aloja el fork, será el que gestione el fork de autenticación.

La estructura que se seguirá en el repositorio git, será la siguiente:
1. El mánager creará una branch desde master llamada “Integration”.
2. Cada uno de los miembros del equipo creará una rama particular donde realizará todas sus actualizaciones.
3. Dependiendo del tipo de funcionalidad que se esté implementando, en casos excepcionales, se creará una branch, que operará sobre integration, sobre la que trabajarán varios miembros de forma simultánea.
4. El equipo, podrá crear las ramas que consideren necesarias para el desarrollo de su tarea, siempre y cuando mantenga una rama principal sobre la que el responsable del repositorio pueda operar.

### Ejemplo de representación del flujo
![404](https://drive.google.com/uc?id=1jQrFCfZ904XFi9slHh7hPORUnYTZkj9G)
> Imagen 1: Diagrama de flujo
## Normas para realizar merge con master
Los miembros del equipo podrán hacer merge sobre sus ramas particulares y su rama principal.
El responsable del repositorio se encargará de operar sobre “Integration” y “Master”, creando los merges necesarios entre las ramas principales del resto del equipo a “Integration”.
En la rama ”Integration”, se llevarán a cabo las pruebas tras la integración de lo desarrollado hasta ahora, y se realizarán más ramas desde ella, si hay que realizar muchas modificaciones, sin embargo, si los errores son facilmente solucionables, se repararán directamente sobre la rama “Integration”.
Una vez que “Integration”, esté estable, con todas las partes de las ramas del equipo, y con alguna funcionalidad agregada, se realizará un merge de “Integration” a “Master”.
Cuando el “Master” esté estable, antes de los milestones impuestos por la asignatura, se creará un tag release con la versión estable del código en ese momento.

## Cuando se vaya a subir cambios al fork de Decide Europa
Cuando se pretenda integrar nuestros cambios a Decide Europa o cuando necesitemos traernos cambios desde ese repositorio, se seguirá [este procedimiento](https://github.com/decide-europa/decide-europa/wiki/Documento-Gesti%C3%B3n-Decide-Europa).

## Normas de commit y push
Los commits producidos, en las ramas de desarrollo perteneciente a los miembros del equipo, se realizarán sobre modificaciones específicas, claramente describibles en su título, y con un texto más detallado en su descripción, realizando los commits que consideren necesarios.
Si se realizan commits, independientemente del número, siendo el mínimo uno, al menos, se realizará un push al finalizar el día.