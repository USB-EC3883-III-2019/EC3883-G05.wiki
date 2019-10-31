# SOLINDAR
![](Imagenes/Anteproyecto/Solindar.jpg)

_Montaje SOLINDAR_
## Introducción al proyecto
El proceso de investigación en el sistema embebido DEMOQE128, está enfocado principalmente a ofrecer un conjunto de conocimientos en cuanto al manejo de la placa de desarrollo, con el fin de poder implementar cualquier tipo de aplicación orientada a resolver un problema específico de ingeniería, y de esta manera contar con un equipo liviano, de menos tamaño, bajo consumo de potencia y una alta velocidad de procesamiento en cuanto a la ejecución de tareas.

Se pretende que los estudiantes del programa de Ingeniería Electrónica de la Universidad Simón Bolívar cuenten con una alternativa innovadora en el desarrollo de sus proyectos, basadas particularmente en el sistema embebido DEMOQE128, aprovechando así el gran aporte que actualmente ofrece el acelerado desarrollo de los sistemas embebido.

El presente proyecto consiste en el desarrollo de un dispositivo capaz de detectar la distancia de objetos a través de diferentes modalidades, como lo son SONAR-LIDAR 2D. La estrategia de detección de distancia SONAR se basa en un sensor ultrasonido, el cual se caracteriza por una buena medición sin importar el material, pero con un rango de distancia bajo y un angulo de medición amplio, por otro lado la estrategia LIDAR incorpora un sensor infrarrojo con el que el rango y precisión de lectura mejora, sin embargo es sensible al cambio de materiales. No obstante se busca implementar un algoritmo de fusión, con el fin de obtener una medición apropiada a partir de la mezcla de las estrategias previamente mencionadas. Además, dichas detecciones se realizarán sobre un motor de pasos, el cual barrera una cierta área deseada para detectar diferentes objetos. Para poder visualizar dichos datos obtenidos, se desarrollo una aplicación gráfica implementada sobre el sistema embebido. Para ello, es necesario que el proyecto cumpla las siguientes especificaciones técnicas:

*  Rango de 30mm a 80mm (Determinados por el sensor infrarojo).
*  Resolución angular(cono de emisión).
*  Frecuencia de actualización más rápida permitida por el hardware.
*  Protocolo de comunicaciones para la transmisión de datos desde el microcontrolador a la PC.

Para completar los requerimientos es necesario el diseño y prueba del hardware (Canal de adquisición de datos). El desarrollo de las especificaciones técnicas se realizan a través del firmware (programa que corre en el microcontrolador para controlar los componentes), que nos permite configurar funcionamiento de sensores y secuencia de motor de pasos, el ancho de banda a partir del muestreo, y del protocolo de comunicaciones a partir de la trama construida para enviar a través del protocolo RS-232. Por último es necesario utilizar un lenguaje de alto nivel (MATLAB), en el desarrollo de una aplicación gráfica para el sistema embebido, la cual despliegue en la pantalla del dispositivo una amigable GUI (interfaz gráfica que corre sobre la PC), para el control de los diferentes parámetros de medida del dispositivo (SONAR/LIDAR/FUSION), y la visualización de las mediciones obtenidas, donde se puede observar el mapa en 2D y se pueden guardar los datos en un log.


