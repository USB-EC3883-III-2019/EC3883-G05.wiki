# Contenido:
* [Código del Microcontrolador](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/firmware/SOLINDAR)
* [Diseño principal](#Diseño-principal)
* [Control del motor](#Control-del-motor)
* [Protocolo de comunicación](#Protocolo-de-comunicación)

### Diseño principal
El programa principal del firmware se maneja principalmente utilizando la base del tiempo del paso del motor, cada vez que se hace un paso se realizan las mediciones y se envían los datos a la PC.

Como el tiempo de paso del motor es relativamente grande en comparación al tiempo de instrucción del microcontrolador, en los tiempos de espera se detiene el clock del CPU con el fin de reducir el consumo de energía.

![Firmware Main](Imagenes/Proyecto/firmware_main.jpg)

_Programa Principal_

El control de paso del motor, así como el de las mediciones de los sensores se realiza a traves de interrupciones, esto evita tener que utilizar funciones bloqueantes que detengan la ejecución del programa a la espera de que ocurra un evento en específico.

![Firmware Main](Imagenes/Proyecto/firmware_interrupt.svg)

_Interrupciones_

### Control del motor
El control del motor se realizó a medios pasos, por lo tanto el encendido y apagado de las bobinas de este se realizó con la siguiente codificación 

![Motor Sequence](Imagenes/Proyecto/MotorSequence.png)

_Secuencia del motor_

Como se debe realizar un barrido del motor sin que se de un giro completo, se definió el siguiente algoritmo para poder hacer el barrido entre unos límites de paso predefinidos

![Motor Routine](Imagenes/Proyecto/MotorRoutine.jpg)

_Rutina del motor_

### Protocolo de comunicación

Para la comunicación entre el microcontrolador y la PC, es necesario definir una trama, la cual nos permite transportar la información y que la recepción la extracción de esta sea de manera correcta y ordenada.

Es por ello que se realizo la siguiente codificación.

![Protocolo de comunicaciones](Imagenes/Anteproyecto/Protocolo_de_comunicaciones.svg)

_Trama para la comunicación_
