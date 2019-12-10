## Interfaz del usuario

La interfaz para este proyecto fue una programa simple realizado en Processing 3 cuya novedad es la recepción de información por teclado, permitiendo que el usuario pueda ingresar el mensaje a enviar, a través de infrarrojo. La interfaz permite escoger entre el modo esclavo o el modo maestro, esta información se introduce a través de teclado y define el comportamiento del sistema en lo sucesivo. Una vez el mensaje es enviado por primera vez, el mensaje puede llegar a ser cambiado siempre y cuando se siga eligiendo el modo MASTER. 

## Modo Master

En el modo maestro, se introduce el mensaje y las zonas a las cuales debe apuntar la torre cada vez que le llegue un mensaje. Esta información se codifica en el protocolo de comunicaciones definido en el anteproyecto y se envía a través del puerto serial hacia el microcontrolador. Luego el programa espera a que llegue el mismo mensaje que se envió y finalmente lo muestra en pantalla.

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/imagen%20interfaz.PNG)



## Modo Slave

En el modo esclavo, una vez que el usuario a definido el modo, el programa espera a que le llegue algún mensaje y lo muestra en pantalla.

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/interfaz%20slave.png)

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/interfaz%20slave%201.PNG)


