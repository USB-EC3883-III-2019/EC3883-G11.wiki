# Firmware
![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Firmware_00.png) Figura 1 Diagrama de Firmware 
## Resumen
En este diagrama podemos observar el funcionamiento planteado para el firmware, enfocado en los procesos necesarios para la recolección de datos referentes a las distancias medidas por los sensores para así poder estimar la posición de objetos alrededor de nuestro SOLINDAR. Ya que la posición será medida angularmente contando los pasos que avanzamos con el motor de pasos, esto será lo que nos permita saber si llegamos al tope angular, por derecha o izquierda, cambiando el sentido de rotación del motor, mientras esté el motor en movimiento se realizará el filtrado y empaquetamiento de los datos adquiridos con ambos sensores, para luego enviarlos, si el movimiento del motor no ha culminado, esto será medido empíricamente usando los manuales de referencia, el micro esperará antes de realizar la próxima lectura.

Trabajamos manteniendo este esquema, sólo que al final tomamos 3 lecturas de LIDAR y 4 de SONAR con la siguiente máquina de estados
## Lectura
La lectura de los sensores será realizada según la figura 2:

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Diagrama_LecturaFinal.png) Figura 2 Diagrama de Lectura

Aquí podemos observar como realizaremos la adquisición de las lecturas según los sensores a utilizar. El sensor que nos da más problemas es el LIDAR ya que para tomar una segunda medida éste debe esperar al menos 25ms según el datasheet, en este tiempo podemos realizar al menos dos mediciones del SONAR, ya que la distancia máxima que buscamos detectar es 80cm, el SONAR tarda en realizar dicha medición poco menos de 5ms, por ello tomamos una del lidar, luego dos del sonar y esperamos a que pasen 30 ms para medir de nuevo LIDAR, repetimos el proceso hasta tener 3 mediciones del LIDAR y pasamos a empaquetar, enviar y mover el motor, luego esperamos para realizar la primera medición del LIDAR.

## Filtrado
Para obtener un dato de mayor precisión, procedimos a filtrar los datos adquiridos con un simple promedio de datos, ésto nos permite un filtrado sencillo y rápido de los datos adquiridos por los sensores. Ya que el filtro puede encenderse y apagarse utilizando un botón, éste encenderá o apagará un flag que será el que determine si los datos se filtran o no.

## Configuración de Componentes

### Bit1
Bit para enviar el mensaje Q1 para Mover Motor

### Bit2
Bit para enviar el mensaje Q2 para Mover Motor

### Bit3
Bit para enviar el mensaje Q3 para Mover Motor

### Bit4
Bit para enviar el mensaje Q4 para Mover Motor

### Bit5
Bit para comprobar entrada en la medición de LIDAR 1

### Bit6
Bit para comprobar entrada en el movimiento de motor

### ADC1
Adquisición Analógica transformación a Digital para lectura LIDAR

### PWM1
Generación de Trigger para activar el SONAR

### CAP1
Conteo de cuanto tiempo dura el Echo del SONAR para calcular la distancia

### ASR
Comunicación Serial




