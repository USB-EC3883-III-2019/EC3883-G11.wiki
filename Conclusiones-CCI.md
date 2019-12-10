## Conclusiones

Inicialmente, se quería que la primera parte del proyecto, a saber, la detección de posición mediante la fusión LIDAR y SONAR, permitiera la localización del receptor de la torre a la que se quisiera enviar el mensaje. El problema con esta función estuvo en las características de los sensores: El sensor de infrarrojo tiene un alcance radial de apenas 80 cm aunque su rango de cobertura lineal es fino, el sensor de ultrasonido posee un mayor alance radial pero un gran rango angular. Aunque el sensor de infrarrojos pudo haber funcionado si limitamos la posición de las torres a menos de 80 cm, en este rango el receptor TSOP funciona extremadamente bien, sin importar la dirección en la que el emisor esté transmitiendo dentro de dicho rango.

Finalmente, se decidió eliminar el uso de lo sensores de este proyecto, con lo cual el envío del mensaje se hace a una dirección prefijada por el usuario con el fin de localizar la torre y se envía el mensaje repetidas veces, en la misma dirección para lograr la transmisión.

### Vídeo demostración de funcionamiento:
[Click aquí para ver vídeo.](https://youtu.be/rA3Au8yQnIQ)