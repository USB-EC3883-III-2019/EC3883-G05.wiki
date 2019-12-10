# Comunicación entre torres
![](Imagenes/Anteproyecto/Comunicacion_torres.jpg)    
_Topología  comunicación entre torres_

## Introducción al proyecto:
El presente proyecto consiste en el desarrollo de un dispositivo, capaz de transmitir y recibir mensajes entre dispositivos iguales, situados arbitrariamente en el espacio mediante comunicación por infrarrojo. Para establecer el siguiente protocolo, se contará con una torre maestra, modificable por interfaz gráfica, la cual sera la encargada de recibir el mensaje que desea enviar y las zonas donde están ubicadas las demás torres. Por otro lado las torres esclavas, serán encargadas de recibir el mensaje de la torre anterior, eliminar su zona de ubicación y retransmitir el mensaje según la zona enviada en la trama. Además del conocimiento previo de la zona de ocupación de la siguiente torre, el dispositivo sera capaz de ajustar la posición del receptor infrarrojo mediante estrategias de detección LIDAR, SONAR o FUSIÓN. Para ello, es necesario que el proyecto cumpla con las siguientes especificaciones técnicas:

* Comunicación bidireccional, para la transmisión entre el microcontrolador y la PC.
* Protocolo de comunicaciones para la transmisión de datos desde el microcontrolador a PC, PC a microcontrolador y entre microcontroladores.
* Onda modulada de 36kHz (señal asíncrona y PWM) para uso de TSOP1136 (receptor infrarrojo).

Para completar los requerimientos es necesario el diseño y prueba del hardware(Canal de adquisición de datos/Modulación de la señal). El desarrollo de las especificaciones técnicas se realizan a través del firmare, con el que configuramos el funcionamiento de sensores, secuencia de motor de pasos, protocolo de comunicación entre torres y generación de la señal modulada para el emisor infrarrojo. Por último se utilizara un lenguaje de alto nivel (MATLAB), para el desarrollo de una aplicación gráfica para el sistema embebido, la cual despliegue en pantalla un menú interactivo, amigable con el usuario para suministrar los datos necesarios para la comunicación y recepción del mensaje.

## Contenido:

* [Hardware](https://github.com/USB-EC3883-III-2019/EC3883-G05/wiki/Hardware-B)
* [Firmware](https://github.com/USB-EC3883-III-2019/EC3883-G05/wiki/Firmware-B)
* [Software](https://github.com/USB-EC3883-III-2019/EC3883-G05/wiki/Software-B)

## Ejecución del proyecto:

En la siguiente imagen se muestra el montaje final de nuestra implementación del hardware, donde se puede observar en la parte superior el circuito regulador a 5 voltios, además de los respectivos circuitos de acondicionamiento y protección para cada sensor implementado. En la parte central podemos observar la compuerta "AND" con ambas señales provenientes del microcontrolador (PWM y mensaje asíncrono).

![](Imagenes/Proyecto/Montaje_2.jpeg)    
_Montaje Principal_

Por ultimo observamos la interfaz de usuario con el campo donde el usuario puede escribir el mensaje que desea enviar, y las zonas dependiendo de las 4 torres que se desean comunicar.
![](Imagenes/Proyecto/Aplicacion_Interfaz.JPG)    
_Interfaz Gráfica_
