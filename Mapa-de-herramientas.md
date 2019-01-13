![](https://lh4.googleusercontent.com/F9BFZqqW-HXYVoDimya1rMGXZSvn77RGxa545cxigsbR4IQ5y8XYWmMj_ea3UEGqe-78t-8pK7VADIPq2D_e=w1366-h667)

Tras decidir que cambios hacer se van a implementar se crea la incidencia en _Github_, tras lo cual se procede a la generación de la rama para implementar dicho cambio. Sobre esta rama se hace push de los cambios realizados al proyecto en el _IDE_ elegido lo que provoca que _Travis_ ejecute los tests para dicha rama. 

Tras implementar completamente los cambios de dicha rama se cierra la incidencia y se une la rama con el master, provocando así que _Travis_ ejecute nuevamente los tests, esta vez sobre la rama master. Después de la ejecución de dichas pruebas se autogenera el entregable subiendose a la sección de releases de _Github_ y, finalmente, _Heroku_ despliega el sistema de manera automática.
