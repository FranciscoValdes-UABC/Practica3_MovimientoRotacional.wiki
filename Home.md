# Practica 3 - Movimiento Rotacional

En un comienzo se inicializó la formula Θ(t) = -1 - 0.6t - 0.25t², con t = 0 en la función de Start, ya que en Unity esta función se inicializa en cuanto se crea el objeto con el script, por lo tanto se inicializan los valores necesarios de posición, velocidad, y aceleración como se muestra a continuación.

![](https://github.com/FranciscoValdes-UABC/Practica3_MovimientoRotacional/blob/d03a1c8005cc9ae9df65f524827c550ce7888375/Wiki/Practica3-1.png)

Para lograr aplicar el movimiento en forma de rotación se optó por utilizar coordenadas polares al momento de asignar valores y utilizar formulas, sin embargo al momento de asignarle la nueva posición al objeto se realizó una transformación a coordenadas cartesianas, ya que Unity se mueve a partir de estas.
Se utilizó un tipo de variable "Vector3" debido a que la posición en Unity la utiliza, sin embargo en coordenadas polares se utilza "r" siendo el radio, debido al ejercicio este radio puede ser cualquier valor mayor a 0, por lo tanto se optó por utilizar un radio de 5. En la siguiente imagen se mostrará la transformación realizada a coordenadas cartesianas y su asignación al objeto.

![](https://github.com/FranciscoValdes-UABC/Practica3_MovimientoRotacional/blob/d03a1c8005cc9ae9df65f524827c550ce7888375/Wiki/Practica3-2.png)

Para calcular los valores dentro del juego se utilizaron las formulas de velocidad y aceleración a partir de Θ(t), para calcular el tiempo se creó una variable en donde se va sumando el tiempo que se tiene entre frames del juego, teniendo como resultado el tiempo total desde que se presionó clic, como se muestra en la siguiente imagen.

![](https://github.com/FranciscoValdes-UABC/Practica3_MovimientoRotacional/blob/d03a1c8005cc9ae9df65f524827c550ce7888375/Wiki/Practica3-3.png)

Y como pasó final, se agregó la función de Unity Input.GetMouseButtonDown(0) que permite verificar cuando el usuario dio clic izquierdo, a partir de que se presionó el movimiento comienza a mostrarse en pantalla.
A continuación se dejará el enlace a un video de demostración.

[https://github.com/FranciscoValdes-UABC/Practica3_MovimientoRotacional/blob/d03a1c8005cc9ae9df65f524827c550ce7888375/Wiki/2021-05-07%2015-55-28.mp4](Video)
