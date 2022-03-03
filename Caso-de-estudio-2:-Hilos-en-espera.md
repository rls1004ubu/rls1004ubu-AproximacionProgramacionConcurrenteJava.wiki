Modifica el código del caso de estudio 1, en un paquete llamado pg01.c02, tal que se añada a cada uno de los hilos iniciales una instrucción de parada (Thread.sleep() ó java.util.concurrent.TimeUnit.sleep()).

***

* **Preguntas**: ¿Qué ocurre si todas los hilos tienen el mismo tiempo de espera? ¿Y si estos tiempos de espera son distintos? Haz que el programa principal espere la terminación de todos los hilos usando el método Thread.join().

***

Si los hilos tienen el mismo tiempo de espera, estos muestran los caracteres uno por uno hasta finalizar.
Si no tienen el mismo tiempo de espera, muestran los caracteres antes los hilos con menor tiempo de espera.

Lo podemos observar en la siguiente imagen.

![image](https://user-images.githubusercontent.com/94449326/156655233-c1472eb7-c1aa-4dc5-9fae-fddfe787e90d.png)
