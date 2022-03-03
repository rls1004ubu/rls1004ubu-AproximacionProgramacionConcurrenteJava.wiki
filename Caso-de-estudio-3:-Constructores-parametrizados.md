Modifica el código del caso de estudio 2, en un paquete llamado pg01.c03, tal que se cree y lance un único tipo de hilo que reciba tres parámetros en su creación. El primero, de tipo char, se usará para indicar que carácter se quiere escribir por pantalla. El segundo, de tipo int, se usará para indicar el tiempo que el hilo debe estar parado entre dos escrituras sucesivas de su carácter. El tercero,de tipo int, indicará cuántas veces tiene que escribir el carácter en la pantalla.

***

* **Preguntas**: ¿Qué se puede decir del orden en el que se activan los hilos? Cambia las prioridades de los hilos Thread.setPriority() y analiza los resultados de ejecución y el orden de activación.

***

El orden en el que se activan los hilos según he comprobado ejecutando varias veces el programa, es aleatorio.

Una vez cambiado las prioridades de los hilos y tras ejecutar varias veces el programa, se observa que siempre comienza activándose el primer hilo que se lanza y seguidamente se activa el hilo con mayor prioridad.