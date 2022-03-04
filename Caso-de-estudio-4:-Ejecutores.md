Modifica el código del caso de estudio 3, en un paquete llamado pg01.c04, tal que utilice un servicio de ejecución para lanzar los hilos (java.util.concurrent.ExecutorService). 

Ejecuta el programa varias veces utilizando diferentes tipos ejecutores:

Executors.newCachedThreadPool(), Executors.newFixedThreadPool(1); Executors.newSingleThreadExecutor(); Executors.newFixedThreadPool(2); Executors.newFixedThreadPool(3);

***

* **Preguntas**: ¿Son las trazas de ejecución siempre iguales? Describe el comportamiento de cada ejecutor. ¿Cuando se aconseja utilizar ejecutores en vez del método Thread.start()? ¿Qué se entiende por degrade gracefully de una aplicación?

***

No, las trazas de ejecución no son siempre iguales, van variando en cada ejecución.

Comportamiento de cada ejecutor:
* `Executors.newCachedThreadPool();` -> Ejecuta todos los hilos y muestra los caracteres de manera aleatoria.
* `Executors.newFixedThreadPool(1);` -> Solo ejecuta el primer hilo que lanza el programa.
* `Executors.newSingleThreadExecutor();` -> Este ejecutor, al igual que el anterior, solo ejecuta el primer hilo que se lanza.
* `Executors.newFixedThreadPool(2);` -> Solo ejecuta los dos primeros hilos que lanza el programa.
* `Executors.newFixedThreadPool(3);` -> Ejecuta los tres hilos que existen.