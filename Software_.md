La interfaz será realizada en Processing 3
La misma tendrá en esencia dos funciones principales
### Configuración M/S
En esta función se configurará si la torre está en modo Maestro o escalvo
El modo Maestro será quien envía el mensaje y quien recibe el mismo al final del ciclo
En el modo esclavo sólo se recibirá el mensaje y una vez recibido, se quitará la parte Zn que correspondería al cuadrante que usará esta torre para enviarlo a la siguiente.
### Mensaje a enviar
Una vez configurada la torre en modo Maestro, se le enviará el mensaje que se busca transmitir a través de todas las torres y la ruta que recorrerá el mismo.

A continuación se muestra el diagrama del programa a ejecutar en modo master o slave.

![Figura 1](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/software.png)