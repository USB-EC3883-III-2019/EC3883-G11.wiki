## Implementación de la Interfaz

Se utilizó Processing para diseñar una interfaz con dos funciones principales, la primera: generar los gráficos y simular una pantalla estilo radar para los diferentes tipos de funciones que tendrá la aplicación. En segundo lugar: procesar los datos provenientes del microcontrolador de tal manera que se puedan leer y tomar conclusiones de los mismos.

El objetivo de la interfaz es mostrar las funciones de la aplicación: SONAR, LIDAR, FUSION. Las primeras dos corresponden a los datos tomados después de medir con el sensor de ultrasonido y el sensor infrarrojo, respectivamente. Adicionalmente, la interfaz deberá ejecutar un algoritmo que permita fusionar los datos provenientes de los dos sensores para mejorar la calidad individual de los sensores.

### Estructura del programa a nivel de datos

Los datos se reciben por puerto serial, se utilizan las librería Serial de Processing para el manejo del puerto. Una vez recibidos los datos, el primero paso es desempaquetar de acuerdo el protocolo que utilizó para enviar los datos y a la función que se quiera observar en pantalla. 

Se crearon cuatro funciones que realizan la tarea de mostrar lo que le usuario desee mirar (Sonar, Lidar, etc.) la cuarta función corresponde a una segunda fusión que se explicará más adelante. Estas funciones despliegan las vista de un radar, como se muestra en la figura 1, desempaqueta los datos recibidos, los procesa de acuerdo a la función e imprime sobre la pantalla lo resultados de las mediciones según lo que el usuario desee mirar.

![Figura 1.](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/ima4.jpg)

### Estructura del programa a nivel gráfico

Lo primero que se ejecuta en el programa es la pantalla que se muestra en la figura 2, que consiste en un fondo negro sobre el cual están las líneas que representan el mapa de 270 grados y de radio 80 centímetros. Por otro lado se puede ver 4 botones, habilitados para controlar las vista de las funcionalidades de la aplicación. Cabe destacar que la interfaz es capaz de mostrar cualquier combinación de funciones en pantalla, es decir, se pueden ver simultáneamente, Lidar-Sonar, Lidar-Fusión, etc. Cada botón es capaz de habilitar o deshabilitar la impresión de los datos que le corresponden en pantalla y se mostrara el botón en gris cuando esté desactivada la funcionalidad. Otra característica importante de nuestra interfaz es que una vez que imprime el dato actual, este se almacena y en el siguiente paso se imprimen el dato actual y los anteriores hasta que se completan todos los pasos del motor.

![Figura 2.](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/ima5.PNG) 

### SONAR y LIDAR

En el caso de la función que muestra los datos del SONAR, la única característica diferente con respecto a los otras tres es que el procesamiento del dato recibido consiste en el escalamiento de este por una constante que convierte la información devuelta por el sensor en un valor en centímetros. Hecho esto, se imprime en pantalla al igual que en las demás funciones.  

La función encargada del LIDAR tiene la particularidad de realizar una operación matemática más compleja que un escalamiento pues, como ya se mencionó, la característica de este sensor no es lineal, por lo que el dato recibido se pasa por una función que describe la curva de respuesta del sensor y finalmente se imprime en pantalla.

### Fusión 

La fusión que se llevó a cabo inicialmente consistía en una decisión entre que dato tomar al momento de graficar en pantalla. El criterio de decisión se basa en la incapacidad que tiene el sensor de ultrasonido para detectar pequeñas ranuras entre objetos, debido a su rango angular, en comparación con el sensor de infrarrojo. El criterio utilizado par esta fusión es el siguiente: Si entre la medición de LIDAR y SONAR existe una gran brecha en distancia, se toma LIDAR, si no entonces se tomar SONAR.

Por otro lado, se implementó otra fusión basada en el Teorema Central del Límite y más eficiente desde el punto de vista estadístico. Está Fusión consiste en tomar la medida del sensor de infrarrojo y de ultrasonido, previo cálculo de las varianzas asociadas a cada sensor, y utilizar la siguiente ecuación:

![Figura 3.](https://wikimedia.org/api/rest_v1/media/math/render/svg/85497dd2e47ef06df11095b7060b1233dc2f051f)

Esta última fusión no es capaz de determinar _huecos _tan bien como la primera.