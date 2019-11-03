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
* Pin for I/O: **PTA7**
* Direction: **Input/Output**

### Bit2
Bit para enviar el mensaje Q2 para Mover Motor
* Pin for I/O: **PTA6**
* Direction: **Input/Output**

### Bit3
Bit para enviar el mensaje Q3 para Mover Motor
* Pin for I/O: **PTA1**
* Direction: **Input/Output**

### Bit4
Bit para enviar el mensaje Q4 para Mover Motor
* Pin for I/O: **PTA0**
* Direction: **Input/Output**

### Bit5
Bit para comprobar entrada en la medición de LIDAR 1
* Pin for I/O: **PTC0**
* Direction: **Input/Output**

### Bit6
Bit para comprobar entrada en el movimiento de motor
* Pin for I/O: **PTD0**
* Direction: **Input/Output**
### AD1 Conversión Analógica Digital
Adquisición Analógica transformación a Digital para lectura LIDAR
* A/D channel (pin): **PTB3**
* A/D resolution: **12 bits**
* Conversion time: **43us**

### PWM1 Pulse Width Modulation
Generación de Trigger para activar el SONAR
* PWM or PPG device: **TPM31**
* Output pin: **PTC1**
* Interrupt service/event: **Enabled**
* Period: **30ms**
* Starting pulse width: **100us**
* Initial polarity: **high**

### CAP1 Capture 
Conteo de cuanto tiempo dura el Echo del SONAR para calcular la distancia
* Capture device: **TPM21**
* Capture input pin: **PTB4**
* Edge: **Both Edges**
* Interrupt service/event: **Enabled**
* Maximum time of event: **4sec**

### AS1 Asynchro Serial
Comunicación Serial
* Interrupt Service/Event: **Enabled**
* Input buffer size: **4**
* Output buffer size: **4**
* Width: **8bits**
* RxD: **PTB0**
* TxD: **PTB1**
* Baud rate: **115200** (3%)

### TI1 Timer Interrupt
Interrupción que servirá para cambiar de estado, asegurando que pasó el tiempo de reposo del LIDAR antes de tomar la otra medida.
* Interrupt period: **30ms**

### KB1 Keyboard Interrupt
* Pins: **1**
* Pin: **PTA2**
* Pull resistor: **Pull down or no pull**
* Interrupt service/event: **Enabled**