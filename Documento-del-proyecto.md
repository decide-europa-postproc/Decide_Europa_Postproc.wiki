## Resumen
En este repositorio se ha tratado de implementar nuevas funciones de postprocesado en el módulo correspondiente de Decide-Europa. Este módulo es de vital importancia pues de este depende la representación de los resultados, por eso se ha de proveer un módulo fiable y con múltiples opciones. De esta necesidad nace el trabajo ejercido por Decide-Europa-Postproc, centrando los esfuerzos principalmente en dar soporte para nuevos tipos de votaciones, entre las que encontramos votaciones con repartición de escaños o votaciones con multipreguntas entre otras. Además, se ha mejorado el código proporcionado haciendo éste mucho más simple, eficaz y legible.

Más allá de cambios referentes al sistema de votación se ha hecho uso de sistemas para la automatización de pruebas (Travis CI), para la automatización del despliegue (Heroku) y para la automatización de la entrega y despliegue (Travis CI)

## Introducción y contexto

## Descripción del sistema

## Planificación del proyecto
La organización de los cambios realizados al subsistema desarrollado se han dividido conforme a las milestones:
### Milestone 1
En este milestone se ha realizado un análisis general del proyecto y de los posibles futuros cambios a implementar.
### Milestone 2
1. **Ley-d'Hondt** implementada por Javier Castillo y Manuel Macho.
2. **Método de Sainte-Laguë** implementado por Pablo García y Alberto Pumar.
### Milestone 3
1. **Refactorización del código anterior** implementado por Javier Castillo.
2. **Autogeneración de releases** implementada por Manuel Macho.
3. **Soporte multipregunta** implementado por Pablo García y Alberto Pumar.
4. **Votaciones con paridad** implementado por Javier Castillo y Manuel Macho.

Además de estos cambios se ha añadido las diferentes automatizaciones (Pruebas, despliegue, etc.) implementadas por Manuel Macho
## Entorno de desarrollo
El entorno de desarrollo se ha dejado a libre elección pues por motivos diferentes no era posible estandarizar uno común.
* Javier Castillo y Manuel Macho han utilizado Sublime Text para el desarrollo.
* Alberto Pumar ha utilizado Visual Studio Code.

