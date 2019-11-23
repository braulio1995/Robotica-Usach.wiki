# LABORATORIO 3
## introduccion
La siguiente experiencia consiste en continuación consistió en experimentación con dispositivos de tipo sensor, control y actuador en grupo. Para lo cual debía realizarse un circuito y código, el cual podría ser modificado y mejorado.

Desarrollo de actividades
Para el armado de un circuito original, se seleccionaron los siguientes componentes disponibles:

Arduino Nano compatible.
Motor de corriente continua: para fuente de 5V.
Relé SPDT: configuraciones NC.
Potenciómetro lineal 1K Ohm
Utilizando el Pin 2 del Arduino se controlará el encendido y apagado del motor mediante el relé disponible, utilizándose un potenciómetro como intermediario para el control de la velocidad del motor:

El circuito se muestra a continuacion.
![](https://github.com/braulio1995/Robotica-Usach/blob/master/laboratorio%203/Diagramas/Diagrama-tinkercad.png)
* 
## Conclusiones y análisis de resultados
Debido a la simplicidad del código utilizado, no se presentaron mayores problemas durante su utilización. El código original funciono sin problemas, sin embargo, se observaron algunas incompatibilidades al modificarlo.

En primera instancia se modificó el código eliminando las declaraciones del loop y reemplazándolas por declaraciones con condición, utilizando como entrada para la variable t el monitor serie, declarando esta variable como entero.

Esta declaración no arrojo resultados válidos, pues el monitor serie no interpreta** las entradas como números desde bytes, sino mediante caracteres.
La solución implementada consistió en declarar la entrada del monitor serie como caracteres, y realizar la comparación de esta como string.