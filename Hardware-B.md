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

![Circuito Emisor IR](Imagenes/Proyecto/Circuito_Led.JPG)

_Circuito Emisor IR_

![Circuito Receptor IR](Imagenes/Proyecto/Receptor_IR.JPG)

_Circuito Receptor IR_

### Características del Receptor Infrarrojo - TSOP1136

### Montaje