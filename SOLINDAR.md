# SOLINDAR
![](Imagenes/Anteproyecto/Solindar.jpg)

_Montaje SOLINDAR_
## Introducción al proyecto:
El proceso de investigación en el sistema embebido DEMOQE128, está enfocado principalmente a ofrecer un conjunto de conocimientos en cuanto al manejo de la placa de desarrollo, con el fin de poder implementar cualquier tipo de aplicación orientada a resolver un problema específico de ingeniería, y de esta manera contar con un equipo liviano, de menos tamaño, bajo consumo de potencia y una alta velocidad de procesamiento en cuanto a la ejecución de tareas.

El presente proyecto consiste en el desarrollo de un dispositivo capaz de detectar la distancia de objetos a través de diferentes modalidades, como lo son SONAR-LIDAR 2D. La estrategia de detección de distancia SONAR se basa en un sensor ultrasonido, el cual se caracteriza por una buena medición sin importar el material, pero con un rango de distancia bajo y un angulo de medición amplio. Por otro lado la estrategia LIDAR incorpora un sensor infrarrojo con el que el rango y precisión de lectura mejora, sin embargo este es sensible al cambio de materiales. No obstante se busca implementar un algoritmo de fusión, con el fin de obtener una medición apropiada a partir de la mezcla de las estrategias previamente mencionadas. Además, dichas detecciones se realizarán sobre un motor de pasos, el cual barrera una cierta área deseada para detectar diferentes objetos y obtener el mapa 2D. Para ello, es necesario que el proyecto cumpla las siguientes especificaciones técnicas:

*  Rango de 30mm a 80mm (Determinados por el sensor infrarojo).
*  Resolución angular(cono de emisión).
*  Frecuencia de actualización más rápida permitida por el hardware.
*  Protocolo de comunicaciones para la transmisión de datos desde el microcontrolador a la PC.

Para completar los requerimientos es necesario el diseño y prueba del hardware (Canal de adquisición de datos). El desarrollo de las especificaciones técnicas se realizan a través del firmware (programa que corre en el microcontrolador para controlar los componentes), que nos permite configurar funcionamiento de sensores y secuencia de motor de pasos, el ancho de banda a partir del muestreo, y del protocolo de comunicaciones a partir de la trama construida para enviar a través del protocolo RS-232. Por último es necesario utilizar un lenguaje de alto nivel (MATLAB), en el desarrollo de una aplicación gráfica para el sistema embebido, la cual despliegue en la pantalla del dispositivo una amigable GUI (interfaz gráfica que corre sobre la PC), para el control de los diferentes parámetros de medida del dispositivo (SONAR/LIDAR/FUSION), la visualización de las mediciones obtenidas, y donde se puede observar el mapa recontruido en 2D, además se pueden guardar los datos en un log.

## Contenido:

* [Hardware](https://github.com/USB-EC3883-III-2019/EC3883-G05/wiki/Hardware_A)
* [Firmware](https://github.com/USB-EC3883-III-2019/EC3883-G05/wiki/Firmware_A)
* [Software](https://github.com/USB-EC3883-III-2019/EC3883-G05/wiki/Software_A)

## Ejecución del proyecto:
En la siguiente imagen se muestra el montaje final de nuestra implementación del hardware, donde se puede observar en la parte superior el circuito regulador a 5 voltios, además de los respectivos circuitos de acondicionamiento y protección para cada sensor implementado.
![Montaje circuitos](Imagenes/Proyecto/Montaje1.jpg)   
_Montaje principal_

A continuación se muestra el montaje de los respectivos sensores SONAR, LIDAR sobre el motor de pasos a controlar. Además se muestra el montaje de prueba, con el fin de realizar mediciones sobre un entorno conocido para verificar el funcionamiento correcto del SOLINDAR.  
![Montaje motor](Imagenes/Proyecto/Montaje2.jpg)  
_Montaje sensores/motor_

![Montaje de prueba](Imagenes/Proyecto/Montaje_prueba.jpg)  
_Montaje Prueba_  

En las siguientes imágenes podemos observar las diferentes estrategias de detección implementadas dentro de la interfaz gráfica. Queda evidenciado que mediante la estrategia de "Fusión", se logra una mejor medicion debido a la estrategia de comparar la data de cada uno de los sensores.

Por último observamos el archivo de log, con las mediciones de los diferentes tipos de estrategias.  
![SOLINDAR](Imagenes/Proyecto/Simulacion_GUI.jpg)  
_Mediciones SOLINDAR_

![SONAR](Imagenes/Proyecto/aplicacion_SONAR.jpg)  
_Mediciones SOLINDAR_  

![SOLINDAR](Imagenes/Proyecto/aplicacion_LIDAR.jpg)  
_Mediciones SOLINDAR_  

![SOLINDAR](Imagenes/Proyecto/aplicacion_FUSION.jpg)  
_Mediciones SOLINDAR_  

![LOG](Imagenes/Proyecto/Log.jpg)  
_Log mediciones_

Podemos validar que la medición recomendable es la fusión, ya que presenta un mayor grado de precisión, esto debido a la generación del dato de medición respecto a los dos sensores diferentes. 