# Contenido:
* [Circuitos de acondicionamiento para los canales](#Circuitos-de-acondicionamiento-para-los-canales)
* [Esquemáticos](#Esquemáticos)
* [Montaje](#Montaje) 

### Circuitos de acondicionamiento para los canales
Para realizar una adquisición adecuada de las señales eléctricas provenientes de ambos sensores, es necesario desarrollar un circuito que permita acondicionar la señal.

Para ello utilizamos los siguientes segmentos de circuitos para nuestro canal de adquisición: 

* Regulador a 5 voltios
* Buffer
* Protección
* Driver

Para ambos sensores se utilizó una protección para la alimentación de los buffers y driver del motor, para ello se decidió implementar un circuito regulador con el cual se va a estar alimentando a los circuitos con 5v.

Para realizar dicho circuito se utlizaron:
- 1 Regulador LM2940T-5
- 1 diodo 1N5819
- 2 capacitores electrolíticos (100 μF y 10 μF)
- 1 capacitor de tantalum (100pF)
- 1 resistencia de 330 ohms
- 1 led de verificación.

Para el circuito de buffer utilizado para ambos sensores, se utilizó el integrado LM324N para la creación de los buffers que se encargarán del acople de impedancias entre los sensores y el microcontrolador.

Para la salida de ambos circuitos se utilizaron protecciones para en caso de que se este utilizando una señal con alto voltaje este no queme el microcontrolador. Para ello se utilizaron un divisor de voltaje con resistencias de 15K ohms y 22K ohms.


### Esquemáticos
![Circuito Regulador](Imagenes/Proyecto/CircuitoRegulador.jpg)

_Circuito Regulador_

![Circuito Adquisición](Imagenes/Proyecto/Circuito_Adquisicion_Analogico.jpg)

_Circuito Adquisición_

![Conexiones SONAR](Imagenes/Proyecto/ConexionesSONAR.jpg)

_Conexiones SONAR_

![Conexiones LIDAR](Imagenes/Proyecto/ConexionesLIDAR.jpg)

_Conexiones LIDAR_

![Conexiones Driver](Imagenes/Proyecto/ConexionesMotor.jpg)

_Conexiones Driver_

### Características del Infrarrojo - GP2Y0A21YK
El sensor GP2Y0A21YK tiene ciertas condiciones para la frecuencia de muestreo, además que su curva característica es no lineal, como se observan en las siguientes imégenes

![Timing](Imagenes/Proyecto/SRF05_timing.png)

_GP2Y0A21YK - Timing Chart_

![Curve](Imagenes/Proyecto/SRF05_curve.png)

_GP2Y0A21YK - Analog Output Voltage vs Distance to Reflective Object_

Para poder trabajar con esa curva no lineal, se realizaron mediciones de la tensión vs distancia y posteriormente se aproximó la curva con un polinomio de orden 8.
Con esto se consiguió un error de menos de 1cm dentro de la región de operación al convertir los datos adquiridos.

![Curve](Imagenes/Proyecto/LidarCurve.svg)

_Aproximación de curva característica del sensor infrarrojo con un polinomio de orden 8_

### Características del Ultrasonido - SRF05
El sensor SRF05 puede operar a una frecuencia de muestreo máxima de 20Hz, además de esto se debe tener un pulso del _trigger_ de al menos 10us. En caso de que el tiempo del pulso sea mayor a 25ms, se considera que la señal se perdió.

A continuación se presenta el diagrama en tiempo del sensor:

![Timing](Imagenes/Proyecto/SRF05_timing_real.png)

_SRF05 - Timing Chart_


### Montaje
![Montaje principal](Imagenes/Proyecto/Montaje1.jpg)

_Montaje principal_

![Montaje motor](Imagenes/Proyecto/Montaje2.jpg)

_Montaje sensores_