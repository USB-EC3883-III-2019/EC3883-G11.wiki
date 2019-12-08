## Hardware

Para la implementación de esta parte del proyecto sigue siendo necesario el motor de pasos, aunque su funcionamiento es ligeramente distinto. Por otro lado, se incorporaron nuevos elementos para poder implementar la comunicación vía infrarrojo: El emisor LED NTE30047 infrarrojo y el receptor infrarrojo PCM TSOP1136, también se añadió una compuerta AND 74LS08.

El montaje del circuito para enviar y recibir la información se describe a continuación. 

### Circuito Emisor

El circuito emisor se implemento como se muestra en la figura a continuación. La compuerta AND fue un elemento añadido para poder generar la señal modulada que entra al circuito de potencia que sirve para transmitir la señal de infrarrojo. Tanto el mensaje como la portadora se generar desde el microcontrolador y se conectan a las entradas de la compuerta AND. La señal modulada tiene una frecuencia de 36kHz para poder ser escuchada por el receptor. 

![c](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Circuito%20emisor.PNG)
### Circuito Receptor

El receptor tiene un circuito bastante sencillo puesto que es un dispositivo digital. La salida del receptor está en high (5V) si no está recibiendo la señal modulada a 36kHz. Como la salida del receptor es de 5V cuando está en saturación pues se hace un divisor de voltaje con la resistencia de colector conectada al transistor de potencia ubicado en la salida dle receptor, con el fin de bajar esta amplitud a aproximadamente 3V. El circuito queda como se muestra en la figura.


Circuito final.

![ds](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/circuito%20final.jpg)
