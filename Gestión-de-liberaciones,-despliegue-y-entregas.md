## Licencia
Se decidió por consenso que era correcto dejar la licencia heredada del proyecto
Decide, AGPL-3.0. Esto se debió principalmente a la conveniencia de los propios términos de la
licencia y a la falta de tiempo para buscar una compatible

## Automatización de pruebas
Para la liberación, despliegue y entrega del sistema es necesario pasar por las pruebas definidas. Estas pruebas se ejecutan automáticamente al hacer push al repositorio gracias a [Travis CI](https://travis-ci.com/decide-europa-postproc/Decide_Europa_Postproc).

## Automatización de despliegue
Tras la ejecución de las pruebas Heroku procede al despliegue automático del sistema si las pruebas no han dado ningún error. Para poder desplegar el sistema tanto en Heroku como en local con el mismo archivo de settings se han introducido las siguientes lineas:
```
try:
    import django_heroku
    imported = True
except ImportError:
    imported = False

...

if(imported):
    BASEURL = 'https://decide-europa-postproc.herokuapp.com/'
else:
    BASEURL = 'http://localhost:8000'
APIS = {}

...

if(imported):
    django_heroku.settings(locals())
```

Tras esto es posible ejecutar el subsistema en la url https://decide-europa-postproc.herokuapp.com/
Este despliegue solo ocurre si el push se hace al master.

## Automatización de entregas
Se ha configurado Travis CI para que tras ejecutar las pruebas genere automáticamente el release y lo publique directamente en la sección de [releases](https://github.com/decide-europa-postproc/Decide_Europa_Postproc/releases) del repositorio de GitHub. Siguiendo la etiqueta de estos releases el siguiente formato: v.y.m.d.H.M.s donde y cada letra excepto la v representa dos dígitos del año, mes, día, hora, minuto y segundo respectivamente.
Esta liberación solo ocurre si el push se hace al master.