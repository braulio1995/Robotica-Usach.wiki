# Introducción
La experiencia realizada consistió en una introducción al uso de Arduino, esto se logra con prender un led, agregarle un ciclo for , y tener lecturas de un potenciometro
# Preguntas
¿que es un led y como funciona?
El LED, acrónimo de “Light Emitting Diode”, o diodo emisor de luz de estado sólido (solid state), constituye un tipo especial de semiconductor, cuya característica principal es convertir en luz la corriente eléctrica de bajo voltaje que atraviesa su chip y su funcionamiento.
¿Potencia de funcionamiento del led?
De acuerdo con las características de funcionamiento de cada LED, el chip puede operar con una tensión o voltaje de polarización directa entre 1 y 4 V (volt) aproximadamente, con una corriente que fluctúa entre 10 y 40 mA (miliampere), que puede variar también de acuerdo con el tamaño y color de luz que emite cada uno en particular. La aplicación de un voltaje o corriente de trabajo por encima del valor establecido por el fabricante para cada diodo LED en particular puede llegar a acortar su vida útil, o también destruirlo.
¿Que es la velocidad reloj arduino?
El sistema de reloj determina la velocidad de trabajo del microcontrolador. por ejemplo con 16 MHZ se ejecuta una instrucción en 62,5 nanosegundos (1/16 Mhz), correspondiente a 1 ciclo de máquina

# Desarrollo de actividades
La actividad se desarrollo en dos fases, la primera consiste en el ensamblado de un circuito simple LED en protoboard, utilizando los pines de Arduino en salida digital para proveer 5V, la corriente del LED debe limitarse con una resistencia adecuada.
Para ello se hizo uso de un LED rojo, una resistencia (seleccionada de forma aleatoria), los pines 12 del Arduino en modo de salida digital (pinMode(12, OUTPUT)) y el pin GND como tierra para cerrar el circuito. El circuito se armo sobre una protoboard de la siguiente manera:

![](https://github.com/braulio1995/Robotica-Usach/blob/master/laboratirio%202/imagenes/Blink.png)


Se utilizaron los siguientes códigos para la experimentación:

Blink: Basado en el programa de ejemplo BLINK de Arduino, enciende y apaga el LED bajo intervalos de tiempo fijo (1000 milisegundos en este caso).
Blink variante FOR: Modificación al programa anterior, incorporando secuencia FOR para variar los intervalos de tiempo.

El PIN utilizado por el Arduino entrega un voltaje constante de 5V, el cual se representa de manera numerica con un HIGH
si se conociera el valor de la resistencia, se podria calcular el voltaje que tiene el led, pero debido a la precaridad de el desarrollo de la experiencia, se omitira, sin embargo aplicando Ley de Ohm sobre la resistencia determinamos la intensidad de corriente: I=V/R. 

Nota: Para un LED rojo se recomienda utilizar una corriente de 20 mA, para el caso de una fuente de 5V, se requeriría una resistencia de 180 Ohm.

Circuitos potenciómetro (análogos)
Para el uso de señales análogas se requirió el uso de los pines de entrada análoga del Arduino, para este caso se utilizó el pin A0, el pin 5V para energizar el circuito y el pin GND para cerrarlo:

Como se indica en el diagrama:
![](https://github.com/braulio1995/Robotica-Usach/blob/master/laboratirio%202/imagenes/potenciometro.png)

Como se aprecia en el diagrama, se utilizó el potenciómetro para interconexión entre los tres pines, de forma tal que la señal transmitida a través de este varíe en el wiper hacia A0. El circuito se ensamblo de esta forma en la protoboard:


Luego se hizo uso del código de ejemplo AnalogReadSerial, el que utiliza el monitor Serie para reportar el valor sensado por el pin A0, variando este entre 0 y 255 dependiendo de la posición del wiper en el potenciómetro.






# Conclusiones y análisis de resultados
Puesto que todos los códigos utilizados fueron solo ligeras modificaciones de código existente, todos funcionaron de manera adecuada.
-Se debe tener en cuenta la importancia de cerrar el circuito con GND pues no cerrar bien los circuitos es un problema comun.
Tambien se debe destacar la importancia del orden al momento de hacer los circuitos, intentar siempre no cruzar cables y usar los menos posibles
# POSIBLES ERRORES
-Conectar los cables en diferentes nodos del protoboard, generando que el circuito no cierre o bien generando circuitos en paralelos sin darse cuenta.
-Al seleccionar una resistencia aleatoria en vez de la adecuada, la corriente sobre el LED estaba fuera de rango, generando que no llegara voltaje al LED.
-En la escritura de codigo se debe tener en cuenta los punto y coma y parentesis, y saber ubicarlos ya que al agregarlos en la primera linea del codigo FOR, este no funciona.
