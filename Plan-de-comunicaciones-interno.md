# Metodología de desarrollo
## Gestión de las comunicaciones internas:
El equipo de trabajo se organizará, a través de la herramienta de Projects de Github.
Las reuniones, en caso de no poder ser presenciales, se llevarán a cabo a través de Discord, una herramienta gratuita que permite la comunicación tanto hablada como escrita.

## Gestión documental:
Para el mantenimiento de los documentos relacionados con el proyecto utilizaremos la wiki del repositorio del proyecto. Esto incluye el presente documento y los informes en los que se describa la solución comprobada para los distintos cambios que se han realizado en el proyecto. En el caso de los informes, éstos deberán incluir al principio de su título "Informe: " para poder identificarlos de forma más sencilla.

## Planificación de reuniones: 
Para planificar una reunión se seguirán los siguientes pasos: 
* Mediante el grupo de Telegram del equipo se acordará un horario en el que todos los miembros que deban asistir puedan estar presentes. 
* En caso de ser presencial, se especificará también el lugar de la reunión.
* En caso de no serlo, se realizará mediante el servidor de Discord creado para dicho propósito.

## Gestión de la planificación:
Como se mencionó previamente, utilizaremos la herramienta Projects integrada en GitHub para el control y seguimiento de las Issues del proyecto. Ésta herramienta permite añadir automáticamente las Issues como tareas a un tablero Kanban y moverlas automáticamente cuando se realicen commits sobre ellas o se cierren. El tablero contendrá tres columnas: To do, In Progress y Done. Una Issue sobre la que no se halla empezado a trabajar permanecerá en la columna "To do" hasta que se realice un cambio sobre ella, momento en el cual se pasará a la columna "In Progress". Cuando la Issue esté lista para revisar el mánager del equipo asignará a un tester para que realice las pruebas pertinentes a esa Issue en concreto. Una vez la Issue pase los tests, el responsable de esa Issue escribirá un informe en la wiki del repositorio y él mismo o el mánager del repositorio procederá a cerrar la Issue manualmente.

## Herramienta y tecnología
Utilizaremos como entorno de desarrollo integrado (IDE), Pycharm Community Edition 2018, este entorno se basa en el lenguaje Python. La versión que usaremos de Python es la 3.6.6. Si existe algún problema, la alternativa sería VSCode.

Usaremos como sistema operativo Ubuntu. Para el despliegue utilizaremos la herramienta Docker, esta es una herramienta de código abierto que automatiza el despliegue de aplicaciones dentro de contenedores de software, proporcionando una capa adicional de abstracción y automatización de virtualización de aplicaciones en múltiples sistemas operativos.

Dado que trabajamos con código heredado, utilizaremos el mismo framework que el proyecto original, en este caso Django.

## Penalizaciones por incumplimiento de los procedimientos
En caso de que uno de los miembros del equipo no se atenga a los procedimientos descritos en la wiki del proyecto, el resto del equipo se reunirá y llegará mediante consenso a una penalización apropiada que imponer a dicho miembro. La penalización variará en función de la "gravedad" de la infracción, pudiendo ir desde una asignación de carga de trabajo ligeramente mayor hasta una reducción de la dedicación al proyecto o, en caso de una infracción que provoque un error catastrófico, la anulación de la dedicación al proyecto en el milestone actual o la expulsión del equipo de trabajo si el error es insalvable.