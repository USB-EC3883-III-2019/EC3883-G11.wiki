El objetivo de este proyecto es partiendo del anterior, utilizando su hardware, conectar las torres entre ellas a través de comunicación infrarroja para enviar en principio una palabra, que la misma recorra un circuito que se le indicará a la torre maestra, la cuál enviará el primer mensaje.

La interfaz será donde se escribirá el mensaje a enviar, y la que configurará la torre en modo maestro o esclavo. Dentro del mensaje se colocará la ruta por cuadrantes que debe recorrer el mismo. Una vez iniciado el ciclo de envío del mensaje, éste se irá pasando torre a torre hasta que el mensaje sea recibido por la torre maestra.

## Comunicación
La comunicación no sólo ocurrirá entre torres, también ocurrirá entre las computadoras y los DemoQE a través de una interfaz propia las cuales identificaremos como:

### Comunicación Serial
Utilizando el puerto serial del DemoQE, a través de la interfaz que crearemos nosotros se realizará la comunicación para poder configurar la torre en modo esclavo o maestro y enviar el mensaje. El protocolo de c

### Comunicación Infrarroja
La comunicación infrarroja será la utilizada para comunicar entre torres, contaremos con un receptor [TSOP1136](https://github.com/ncertad/USB-EC3883/blob/master/docs/componentes/TSOP1136.pdf) y para emitir usaremos un LED infrarrojo.
## Calibración
Este será el proceso donde se detectará la torre receptora según el cuadrante al cual se debe enviar el mensaje, se debe direccionar el mismo al receptor de la siguiente torre
