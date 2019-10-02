# Anteproyecto SOLINDAR

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Solindar.jpg)

_Prototipo SOLINDAR_

## Descripción del Proyecto
El presente proyecto consiste en el desarrollo de un prototipo de un dispositivo SONAR-LIDAR 2D, capaz de detectar la distancia de objetos a través de diferentes estrategias, como lo son la medición de distancia a través de sensores de ultrasonido y de luz infrarroja. 

La información será enviada por Bluetooth a la PC en donde serán procesados los datos de los sensores y serán presentados en una interfaz gráfica.

### Recursos utilizados:
- DEMOQE128 con microcontrolador [MC9S08QE128](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/MC9S08QE128RM.pdf)

- Módulo Bluetooth [eb501-SER](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/A7-UM-ebSerial.pdf)

- Sensor Infrarrojo [SHARP_GP2Y0A21YK](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/datasheet_SHARP_GP2Y0A21YK.pdf) (SONAR)

- Sensor Ultrasónico [SRF05](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/medidor_ultrasonico_srf05.pdf) (LIDAR)

- Motor paso a paso unipolar [Datasheet](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/Stepper_Motor_Technology.pdf)


## Diseño

* **Diseño Básico**

El esquema general del sistema completo es el presentado a continuación, de aquí nuestros esfuerzos serán principalmente en los dos últimos bloques que componen el desarrollo del firmware para la medición de las señales SONAR/LIDAR,  procesamiento y transmisión de datos a la PC, por otro lado el desarrollo del software en PC viene dado por la interfaz gráfica para el usuario.

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20dise%C3%B1o%20basico.jpg) 
_Diagrama de bloques sistema completo_

* **Diseño Específico: Hardware**

A su vez el sistema del motor de pasos esta compuesto por varias etapas como se muestra en la figura, que son de importancia para poder realizar el control de manera fluida y efectiva.
Para ello se generarán desde el microcontrolador una secuencia de bits que serán recibidas por el driver para manejar el accionamiento de bobinas adecuadamente.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20Hardware.jpg)
_Diagrama de bloques Hardware_


* **Diseño Específico: Firmware**

Para el diseño del firmware, se dividió en bloques por procesos que el microcontrolador debe realizar.

El proceso contempla el muestreo de las señales provenientes de los sensores, el procesamiento y filtrado de los datos, empaquetado de datos y la transmisión de estos a la PC vía Bluetooth.

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20firmware.jpg)
_Diagrama de bloques Firmware_

## Firmware

A continuación se presentan la lógica a utilizar en el programa principal del microcontrolador, así como sus interrupciones y rutinas de interés.


### Programa Principal

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/firmware_main.png)

### Interrupciones

- **Interrupción Externa**

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/firmware_int_ext.png)

- **Interrupción de Timer**

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/firmware_int_timer.png)

#### Rutinas

- **Control de Motor**

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/firmware_routine_motor.png)

## Software

La interfaz gráfica se encargará de establecer la conexión por el puerto serial virtual con el Bluetooth del módulo conectado al microcontrolador.

El usuario sera capaz de elegir en dicha interfaz, si desea visualizar el sistema de tipo SONAR, LIDAR o su fusión. Es por ello que la fusión de dichos sensores para mejorar la localización de objetos se hará en dicho programa, debido a que el poder de procesamiento en PC es mas alto comparado con el microcontrolador. Finalmente dicha interfaz mostrará al usuario la localización de objetos en su entorno en tiempo real.

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20flujo%20software.JPG)

_Diagrama de flujo Software_

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20flujo%20desempaquetado.JPG)

_Diagrama de flujo Desempaquetado_

## Protocolo de comunicación

Para la interpretación deseada en la interfaz gráfica, es necesario la recepción de 3 tipos de datos. El primero es la posición del motor para saber hacia donde se están apuntando los sensores. Luego son necesarios los datos del SONAR y del LIDAR, para el primero utilizaremos 9 bits. Por otro lado para el LIDAR, utilizaremos 12 bits debido a que es la máxima resolución brindada por el ADC, la cual es necesaria debido a la complejidad de la curva del sensor.

Estos datos serán incorporados en una trama de 4 bytes, que se presenta a continuación:

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Protocolo%20de%20comunicaciones.jpg)
_Diagrama protocolo de comunicación_

## Esquema de trabajo

Finalmente distribuiremos el trabajo a lo largo del proyecto de la siguiente manera, tomando en cuenta las semanas y actividades.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Gantt%20Diagram.svg)
_Esquema de trabajo_