## Resumen
En este repositorio se ha tratado de implementar nuevas funciones de postprocesado en el módulo correspondiente de Decide-Europa. Este módulo es de vital importancia pues de este depende la representación de los resultados, por eso se ha de proveer un módulo fiable y con múltiples opciones. De esta necesidad nace el trabajo ejercido por Decide-Europa-Postproc, centrando los esfuerzos principalmente en dar soporte para nuevos tipos de votaciones, entre las que encontramos votaciones con repartición de escaños o votaciones con multipreguntas entre otras. Además, se ha mejorado el código proporcionado haciendo éste mucho más simple, eficaz y legible.

Más allá de cambios referentes al sistema de votación se ha hecho uso de sistemas para la automatización de pruebas (Travis CI), para la automatización del despliegue (Heroku) y para la automatización de la entrega (Travis CI)

## Introducción y contexto
El módulo de postprocesado toma los datos proporcionados por el sistema decide para darle un valor real, puesto que en las votaciones suele ser necesario que los datos pasen por un proceso de transformación para obtener datos significantes, por ejemplo para trasladar un número de votos a una cantidad mucho menor de escaños. Es por esto que el módulo tiene mucha relevancia en el sistema de decide.

## Descripción del sistema
Los cambios realizados sobre el módulo de postprocesado son los siguientes
### Ley d'Hondt
Se ha implementado un método de repartición de escaños que funciona de la siguiente forma:
1. Se introducen los datos de la votación y los escaños a repartir
```
{
            "type": "DHONDT",
            "seats": "8",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 3 },
                { "option": "Option 4", "number": 4, "votes": 2 },
                { "option": "Option 5", "number": 5, "votes": 5 },
                { "option": "Option 6", "number": 6, "votes": 1 },
            ]
        }
```
2. El sistema devuelve los resultados ordenados por número de escaños
```
[
            { "option": "Option 1", "number": 1, "votes": 5, "seats": 3 },
            { "option": "Option 5", "number": 5, "votes": 5, "seats": 3 },
            { "option": "Option 3", "number": 3, "votes": 3, "seats": 1 },
            { "option": "Option 4", "number": 4, "votes": 2, "seats": 1 },
            { "option": "Option 2", "number": 2, "votes": 0, "seats": 0 },
            { "option": "Option 6", "number": 6, "votes": 1, "seats": 0 },
        ]
```
### Método de Sainte-Laguë
Es un método de repartición de escaños parecido a la ley d'Hondt y funciona de la siguiente forma
1. Introducir datos y número de escaños
```
 {
            "type": "SAINTELAGUE",
            "seats": "20",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 3 },
                { "option": "Option 4", "number": 4, "votes": 2 },
                { "option": "Option 5", "number": 5, "votes": 5 },
                { "option": "Option 6", "number": 6, "votes": 1 },
            ]
        }
```
2. El sistema devuelve los resultados ordenados por número de escaños
```
[
            { "option": "Option 1", "number": 1, "votes": 5, "seats": 6 },
            { "option": "Option 5", "number": 5, "votes": 5, "seats": 6 },
            { "option": "Option 3", "number": 3, "votes": 3, "seats": 4 },
            { "option": "Option 4", "number": 4, "votes": 2, "seats": 3 },
            { "option": "Option 6", "number": 6, "votes": 1, "seats": 1 },
            { "option": "Option 2", "number": 2, "votes": 0, "seats": 0 },
        ]
```

### Soporte para votaciones multipregunta
1. Se introducen los valores correspondientes a las diferentes preguntas
```
{
            'type': 'MULTI',
            'questions': [
                [
                    { 'option': 'Option 1', 'number': 1, 'votes': 5 },
                    { 'option': 'Option 2', 'number': 2, 'votes': 0 },
                    { 'option': 'Option 3', 'number': 3, 'votes': 3 }
                ],
                [
                    { 'option': 'Option 1', 'number': 1, 'votes': 1 },
                    { 'option': 'Option 2', 'number': 2, 'votes': 2 },
                    { 'option': 'Option 3', 'number': 3, 'votes': 3 },
                    { 'option': 'Option 4', 'number': 4, 'votes': 2 }
                ],
            ]
        }
```
2. Devuelve los resultados de cada pregunta ordenados por número de votos
```
[
            [
                    { 'option': 'Option 1', 'number': 1, 'votes': 5, 'postproc': 5 },
                    { 'option': 'Option 3', 'number': 3, 'votes': 3, 'postproc': 3 },
                    { 'option': 'Option 2', 'number': 2, 'votes': 0, 'postproc': 0 }
                ],
                [
                    { 'option': 'Option 3', 'number': 3, 'votes': 3, 'postproc': 3 },
                    { 'option': 'Option 2', 'number': 2, 'votes': 2, 'postproc': 2 },
                    { 'option': 'Option 4', 'number': 4, 'votes': 2, 'postproc': 2 },
                    { 'option': 'Option 1', 'number': 1, 'votes': 1, 'postproc': 1 }
                ],
        ]
```
### Votaciones con paridad
Se trata de un sistema que aplica la ley d'Hondt o el método de Sainte-Laguë teniendo en cuentaque cada una de las opciones un número de grupo al que pertenecen. A la hora de hacer la asignación de escaños, se entienden los resultados como varias votaciones diferentes divididas en grupos, por lo que se le asigna una fracción de escaños correspondiente a cada uno.
1. Introducción de datos
```
{
            "type": "SAINTELAGUE",
            "groups": "True",	
            "seats": "20",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5, "group":"g1" },
                { "option": "Option 2", "number": 2, "votes": 0, "group":"g2" },
                { "option": "Option 3", "number": 3, "votes": 3, "group":"g2" },
                { "option": "Option 4", "number": 4, "votes": 2 },
                { "option": "Option 5", "number": 5, "votes": 5 },
                { "option": "Option 6", "number": 6, "votes": 1, "group":"g1" }
            ]
        }
```
2. El sistema devuelve:
```
[
       {'option': 'Option 3', 'number': 3, 'votes': 3, 'group': 'g2', 'seats': 6}, 
       {'option': 'Option 1', 'number': 1, 'votes': 5, 'group': 'g1', 'seats': 5},
       {'option': 'Option 5', 'number': 5, 'votes': 5, 'seats': 4}, 
       {'option': 'Option 4', 'number': 4, 'votes': 2, 'seats': 2}, 
       {'option': 'Option 6', 'number': 6, 'votes': 1, 'group': 'g1', 'seats': 1},
       {'option': 'Option 2', 'number': 2, 'votes': 0, 'group': 'g2', 'seats': 
]  
```
### Método Danish
Es un método de repartición de escaños parecido a la ley d'Hondt y funciona de la siguiente forma
1. Introducir datos y número de escaños
```
 {
            "type": "DANISH",
            "seats": "8",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 5 },
                { "option": "Option 2", "number": 2, "votes": 0 },
                { "option": "Option 3", "number": 3, "votes": 3 },
                { "option": "Option 4", "number": 4, "votes": 2 },
                { "option": "Option 5", "number": 5, "votes": 5 },
                { "option": "Option 6", "number": 6, "votes": 1 },
            ]
        }
```
2. El sistema devuelve los resultados ordenados por número de escaños
```
[
            { "option": "Option 1", "number": 1, "votes": 5, "seats": 2 },
            { "option": "Option 3", "number": 3, "votes": 3, "seats": 2 },
            { "option": "Option 5", "number": 5, "votes": 5, "seats": 2 },
            { "option": "Option 4", "number": 4, "votes": 2, "seats": 1 },
            { "option": "Option 6", "number": 6, "votes": 1, "seats": 1 },
            { "option": "Option 2", "number": 2, "votes": 0, "seats": 0 },
        ]
```
### Método Imperiali
Es un método de repartición de escaños parecido a la ley d'Hondt y funciona de la siguiente forma
1. Introducir datos y número de escaños
```
 {
            "type": "IMPERIALI",
            "seats": "10",
            "options": [
                { "option": "Option 1", "number": 1, "votes": 15 },
                { "option": "Option 2", "number": 2, "votes": 1 },
                { "option": "Option 3", "number": 3, "votes": 23 },
                { "option": "Option 4", "number": 4, "votes": 12 },
                { "option": "Option 5", "number": 5, "votes": 7 },
                { "option": "Option 6", "number": 6, "votes": 5 },
            ]
        }
```
2. El sistema devuelve los resultados ordenados por número de escaños
```
[
            { "option": "Option 3", "number": 3, "votes": 23, "seats": 4 },
            { "option": "Option 1", "number": 1, "votes": 15, "seats": 2 },
            { "option": "Option 4", "number": 4, "votes": 12, "seats": 2 },
            { "option": "Option 5", "number": 5, "votes": 7, "seats": 1 },
            { "option": "Option 6", "number": 6, "votes": 5, "seats": 1 },
            { "option": "Option 2", "number": 2, "votes": 1, "seats": 0 },
        ]
```

Además de estos cambios se ha implementado la automatización de pruebas, de despliegue y de lanzamiento de releases.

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

### Milestone 4
1. **Despliegue mediante Docker** implementado por Alberto Pumar.
2. **Creación de una máquina virtual para despliegue** implementado por Pablo García.
3. **Método Imperiali** implementado por Alberto Pumar.
4. **Método Danish** implementado por Pablo García.
5. **Cambios en la documentación** implementado por Pablo García y Alberto Pumar.

## Entorno de desarrollo
El entorno de desarrollo se ha dejado a libre elección pues por motivos diferentes no era posible estandarizar uno común.
* Javier Castillo, Pablo García y Manuel Macho han utilizado Sublime Text para el desarrollo.
* Alberto Pumar ha utilizado Visual Studio Code.

