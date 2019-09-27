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
_Diagrama de bloques del sistema completo_

* **Diseño Específico: Hardware**

A su vez el sistema del motor de pasos esta compuesto por varias etapas como se muestra en la figura, que son de importancia para poder realizar el barrido de manera fluida y efectiva, ademas de obtener medidas precisas, lo cual es esencial para las muestras tomadas por los sensores de SONAR/LIDAR para detectar correctamente los objetos dentro del rango comprendido por el motor de pasos. Para ello se generarán desde el microcontrolador una secuencia de bits que serán recibidas por el driver para manejar el accionamiento de bobinas adecuadamente.
![](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Imagenes/Diagrama%20de%20bloques%20Hardware.jpg)
_Diagrama de bloques del Hardware_

* **Diseño Específico: Firmware**

## Funcionamiento

* **Diagrama en bloques: Firmware**

* **Diagrama en bloques: Software**

* **Protocolo de comunicación**

