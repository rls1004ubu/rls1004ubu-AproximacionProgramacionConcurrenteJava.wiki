Modifica el código del caso de estudio 3, en un paquete llamado pg01.c04, tal que utilice un servicio de ejecución para lanzar los hilos (java.util.concurrent.ExecutorService). 

Ejecuta el programa varias veces utilizando diferentes tipos ejecutores:

Executors.newCachedThreadPool(), Executors.newFixedThreadPool(1); Executors.newSingleThreadExecutor(); Executors.newFixedThreadPool(2); Executors.newFixedThreadPool(3);

***

* **Preguntas**: ¿Son las trazas de ejecución siempre iguales? Describe el comportamiento de cada ejecutor. ¿Cuando se aconseja utilizar ejecutores en vez del método Thread.start()? ¿Qué se entiende por degrade gracefully de una aplicación?

***

No, las trazas de ejecución no son siempre iguales, van variando en cada ejecución.

Comportamiento de cada ejecutor:
* `Executors.newCachedThreadPool();` -> Genera un pool un número base de threads. Este número se incrementa si la carga de trabajo del thread crece.
* `Executors.newFixedThreadPool(int n Threads);` -> Genera un pool de threads con un número de elementos constantes. Si alguno de ellos muere es sustituido por otro
* `Executors.newSingleThreadExecutor();` -> Crea un único thread que ejecuta secuencialmente las tareas que se le encominedan. Si el thread muere es sustituido por otro.

Se aconseja usar ejecutores antes del método `Thread.start()` cuando se quiere utilizar un número exacto de hilos.

El término (degrade gracefully) para una aplicación, se refiere a que si la aplicación se queda sin recursos, la aplicación no se bloquea, sino que sigue sirviendo a tantos usuarios como pueda con sus recursos disponibles.