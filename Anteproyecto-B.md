# Anteproyecto Comunicación entre torres

![](Imagenes/Anteproyecto/Comunicacion_torres.jpg)    
_Topología  comunicación entre torres_

## Descripción del Proyecto
El presente proyecto consiste en el desarrollo de una red de comunicaciones entre torres SOLINDAR, este debe ser capaz de detectar la ubicación del receptor infrarrojo para enviar el mensaje escrito por el usuario, dependiendo de la cadena de torres que se desean comunicar. Se dividirá el entorno de las torres en zonas para facilitar la detección.

La información será enviada por infrarrojo entre torres solindar, y mediante comunicación serial entre la interfaz gráfica en PC y el microcontrolador.

### Recursos utilizados:
* DEMOQE128 con microcontrolador [MC9S08QE128](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/MC9S08QE128RM.pdf)

* Receptor infrarrojo [TSOP1136](https://github.com/USB-EC3883-III-2019/EC3883-G05/blob/master/docs/Datasheets/TSOP1136.pdf)

* Sensor Infrarrojo [SHARP_GP2Y0A21YK](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/SHARP_GP2Y0A21YK.pdf) (SONAR)

* Sensor Ultrasónico [SRF05](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/Medidor_Ultrasonico_SRF05.pdf) (LIDAR)

* Motor paso a paso unipolar [Datasheet](https://github.com/USB-EC3883-III-2019/EC3883-G05/raw/master/docs/Datasheets/Stepper_Motor_Technology.pdf)

## Diseño
* **Diseño Básico**

El esquema general del sistema completo es el presentado a continuación, de aquí nuestros esfuerzos serán principalmente en los dos últimos bloques que componen el desarrollo del firmware para la implementación de las mediciones del SOLINDAR, su procesamiento para localizar la siguiente torre y transmisión de datos no solo desde y hacia la PC, sino también entre las diferentes torres mediante la comunicación por sensores infrarrojos. Por otro lado se desarrollara una interfaz gráfica para el usuario "Master" como software en PC.

![Diagrama de bloques sistema completo](Imagenes/Anteproyecto/Diagramadebloquesdiseñobasico_anteproyectoB.jpg)  
_Diagrama de bloques sistema completo_ 

* **Diseño Específico: Hardware**

Ademas de la implementación del sistema del motor, que esta dividida en sub-etapas. Es necesario la implementación de un circuito que complemente las señales provenientes con el microcontrolador para poder realizar la modulación de la información que se desea enviar por infrarrojo.
Para ello se generarán desde el microcontrolador una secuencia de bits que serán recibidas por el driver para el movimiento del motor.

La modulación se realizará en conjunto con una salida *PWM* y un puerto serial que pasarán por una compuerta *AND*, esto permite hacer la modulación por Hardware, reduciendo el esfuerzo necesario para la comunicación, ya que esta será transparente y se hará escribiendo y leyendo el puerto serial directamente.

![Diagrama de bloques Hardware](Imagenes/Anteproyecto/DiagramadebloquesHardware_anteproyectoB.jpg)  
_Diagrama de bloques Hardware_


## Firmware
En el siguiente diagrama se muestra el modo de operación básico del microcontrolador.

![Diagrama de bloques Firmware](Imagenes/Anteproyecto/A2_Firm.svg)  

Dependiendo de si está configurado como *master* o *slave*, realizará operaciones diferentes.

En caso de que este como *master*, recibirá el mensaje a enviar por la PC y se lo pasará a la siguiente torre de manera continua hasta que el mensaje le regrese por otra torre, después de esto el mensaje se enviará a la PC para verificar si el mensaje es correcto.

En el caso de estar configurado como *slave* el microcontrolador se limitará a recibir el datos de otra torre y retransmitirla a la siguiente.


## Software
La interfaz gráfica se encargará de establecer la conexión por puerto serial con el microcontrolador.

El usuario sera capaz de elegir las zonas donde están ubicadas las torres que se desean comunicar, el mensaje que se desea enviar, además de recibir el mensaje cuando venga de las demás torres. A continuación se muestran la rutina de interés.

![](Imagenes/Anteproyecto/Diagrama_de_flujo_software_B.jpg)   
 _Diagrama de flujo Software_

## Protocolo de comunicación
Para la comunicación entre torres, se definió la siguiente trama:

![](Imagenes/Anteproyecto/Protocolo_M2M.svg)   

Con este entramado se pueden realizar hasta 4 saltos para una ruta y se puede enviar un mensaje que contiene un byte de datos.

El byte de datos se divide en dos para poder cumplir con los requerimientos de tiempo del receptor infrarrojo.