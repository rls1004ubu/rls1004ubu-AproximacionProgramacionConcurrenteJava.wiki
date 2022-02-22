Modifica el código del caso de estudio 3, en un paquete llamado pg01.c04, tal que utilice un servicio de ejecución para lanzar los hilos (java.util.concurrent.ExecutorService). 

Ejecuta el programa varias veces utilizando diferentes tipos ejecutores:

Executors.newCachedThreadPool(), Executors.newFixedThreadPool(1); Executors.newSingleThreadExecutor(); Executors.newFixedThreadPool(2); Executors.newFixedThreadPool(3);

***

* **Preguntas**: ¿Son las trazas de ejecución siempre iguales? Describe el comportamiento de cada ejecutor. ¿Cuando se aconseja utilizar ejecutores en vez del método Thread.start()? ¿Qué se entiende por degrade gracefully de una aplicación?