conexión del módulo bluetooth
configuracion del modulo

## Protocolo de comunicaciones

Como se vio ya, en el firmware se realizará el cálculo de la distancia obtenida por medio del ultrasonido. El SONAR, a la máxima distancia (aprox. 3m) devuelve un pulso de duración 36ms=36000us, con lo cual la distancia máxima que se puede medir será 18000us/(58us/cm)=~310cm, el cual es un entero que se puede escribir con 9 bits. Por otro lado, como ya hemos mencionado, la resolución usada para adquirir la señal proveniente del SHARP es de 12 bits permitidos por el ADC del microcontrolador. Además de estos datos, se desea enviar la posición angular del motor de pasos. Dado que la cantidad de pasos del motor es 42 y podemos avanzar con medios pasos eso nos daría 84 medios pasos para recorrer 360°, debido al montaje de hardware solo dispondremos de aproximadamente 270°, por lo que tendremos un máximo de 63 medios pasos que podemos representar con 6 bits. 

Para enviar esta información se propone usar una trama de 4 bytes, con un header de dos bits Low y cada byte, después del primero, con un bit H de cabecera. A continuación se muestra la estructura de la trama a enviar:

![Figura 1](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Protocolo%20(2).png)

