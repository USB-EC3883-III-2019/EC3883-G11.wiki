## Interfaz del Usuario

Para implementar el software por el cual se visualizará la información se propone el uso de **Processing 5** debido a su sencilla sintaxis y herramientas para la implementación de gráficos y objetos orientados al diseño y programación de interfaces del usuario, además, se tiene experiencia en la programación bajo este ambiente. 

Processing, como hemos constatado en proyectos anteriores, posee una librería Puerto Serial la cual nos permitirá recibir los datos enviados a través del protocolo comunicaciones que, como se menciona en el apartado [Transmisión](https://github.com/USB-EC3883-III-2019/EC3883-G11/wiki/Transmisi%C3%B3n) nos enviará la información proveniente del SONAR, LIDAR y la posición del motor.

![Figura 1](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/Software%20GUI.png) Figura 1.

En la figura 1 se muestra el diagrama de flujo del software. En resumen, se espera que hayan datos en el puerto serial para proceder a hacer las conversiones (suponiendo que la duración de ejecución del programa es menor que la velocidad de recepción de datos) y desplegar la vista en el modo escogido: SONAR, LIDAR, FUSION. Una vez se muestra la posición del objeto se vuelve a esperar la recepción del resto de los datos.