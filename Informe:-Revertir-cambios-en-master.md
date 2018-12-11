Este informe está relacionado con la parte de arreglar los problemas de la rama master de la Issue #13, provocados por un error a la hora de realizar merges entre ramas.

Para solucionar el error, primeramente se ha hecho un revert del commit 47e0314 mediante el comando de git:
`git revert 47e0314`

Tras resolver los conflictos originados por dicho revert se ha procedido a realizar un push para confirmar los cambios de dicho commit. Sin embargo, se han encontrado cambios más profundos que no podían repararse con el comando revert, concretamente los cambios introducidos por el commit 6484c6a.
Para solventar dichos cambios, se ha procedido a revisar los cambios realizados en ese commit y revertirlos manualmente en local para posteriormente realizar un commit y un push con los cambios deshechos.# 