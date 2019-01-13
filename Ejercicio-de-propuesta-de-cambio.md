Para hacer cualquier cambio hay que seguir los siguientes pasos:

1. Creación de incidencia en _Github_
2. Creación de la rama
3. Hacer los cambios y pushearlos en esa rama
```
git checkout <nombre_rama>
git pull
```
Tras hacer los cambios
```
git add -A
git commit
git push
```
4. Comprobar en _Travis_ que los tests han pasado correctamente
5. Unir la rama master con la nueva rama
```
git merge master
```
6. El Jefe de proyecto se encargará de añadir los cambios de la nueva rama al master
```
git checkout master
git merge <nombre_rama>
```
7. Se comprueba que no haya dado ningún error _Travis_
8. Se comprueba que se haya desplegado en _Heroku_
9. Se comprueba que se haya lanzado la release
