# Anteproyecto SOLINDAR

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Solindar.jpg)

_Prototipo SOLINDAR_

## Descripción del Proyecto
El presente proyecto consiste en el desarrollo de un prototipo de un dispositivo SONAR-LIDAR 2D, capaz de detectar la distancia de objetos a través de diferentes estrategias, como lo son la medición de distancia a través de sensores de ultrasonido y de luz infrarroja. 

El SOLINDAR será implementado sobre una tarjeta de desarrollo DEMOQE128, donde ademas de integrar las estrategias de detección, se debe programar el funcionamiento de un motor de pasos para que este funja como base movilizadora de ambos sensores que permitirá detectar los objetos dentro de un rango en específico. El diseño de dicho dispositivo esta basado en la adquisición de la señales por la placa, filtrado de dichos datos obtenidos dentro del microcontrolador y transmisión a través de bluetooth, para su posterior procesamiento y visualización sobre la pantalla de una PC.

Además del diseño y prueba del hardware (Canal de adquisición de datos/Motor de pasos), así como del firmware (Filtrado de datos y empaquetado de datos), el proyecto contempla un desarrollo en software (interfaz gráfica) que permite a el usuario seleccionar el tipo de vista SONAR/LIDAR/SOLINDAR, además de observar el mapa 2D con la posición actual del sistema. Asimismo, este software permite el almacenamiento de dichos datos en un log dentro de la PC que corre la aplicación. 

## Diseño

* **Diseño Básico**

El esquema general del sistema completo es el presentado acontinuación, de aquí nuestros esfuerzos serán principalmente en los dos últimos bloques que componen el desarrollo del firmware para la generación de las señales SONAR/LIDAR, su detección, procesamiento y luego enviado a PC, por otro lado el desarrollo del software en PC viene dado por la interfaz gráfica para el usuario.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20dise%C3%B1o%20basico.jpg) 
_Diagrama de bloques sistema completo_

* **Diseño Específico: Hardware**

A su vez el sistema del motor de pasos esta compuesto por varias etapas como se muestra en la figura, que son de importancia para poder realizar el barrido de manera fluida y efectiva, ademas de obtener medidas precisas, lo cual es esencial para las muestras tomadas por los sensores de SONAR/LIDAR para detectar correctamente los objetos dentro del rango comprendido por el motor de pasos. Para ello se generarán desde el microcontrolador una secuencia de bits que serán recibidas por el driver para manejar el accionamiento de bobinas adecuadamente.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20Hardware.jpg)
_Diagrama de bloques Hardware_

Los sensores a implementar son un Devantech SRF04/05 para el SONAR, con un rango de alcance de 1,7-431 centímetros, y un Sharp GP2Y0A21YK para el LIDAR con un rango de alcance de 10-80 centímetros. Por último se utilizará un modulo de bluetooth eb501-SER para establecer la comunicación con la PC. 

* **Diseño Específico: Firmware**

Para el diseño del firmware (microcontrolador), se dividió en bloques por procesos que el microcontrolador debe realizar, luego de la detección de las señales por parte de los diferentes sensores. En principio es el encargado de muestrear la señal a través del ADC, luego se encarga de procesar dichas señales a traves de un filtro digital de tipo FIR, con coeficientes previamente calculados. Luego del filtrado se procede a realizar los ajustes para las mediciones de distancia dependiendo de cada sensor, ancho de pulso (SONAR), voltaje (LIDAR). Por último se realiza el empaquetado de datos según el protocolo de comunicación seleccionado para enviar los datos al módulo de bluetooth. 
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20firmware.jpg)
_Diagrama de bloques Firmware_

## Firmware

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

La interfaz gráfica se encargará de establecer la conexión por el puerto serial virtual con el bluetooth del módulo conectado al microcontrolador. Para este proyecto la implementación de datos sera unidireccional (microcontrolador-PC). Asimismo, el usuario sera capaz de elegir en dicha interfaz, si desea visualizar el sistema de tipo SONAR, LIDAR o su fusión. Es por ello que la fusión de dichos sensores para mejorar la localización de objetos se hará en dicho programa, debido a que el poder de procesamiento en PC es mas alto comparado con el microcontrolador. Finalmente dicha interfaz mostrará al usuario la localización de objetos en su entorno en tiempo real.  
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20flujo%20software.JPG)

_Diagrama de flujo Software_

![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20flujo%20desempaquetado.JPG)

_Diagrama de flujo Desempaquetado_

## Protocolo de comunicación

Para la interpretación deseada en la interfaz gráfica, es necesario la recepción de 3 tipos de datos. El primero es la posición del motor para saber hacia donde se están apuntando los sensores, para ello utilizaremos 6 bits con lo que tenemos 64 posiciones para barrer 270°. Luego son necesarios los datos del SONAR y del LIDAR, para el primero utilizaremos 9 bits, debido a que la distancia mas grande a medir es de 431 centimetros. Por otro lado para el LIDAR, utilizaremos 12 bits debido a que es la máxima resolución brindada por el ADC, la cual es necesaria debido a la complejidad de la curva del sensor. Finalmente comprimiremos dichos datos en 4 bytes de la siguiente manera.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Protocolo%20de%20comunicaciones.jpg)
_Diagrama protocolo de comunicación_

## Esquema de trabajo

Finalmente distribuiremos el trabajo a lo largo del proyecto de la siguiente manera, tomando en cuenta las semanas y actividades.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Gantt%20Diagram.svg)
_Esquema de trabajo_