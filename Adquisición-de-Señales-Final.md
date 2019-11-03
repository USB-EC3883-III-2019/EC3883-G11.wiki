## Sensores

Se utilizará el sensor de ultrasonido de distancias SRF05 y el sensor de infrarrojos de distancia GP2Y0A21YK, digital y analógico respectivamente. 

![Figura 1](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/s320110b.jpg)
Figura 1.
### SRF05 Digital

Consta de cuatro pines, como se muestra en la figura 1, además de la alimentación y GND, son los correspondientes a la entrada (trigger) y el la salida (echo) la cual es un pulso cuya duración es proporcional a la distancia lineal a la que se encuentra el objeto detectado. 

![Figura 2](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/s320110c.gif)
Figura 2.

Para poner en funcionamiento el sensor se debe escribir en el pin de trigger un pulso de al menos 10us, luego el sensor envía 8 pulsos de ultrasonido y se genera la señal de echo la cual es la señal que no interesa para leer. Para calcular la distancia en cm detectada por el sensor se divide la duración del pulso de echo por 58.

Para adquirir la señal de echo devuelta por el sensor de ultrasonidos se propone un circuito para acondicionar esta señal con el fin de proteger al microcontrolador. A continuación se muestra un circuito de acondicionamiento que fue utilizado en proyectos previos junto con el sensor de ultrasonido, es necesario solo parte de este circuito y su función es la de negar y atenuar la señal digital para ser recibida por los pines de entrada del microcontrolador, adicionalmente se añade un diodo Zener como protección extra.

![Figura 3](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/aqd_ultrasonido.png)
Figura 3.

### GP2Y0A21YK Analógico

![figura 4](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/GP2Y0A21YK%20_img.jpg) Figura 4.

El sensor de infrarrojo funciona enviando un haz de luz infrarroja y detectando, mediante triangulación, la luz reflejada. Los pines del sensor son apenas tres y se muestran en la figura 4: Tierra, Alimentación y Vout. A diferencia del sensor de ultrasonidos, la respuesta de este sensor no es proporcional a la distancia medida sino que tiene una respuesta como se muestra en la siguiente imagen.

![figura 5](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Curva%20V%20vs%20D%20sensor%20SHARP.jpg) 
Figura 5.

De aquí se tiene que para poder hacer los cálculos, que permitan conocer la distancia medida, es necesario caracterizar analíticamente la curva de la respuesta. Ya que la curva es aproximadamente un exponencial negativa, se propone aproximarla mediante la fórmula _V(d)=a*d^b_, donde a y b son constantes a determinar. Esto se puede lograr realizando dos mediciones y resolviendo para a y b.

Según la curva del sensor, para materiales que reflejan hasta el 90% de la luz emitida por el dispositivo, la respuesta puede llegar a superar los 3V sin llegar sobrepasar los 3.5V. Se propone un circuito de adquisición que permita aislar las impedancias y atenuar la respuesta del sensor para que esta no sobrepase los 3V, adicionalmente se podría utilizar un zener de 3V como media preventiva.

![figura 6](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/adq_analo_sharp.PNG) 
Figura 6.

## Adquisición mediante el ADC y el Analizador Lógico del microncontrolador

Para el sensor de ultrasonidos se utilizará el analizador lógico del microcontrolador, el analizador lógico se puede habilitar haciendo uso del Jumper 11 y pueden usarse los pines PTC0 y PTC1, que corresponden a los que se muestran en la figura 7.

![figura 8](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/pines1.gif) Figura 8.

El sensor analógico se conecta a uno de los pines PTD que pueden habilitarse como inputs a través de los jumpers. La elección se hace por conveniencia, ya que estos pines se encuentran en el mismo lado del conector de pines. 