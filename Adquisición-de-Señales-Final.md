## Adquisición de las señales provenientes de los sensores

Para alimentar los sensores, el motor y los integrados se usaron 5V provenientes de un regulador de voltaje de 5V, como medida de protección. Se utilizó un LED para detectar el correcto funcionamiento de la fuente regulada.

Como media de protección para el DEMOQE las señales provenientes de los sensores se hacen pasar por un canal analógico constituido por un divisor de tensión con ganancia  y posteriormente por dos seguidores, implementados con el LM324. La idea es bajar los 5 voltios de la señal de Echo proveniente del sensor de ultrasonido y bajar la ganancia de voltaje, a una distancia de 10 centímetros (poco más de 3V) del sensor infrarrojo. 

El canal de adquisición analógico y la fuente regulada se pueden observar en la figura 1.
![Figura 1.](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/ima3.jpg)Figura 1.

Una vez que se realizaron las pruebas con la interfaz, se pudo observar que la señal proveniente del sensor infrarrojo mostraba ruido, el cual se vuelve significativo al tomar medidas de distancias mayores que 30 cm. La curva del sensor nos indica que a medida que se toman medidas de distancia mayores, la respuesta de voltaje del sensor se hace más pequeña, además la ganancia del sensor se está atenuando aún más debido al canal. Se propuso como solución, para mejorar el estado de la señal después de pasar por el canal analógico, eliminar el divisor del voltaje. El riesgo de esta decisión está en la ganancia de la señal a distancias pequeñas, puesto que el voltaje obtenido pudiera dañar al microcontrolador. Por este motivo se procedió a evaluar empíricamente los valores de voltaje devueltos por la señal a distancias bajas, en especial a los 10 cm (distancia mínima que se estableció para obtener un correcto funcionamiento del sensor infrarrojo). De las observaciones de estas mediciones se concluyó que el sensor no lograba llegar a los 3V al sensar objetos muy cercanos a él. De esta forma, se eliminó el divisor de tensión y se logró mejorar un poco el estado de la señal a distancias mayores que 30 cm.

Ya que dentro del circuito interactuan distintos elementos, como el motor y los sensores, hay que tener especial cuidado con el manejo de tierras y la ubicación de capacitores de bypass. Para este circuito se conectaron las tierras de los sensores y el motor directamente a la tierra del regulador de 5V sin utilizar puentes, esto con el fin de evitar que la mayor parte ruido de estos componentes si infiltre dentro del circuito y contamine las señales de los sensores. Así mismo se utilizaron los condensadores de bypass directamente en la alimentación de cada sensor, se puedo comprobar la eficiencia de mantener esta práctica durante todo el desarrollo del proyecto. La disposición de los sensores, así como el motor se muestran en la figura 2.

![Figura 2.](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/ima1.jpg) Figura 2.

