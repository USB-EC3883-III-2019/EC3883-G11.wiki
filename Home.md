##  Universidad Simón Bolívar
### EC3883-Laboratorio 3 de Proyectos- Grupo 11

## SOLINDAR

El objetivo de este proyecto es construir un SONAR/LIDAR de bajo costo haciendo uso de dos sensores: El sensor de ultrasonido y el sensor infrarrojo de distancia. La rotación la proveerá un motor de pasos sobre el cual se colocan los sensores. La información detectada por los sensores será transmitida a la PC vía Bluetooth, donde se reflejará a través de una interfaz interactiva con el usuario.

Un LIDAR (Laser Imaging Detection and Ranging) es un dispositivo que permite detectar la distancia entre la posición del objeto y la del dispositivo mediante un haz. Por otro lado el SONAR (Sound Navigation And Ranging) tiene una función equivalente aunque la idea es emitir pulsos sonoros en lugar de una onda electromagnética. 

Para implementar el SONAR/LIDAR se usará el sensor de ultrasonido de distancia y el sensor infrarrojo de distancia, respectivamente. Finalmente se quiere incorporar las mejores prestaciones que ofrece cada dispositivo para mejorar la funcionalidades que no se pueden conseguir de cada uno por separado.

## Circuito Cerrado Infrarrojo
El objetivo de este proyecto es partiendo del anterior, utilizando su hardware, conectar las torres entre ellas a través de comunicación infrarroja para enviar en principio una palabra, que la misma recorra un circuito que se le indicará a la torre maestra, la cuál enviará el primer mensaje.

La interfaz será donde se escribirá el mensaje a enviar, y la que configurará la torre en modo maestro o esclavo.
Dentro del mensaje se colocará la ruta por cuadrantes que debe recorrer el mismo.
Una vez iniciado el ciclo de envío del mensaje, éste se irá pasando torre a torre hasta que el mensaje sea recibido por la torre maestra.




Miguel Ángel Labrador 12-10423 

José Manuel Calderón  13-10199
