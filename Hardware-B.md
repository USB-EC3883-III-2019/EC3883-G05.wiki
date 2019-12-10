# Contenido:
* [Circuitos de acondicionamiento para los canales](#Circuitos-de-acondicionamiento-para-los-canales)
* [Esquemáticos](#Esquemáticos)
* [Montaje](#Montaje) 

### Circuitos de acondicionamiento para los canales
Para realizar una adquisición adecuada de las señales eléctricas provenientes de ambos sensores, es necesario desarrollar un circuito que permita acondicionar la señal. Ademas es necesario desarrollar los circuitos para producir la señal del emisor infrarrojo y adecuar la señal del receptor infrarrojo para que sea recibida por el microcontrolador.

Para ello utilizamos los siguientes segmentos de circuitos para nuestro canal de adquisición: 

* Regulador a 5 voltios
* Buffer
* Protección
* Driver
* Emisor IR
* Receptor IR

Para ambos sensores se utilizó una protección para la alimentación de los buffers, driver del motor, y emisor/receptor infrarrojo, para ello se decidió implementar un circuito regulador con el cual se va a estar alimentando a los circuitos con 5v.

Para realizar dicho circuito se utlizaron:
- 1 Regulador LM2940T-5
- 1 diodo 1N5819
- 2 capacitores electrolíticos (100 μF y 10 μF)
- 1 capacitor de tantalum (100pF)
- 1 resistencia de 330 ohms
- 1 led de verificación.

Para el circuito de buffer utilizado para ambos sensores, se utilizó el integrado LM324N para la creación de los buffers que se encargarán del acople de impedancias entre los sensores y el microcontrolador.

El emisor infrarrojo esta compuesto por una compuerta "AND", la cual realiza la modulación entre la señal PWM y el mensaje asíncrono, ambas señales provenientes del microcontrolador, con esto se consigue una modulación por _hardware_ que simplifica mucho la codificación en el microcontrolador. Posteriormente, se somete un transistor a corte y saturación con la señal de 36kHz proveniente de la modulación, esto con el fin de el mensaje sea enviado por el LED infrarrojo mediante esta estrategia.

Para el circuito receptor se realizo un ajuste de nivel de la señal entre 0-3V, para su lectura por el microcontrolador.

Para realizar dichos circuitos se utilizaron:
* 1 Resistencia 5.1KΩ
* 1 resistencia de 100Ω
* 1 resistencia de 120kΩ
* 1 Compuerta NAND SN74LS08
* 2 Capacitores electrolíticos 10µF 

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
![Señal Receptor IR](Imagenes/Proyecto/Caracteristicas_TSOP.JPG)

_Señal Receptor IR_

Para que el mensaje pueda ser decodificado correctamente por parte del receptor, es necesario que la señal que llegue a este sea de 36kHz. Es por ello que es necesario ajustar la señal del PWM de modulación con un periodo de 27,7 us con duty cycle de 50%, ademas se debe ajustar el mensaje asíncrono de la forma que pueda cubrir la condición de 10 ciclos por símbolo (3500 baudios), e invertir la polaridad de salida. Con dichas condiciones, podemos asegurar que la señal que llegue al receptor sea decodificada correctamente.
### Montaje
![Montaje Principal](Imagenes/Proyecto/Montaje_2.jpeg)

_Montaje Principal_