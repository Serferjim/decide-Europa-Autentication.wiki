# Herramienta a utilizar:
Para el control y gestión de las incidencias se utilizará la herramienta de Issues de GitHub y la herramienta de GitHub Projects integrada en el repositorio.
# Protocolo a seguir:
Cuando se vaya a producir un cambio en el software, tanto si se trata de una nueva funcionalidad como la detección de un error o una petición de un submódulo se creará una Issue utilizando la herramienta que GitHub para ello. En caso de ser una nueva funcionalidad propuesta por el equipo interno, será responsabilidad del encargado de dicha funcionalidad el crear y resolver la Issue. En caso de haberse detectado un bug de algún tipo en el código, el descubridor de dicho bug será el responsable de crearla y notificar al equipo mediante el grupo de telegram, si el descubridor no puede hacerse responsable de resolver el bug por cualquier motivo, será responsabilidad del manager del equipo asignarla. En caso de que se trate de una petición de otro módulo del proyecto, el mánager del equipo será el responsable de la creación de la Issue.

Las Issues generadas por el caso de un bug será valorada por el mánager del equipo y en caso de considerarla apropiada la asignará al miembro del equipo con menor carga de trabajo en ese momento.

Las peticiones de cambio por parte de otros submódulos del proyecto, el cambio propuesto será evaluado por el mánager y presentado al equipo de trabajo, si el cambio se llevará a cabo o no se decidirá mediante consenso. En caso de que se acepte el cambio, el mánager asignará la Issue al miembro del equipo con menor carga de trabajo y notificará al solicitante de dicho cambio al respecto. En caso de que no se acepte la solicitud se descartará y el mánager notificará de la decisión del equipo al solicitante.

Una vez la Issue sea asignada, el mánager del equipo creará una tarea en el tablero de Trello del equipo para llevar un seguimiento del avance de la Issue. El miembro encargado de la resolución de la Issue es también el responsable de actualizar el estado de la tarea de Trello asignada a ella.
Los commits relacionados con la resolución de la Issue deberán tener en su interior el identificador de la Issue a la que correspondan indicado al final del comentario del commit como “#XX”, siendo XX el identificador de la Issue.

Una vez el responsable de resolución de la Issue la resuelva y haya subido el cambio a su rama, notificará de ello al mánager del equipo para que realice un merge con la rama Integration. Una vez realizado el merge, el mánager asignará al menos un miembro del equipo para que programe una serie de tests funcionales que cubran la mayor cantidad de casos posibles para dicho cambio. En caso de que se encuentre algún error en los tests, el tester notificará al responsable de Issue del fallo indicando con el mayor grado de detalle posible mediante un comentario en la Issue del error. El responsable de la Issue será el encargado de solucionar dicho error, una vez solucionado deberá notificar al mánager para que realice un nuevo merge a Integration con el cambio realizado y, una vez hecho, el tester volverá a realizar todos los tests necesarios.

En caso de que el cambio pase los tests pertinentes, el tester notificará al mánager de ello y éste procederá realizar un merge en la rama master del proyecto desde Integration y la Issue será cerrada bien por él mismo o por otro miembro del equipo de trabajo.

Tras la resolución de cada Issue, el responsable de la misma deberá elaborar un informe en la wiki del repositorio en el que se incluya un pequeño resumen del cambio y cómo lo ha implementado.

En casos de fuerza mayor,por ejemplo un error fatal, el mánager podrá realizar cambios en la rama master directamente.

# Plantilla de Creación de Incidencias:
El título de la incidencia deberá ser breve, pero deberá definir el error encontrado o la solicitud de cambio realizada. En la descripción se deberá aportar toda la información posible sobre el error, como por ejemplo datos de entrada, el mensaje de error en sí, el archivo donde se origina si no es posible colocar la traza completa del mensaje. Además, en caso de considerarlo necesario o útil, adjuntar una captura de pantalla del estado del IDE a utilizar.

En caso de que se trate de una solicitud de cambio, ésta constará de un título ilustrativo y una descripción lo más detallada posible de dicho cambio, incluyendo tanto parámetros de entrada y como de salida en caso de que fuesen necesarios.

A la hora de asignarle las etiquetas, se utilizarán las etiquetas propias de GitHub y se deberá incluir al menos una de ellas, dependiendo de la naturaleza del error o cambio, y una de las creadas manualmente que indiquen la prioridad de resolución de dicha Issue. Las prioridades son las siguientes: Low, Medium, High, Critical. El criterio de elección de la prioridad queda a disposición del miembro que cree la Issue.

A continuación, se muestra una captura de pantalla de un ejemplo de Issue, en este caso, un error:
![404](https://drive.google.com/uc?id=1O3S8b_UGu3-HytQt6Yc24nv1pAKYQ7jV)

# Diagrama de protocolo de gestión de Issues:
![404](https://drive.google.com/uc?id=1NDnLTmO9UK5O6H0PGJW42K9ateV_ZRB8)