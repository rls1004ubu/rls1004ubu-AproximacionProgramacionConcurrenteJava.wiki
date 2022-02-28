Modifica el código del caso de estudio 1, en un paquete llamado pg01.c02, tal que se añada a cada uno de los hilos iniciales una instrucción de parada (Thread.sleep() ó java.util.concurrent.TimeUnit.sleep()).

***

* **Preguntas**: ¿Qué ocurre si todas los hilos tienen el mismo tiempo de espera? ¿Y si estos tiempos de espera son distintos? Haz que el programa principal espere la terminación de todos los hilos usando el método Thread.join().

***

Si tienen el mismo tiempo de espera, se encontraran todos en estado sleeping.
Si el tiempo de espera es distinto, solo se ejecutará uno de los hilos.

Lo podemos observar en la siguiente imagen.

![image](https://user-images.githubusercontent.com/94449326/156064459-9e3eea77-d944-4f3e-9d6b-e9c3fc8afeb7.png)
