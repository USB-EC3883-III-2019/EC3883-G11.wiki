## Hardware 

Para esta parte del proyecto se incorporan dos nuevos elementos: el receptor de infrarrojo TSOP1136 y el emisor de infrarrojo NTE30047, que se utilizarán para implementar la comunicación entre torres.

### Receptor infrarrojo de PCM TSOP1136 

![figura 1](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/TSOP.jpg)

El módulo tiene incorporado un foto-receptor, un sistema de control de ganancia contra perturbaciones y un demodulador de PCM con lo que, al recibir la señal con el mensaje modulado en PCM, el modulo devolverá la señal del mensaje. 

El modulo funcionará correctamente si el mensaje se modula a una frecuencia cercana a la frencuencia del filtro pasabanda que está incorporado y es de 36kHz.

Para adquirir la señal de mensaje devuelta por el módulo se utiliza un circuito de acondicionamiento, con el fin de proteger el la tarjeta DEMOQE y protección contra perturbaciones provenientes de la alimentación, como el que se muestra en la figura 2.

figura 2.

El capacitor de 0.1uF se usa para disminuir perturbaciones de alimentación y el divisor de tensión se usa para atenuar la señal de output.

### Emisor NTE30047

![Figura 3](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/NTE.jpg)

El emisor se trata de un diodo emisor infrarrojo, que estará conectado a un circuito de potencia en configuración amplificador emisor común BJT. Se añade una resistencia de colector para controlar la corriente que circula a través del diodo, se quiere que esta corriente esté máximo a 20% por debajo de la corriente máxima que puede circular por el diodo (150mA). 

En la base del BJT se conectará la salida del microcontrolador por la cual sale la señal PCM con el mensaje a transmitir.
figura 4.

