### División del Problema

El sistema a implementar consiste en un sistema de adquisición de datos además de una etapa de actuación en la cual se controla el movimiento de un motor de pasos. Este problema puede separarse en diferentes que realicen las tareas fundamentalmente más sencillas como se muestra a continuación.

![Figura1](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Sist_Adq_img_.png)

La _fuente_ que se muestra en el diagrama se trata de las señales captadas por los sensores que en nuestro caso es la distancia que entre el sensor y un objeto. El sensor de ultrasonido de distancia es un sensor digital y el sensor de infrarrojos de distancia es un sensor analógico, con lo cual se realizará la _adquisición _ de de las señales provenientes de este último por el ADC y la del sensor de ultrasonidos por el analizador digital de _microcontrolador_. Más adelante se discute la necesidad de diseñar un circuito de acondicionamiento para las señales provenientes de los sensores. 

Con el microcontrolador MC9S08QE128 se procesan las señales digitales para obtener la información de las señales de distancia deseadas. Adicionalmente, el micro enviará señales hacia el motor y el sensor de ultrasonidos (trigger) para el control de dichos dispositivos. Se planea implementar un filtrado para la señal proveniente del sensor infrarrojo de distancia, así como codificar los datos para su _transmisión_ usando un protocolo de comunicaciones.

Los datos se transmitirán a la PC vía Bluetooth y serán recibidos por un programa en Processing que corre una _GUI _que  mostrará la posición del objeto en un mapa 2D, almacenará los acontecimientos en un registro y permitirá la selección de de la vista LIDAR, SONAR, FUSION.
