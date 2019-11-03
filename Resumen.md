## Implementación del SOLINDAR

El proyecto se llevó a acabo realizando varias tareas en paralelo, de acuerdo a la división del problema. 

Las primeras tareas que se llevaron a cabo son: controlar el motor de pasos utilizando la tarjeta de desarrollo DEMOQE e implementar los circuitos de adquisición y protección necesarios para recibir la señales provenientes de los sensores SHARP y SRF05. Adicionalmente a los circuitos de protección, se utilizó un circuito regulador de 5V para alimantar los sensores y el motor.

El sensor infrarrojo SHARP solo necesita ser alimentado con 5V, sin embargo, el sensor de ultrasonido requiere una señal de trigger para enviar una señal de pulsos de ultrasonido para realizar una medición de manera que, la siguiente tarea, consistió en programar el componente PWM del Processor Expert para ejecutar este pulso y habilitar el sensor. 

Con los sensores funcionando correctamente se procede a realizar la siguientes dos tareas que fueron: adquirir las señales de los sensores para poder ser filtradas y transmitidas y comenzar la programación de la interfaz en Processing.

El sensor SRF05 es un sensor digital y funciona devolviendo un pulso digital cuya duración es proporcional a la distancia del objeto que detectó. Es por este motivo que para adquirir los datos provenientes del él, se utilizó el componente Capture del Processor Expert para medir la duración del pulso. Por otro lado, el sensor SHARP es analógico, con lo cual se utilizó el ADC con una resolución de 12 bits para muestrear la señal proveniente del sensor. 

El proceso de programación de la interfaz consistió, como en proyectos anteriores, en recibir la data codificada bajo el protocolo propuesto y decodificarla para ser procesada en el mismo software, además de generar los gráficos y simulaciones necesarias para representar el significado de los datos y que sean inteligibles para el usuario.
