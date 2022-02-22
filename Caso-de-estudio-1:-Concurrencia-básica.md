Desarrollar una aplicación Java, en un paquete llamado pg01.c01, que cree tres tipos diferentes de hilos y los lance con el método start(). Cada uno de ellos escribirá 100 veces un carácter por pantalla. El primero escribe el carácter 'x', el segundo el carácter 'o' y el tercero el carácter '-'.

Realizar varias implementaciones de la práctica utilizando la interface Runnable y la subclase Thread.

***

* **Preguntas**: Ejecuta el programa varias veces y analiza el resultado de cada ejecución. ¿Son las trazas de ejecución siempre iguales? Describe el funcionamiento del planificador de hilos. El método yield de la clase Thread se encarga de dejar paso a otro hilo para que se ejecute, ¿ha cambiado algo en la ejecución?
* Si quieres ver los estados por los que pasan los hilos en el monitor VisualVM modifica el comportamiento para que los hilos escriban 1000000 de caracteres.

***

## Primer hilo - ThreadX:

package pg01.c01;

public class ThreadX implements Runnable{

	@Override
	public void run() {

		for(int i=0; i<100; i++) {
			
			/*if(i == 2) {
				Thread.yield();
			}*/
			
			System.out.print("x ");
			
		}
		System.out.println();
		
	}

}


## Main:

`package pg01.c01;`

`class caso1 {`

	`public static void main(String[] args) {`
		
		`Thread hilo_x = new Thread(new ThreadX());`
		`Thread hilo_o = new Thread(new ThreadO());`
		`Thread hilo__ = new Thread(new Thread_());`
		
		`//Ejecucion no determinista`
		`hilo_x.start();`
		`hilo_o.start();`
		`hilo__.start();`
		
		`//Ejecucion determinista: .run()`
		
	`}`

`}`