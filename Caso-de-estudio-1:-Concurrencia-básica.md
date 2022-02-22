Desarrollar una aplicación Java, en un paquete llamado pg01.c01, que cree tres tipos diferentes de hilos y los lance con el método start(). Cada uno de ellos escribirá 100 veces un carácter por pantalla. El primero escribe el carácter 'x', el segundo el carácter 'o' y el tercero el carácter '-'.

Realizar varias implementaciones de la práctica utilizando la interface Runnable y la subclase Thread.

***

* **Preguntas**: Ejecuta el programa varias veces y analiza el resultado de cada ejecución. ¿Son las trazas de ejecución siempre iguales? Describe el funcionamiento del planificador de hilos. El método yield de la clase Thread se encarga de dejar paso a otro hilo para que se ejecute, ¿ha cambiado algo en la ejecución?
* Si quieres ver los estados por los que pasan los hilos en el monitor VisualVM modifica el comportamiento para que los hilos escriban 1000000 de caracteres.

***

Tras ejecutar varias veces el programa, he podido observar que cada vez muestra una traza distinta pero siempre empieza mostrando el primer hilo que se lanza (ThreadX en este caso).

El funcionamiento del planificador de hilos ...

Al utilizar el método yield `Thread.yield();` para el primer hilo que se lanza, cambia respecto a antes que no siempre comienza mostrando el primer hilo, sino que va variando en cada ejecución el resultado.

Tras modificar el programa para que los hilos escriban 100000000 de caracteres, podemos observar desde VisualVM los siguientes estados:

![visualVM](https://user-images.githubusercontent.com/94449326/155048782-09d713d9-f4f7-4529-be2e-6ccc2872bc47.png)

