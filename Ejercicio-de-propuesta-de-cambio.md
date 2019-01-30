Para hacer cualquier cambio hay que seguir los siguientes pasos:

1. Creación de incidencia en _Github._
2. Creación de la rama.
3. Hacer los cambios y pushearlos en esa rama.
```
git checkout <nombre_rama>
git pull
```
Tras hacer los cambios:
```
git add -A
git commit
git push
```
4. Comprobar en _Travis_ que los tests han pasado correctamente.
5. Unir la rama master con la nueva rama.
```
git merge master
```
6. Crear el `pull-request` de nuestra rama al master
7. Se comprueba que no haya dado ningún error _Travis._
8. Se comprueba que se haya desplegado en _Heroku._
9. Se comprueba que se haya lanzado la release.
10. Un miembro del equipo diferente al desarrollador de la funcionalidad acepta el `pull-request`
10. Tras esto se procede al `pull-request` a decide-europa.
