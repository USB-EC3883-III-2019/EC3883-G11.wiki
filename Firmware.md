# Firmware
![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Firmware_00.png) Figura 1 Diagrama de Firmware 
## Resumen
En este diagrama podemos observar el funcionamiento planteado para el firmware, enfocado en los procesos necesarios para la recolección de datos referentes a las distancias medidas por los sensores para así poder estimar la posición de objetos alrededor de nuestro SOLINDAR. Ya que la posición será medida angularmente contando los pasos que avanzamos con el motor de pasos, esto será lo que nos permita saber si llegamos al tope angular, por derecha o izquierda, cambiando el sentido de rotación del motor, mientras esté el motor en movimiento se realizará el filtrado y empaquetamiento de los datos adquiridos con ambos sensores, para luego enviarlos, si el movimiento del motor no ha culminado, esto será medido empíricamente usando los manuales de referencia, el micro esperará antes de realizar la próxima lectura.
## Lectura
La lectura de los sensores será realizada según la figura 2:
![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Lectura.png) Figura 2 Diagrama de Lectura

Aquí podemos observar como realizaremos la adquisición de las lecturas según los sensores a utilizar. Ya que la distancia máxima que puede medir el ultra sonido, la onda tardará aproximadamente 36ms, en ese tiempo podemos realizar dos mediciones con el sensor infrarrojo promediamos ambas mediciones y siendo más confiable la medida.
## Filtrado
Una vez caracterizados los sensores y medidas algunas variables como el tiempo que tarda el motor en dar un step, sabremos el tiempo que tarda en dar un paso, con este dato procederemos a diseñar un filtro para mejorar las mediciones realizadas por ambos sensores.


