#  Hardware


El hardware consistirá en los circuitos electrónicos de adquisición de señales, propuestos en el apartado [Adquisición de señales](https://github.com/USB-EC3883-III-2019/EC3883-G11/wiki/Adquisici%C3%B3n-de-Se%C3%B1ales-Final), la tarjeta de desarrrollo DEMOQE, los sensores , de los cuales se habla en el apartado mencionado, el motor de pasos y su controlador. Se explica el uso que se les dará a continuación.
#  Sensores
##  SHARP GP2Y0A21YK Analógico
![Figura 1 Sensor Infrarrojo](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/GP2Y0A21YK%20_img.jpg) Figura 1 Sensor Infrarrojo.

Este es un sensor infrarrojo que usaremos para medir distancias, su hoja de datos la podemos encontrar en [GP2Y0A21YK](https://www.sparkfun.com/datasheets/Components/GP2Y0A21YK.pdf) 
### Caracterización de sensor SHARP
Para realizar la caracterización de este sensor utilizamos la ecuación:

![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/CaracterizacionSHARP.PNG)

Donde L es la distancia en cm, y x para nosotros fue el valor leído por el ADC de dicha distancia, tomamos 5 valores de dos distancias para tener una mejor aproximación y el resultado nos dio 
* **a = 387164.943**
* **b = -1.30997**

##  SRF05 Digital
![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/s320110b.jpg)
Este es un sensor de ultra sonido, su hoja de datos la podemos encontrar en [SR05](http://www.picaxe.com/docs/srf005.pdf)
Ya que la documentación de este sensor proporciona una aproximación bastante buena de la medición de las distancias sólo tuvimos que seguir los pasos en el datasheet, a manera de comprobación medimos el campo angular que tiene el sensor y nos dio alrededor de los **40 grados**,
## Demoqe
![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/500px-DEMOQE128%2BMC9S08QE128.png)Figura3 DemoQE

Usaremos la tarjeta de desarrollo DemoQE de freescale, la cual podemos encontrar información en: [DemoQE](http://wikitronica.labc.usb.ve/index.php/Tarjeta_de_Desarrollo_-_DEMOQE128)
## Motor a pasos 
![](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/imagenes/motor.PNG)Motor Thompson

El motor a pasos a utilizar consta de **48 pasos**, dada la antigüedad del mismo no conseguimos la hoja de datos correspondiente al modelo específico, sin embargo Thomson cuenta con un catálogo que tiene uno de características similares: [Catalogo Thomson](https://github.com/USB-EC3883-III-2019/EC3883-G11/blob/master/docs/datasheets/Airpax_Catalog_Idx.pdf)