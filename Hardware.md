# Contenido:
* [Circuitos de acondicionamiento para los canales](#Circuitos-de-acondicionamiento-para-los-canales)
* [Esquemáticos](#Esquemáticos)
* [Montaje](#Montaje) 
### Circuitos de acondicionamiento para los canales
Para realizar una adquisición adecuada de las señales eléctricas provenientes de ambos sensores, es necesario desarrollar un circuito que permita acondicionar la señal y convertirla a otro formato fácil de leer, o en nuestro caso que no sobrepase los limites de voltaje de entrada del microcontrolador. Para nuestro caso, se desean leer dos señales en especifico, una digital proveniente del SONAR y una analógica proveniente del LIDAR. Para ello utilizamos los siguientes segmentos de circuitos para nuestro canal de adquisición: 

* Regulador a 5 voltios
* Buffer
* Protección
* Driver

Para ambos sensores (analógico/digital), se utilizo una protección para la alimentación de los buffers y driver del motor, para ello se decidió implementar un circuito regulador con el cual se va a estar alimentando a los circuitos con 5 voltios constantemente. Para realizar dicho circuito se implemento un regulador LM2940T-5, con un diodo 1N5819, 2 capacitores electrolíticos (100 μF y 10 μF), 1 capacitor de tantalum (100pF), una resistencia de 330 ohms y un led de verificación. La conexión del circuito se basa en la conexión a una fuente mayor a 5V en el terminal de la línea de voltaje junto con diodo y el capacitor de 10μF, en el terminal de común se conecta a tierra, y la salida del voltaje regulado se colocan los otros dos capacitores y la resistencia de 330 ohms en serie con el led, con el fin de verificar el funcionamiento del regulador. Por ultimo esta misma salida debe ir a la alimentación de los siguientes integrados a mencionar en los próximos circuitos.

Para el circuito de buffer utilizado para ambos sensores, se utilizo el integrado LM324N el cual consta de 4 OPAM, en el cual utilizaremos solo 2 para la creación de los buffers que se encargaran del acople de impedancias de la señal proveniente de los sensores y la obtenida por el microcontrolador.

Por último a la salida de ambos circuitos se utilizaron protecciones para en caso de que se este utilizando una señal con alto voltaje este no queme el microcontrolador. Para ello se utilizaron un divisor de voltaje con resistencias de 15K ohms y 22K ohms y ademas se puede colocar otra resistencia de 200 ohms con un diodo zener BZX55C10. En nuestro caso al conocer la señal de entrada siempre, se decidio eliminar la parte con la resistencia y el zener, debido a que esta puede influir en la señal final que entra en el microcontrolador, haciéndola distinta a la del generador de funciones.

Por último, mostramos las conexiones de ambos sensores, necesarias en el caso del sensor SRF05 para no solo alimentarlo, sino tambien para conocer los pines de echo y trigger que debe realizar el microcontrolador. En el caso del driver, se muestran las conexiones de cada bobina, con el fin de poder generar la secuencia binaria necesaria por parte del microcontrolador para realizar los pasos de manera deseada.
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
### Montaje
![Montaje principal](Imagenes/Proyecto/Montaje1.jpg)

_Montaje principal_

![Montaje motor](Imagenes/Proyecto/Montaje2.jpg)

_Montaje sensores_