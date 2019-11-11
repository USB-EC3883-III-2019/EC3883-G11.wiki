Usando Codewarrior 10.6 crearemos un firmware capaz de hacer lo siguiente:
### Recibir por serial 
Esto sería para la comunicación con la interfaz para modificar modo M/S y el mensaje que se quiere enviar.
### Lectura de infrarrojo
Esta lectura se realizará para poder recibir el mensaje a transmitir desde otra torre y saber a que cuadrante deberá ser enviado el mensaje a continuación.
### Calibración
Una vez recibido el mensaje a enviar, sea por puerto serial o por lectura del sensor infrarrojo, se debe apuntar el emisor de infrarrojo hacia la torre que se enviará a continuación.
### Enviar mensaje
Ya que el mensaje se debe enviar usando el emisor de infrarrojo, se debe codificar y modular dicho mensaje para su apropiada recepción en la siguiente torre.

El diagrama de funcionamiento propuesto es el siguiente:

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/PapaCaliente1.png)

**Nota**: Se recomienda realizar un pequeño barrido para que al enviar el mensaje la recepción sea certera, por lo tanto se recomienda una vez calibrada la torre hacia la receptora, moverse alrededor del punto de calibración para garantizar el la recepción adecuada del mismo.