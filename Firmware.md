# Contenido:
* [Código del Microcontrolador](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/firmware/SOLINDAR)
* [Diseño principal](Diseño-principal)
* [Rutina del motor](Rutina-del-motor)
* [Protocolo de comunicación](Protocolo-de-comunicación)

### Diseño principal
### Rutina del motor
### Protocolo de comunicación

Para la comunicación entre el microcontrolador y la PC, es necesario definir una trama, la cual es la unidad de envió de datos para transportar la información y que permite en la recepción la extracción de dicha información de manera correcta y ordenada. Es por ello que se realizo la siguiente codificación.
![Protocolo de comunicaciones](Imagenes/Anteproyecto/Protocolo_de_comunicaciones.jpg)

_Trama para la comunicación_

Como podemos observar en la imagen, para identificar el comienzo de la trama se eligió colocar en el byte 0 dos bits en 0, con lo cual podemos identificar el comienzo y sincronizar a partir de este byte la transmisión de la información, los otros 6 bits restantes contendrán data correspondiente a la posición del motor. Para el byte 1 se decidió colocar el primer bit en 1 de sincronización, y el resto de los 7 bits tendrá una parte de la información del sonar. Para los bytes 2 y 3 se utilizo la misma convención, donde se coloca el primer bit en 1 para la sincronización y los siguientes 7 bits contendrán información, para el caso del byte 2 los bits 2 y 3 contendran información del sonar y los 4 restantes información del lidar, el byte 3 solo contendra información del lidar.
