# Etapas
Trabajará con el diagrama de flujo sugerido en el [anteproyecto](https://github.com/USB-EC3883-III-2019/EC3883-G11/wiki/Firmware_): 

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/PapaCaliente1.png)

## Identificación Master o Slave
Al enviar por comunicación serial si la torre estará en modo master o modo slave, ambos tendrán una etapa de comunicación serial con la PC donde recibirán la orden de master o slave y tendrán una etapa de comunicación infrarroja, donde ambos esperarán que llegue un posible mensaje, bien sea el final del circuito (si está en modo master) o el mensaje a pasar para la siguiente torre (modo slave)
## Comunicación
A la comunicación serial no se le puso ningún limitante, ocurrirá a la velocidad necesaria para la misma, en cambio para asegurar un mensaje limpio en la comunicación infrarroja, decidimos esperar un segundo antes de cambiar al siguiente estado.

Para realizar la modulación de la señal, cumpliendo con los requisitos del receptor infrarrojo TSOP, se incorporó una compuerta AND, la cual tendrá como entradas un pulso generado con PWM de 36kHz y el mensaje modulado con comunicación serial. la salida nos daría el mensaje modulado y listo para ser enviado con el circuito mostrado en [Hardware](https://github.com/USB-EC3883-III-2019/EC3883-G11/wiki/Hardware-CCI)
## Acciones

Las acciones a tomar serían:
* Recepción Serial.
Para saber si estaremos en Master o Slave.
* Recepción Infrarroja.
Para leer un mensaje si estamos en modo slave o leer el mensaje una vez finalizado el recorrido en modo Master
* Lectura de zona a mover.
Aquí no sólo se lee la zona, también se debe cambiar la zona correspondiente a cero antes de pasar el mensaje a la siguiente torre.
* Movimiento hasta la zona.
* Envío por infrarrojo.
* Esperar a la llegada de un mensaje.

## Configuraciones de componentes con Processor Expert:

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/photo_2019-12-09_19-37-40.jpg)

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/photo_2019-12-09_19-37-49.jpg)

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/photo_2019-12-09_19-37-51.jpg)



