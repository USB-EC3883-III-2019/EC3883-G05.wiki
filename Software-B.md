# Contenido:
* [Código Software](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/software)
* [Diseño principal](#Diseño-principal)
* [Callbacks](#Callbacks)

### Diseño principal
Para la interfaz gráfica se utilizó el siguiente diseño:

![Simulación GUI](Imagenes/Proyecto/Aplicacion_Interfaz.JPG)

_Prueba de la interfaz grágica_

Con la siguiente lógica

![Diagrama de flujo software](Imagenes/Proyecto/PB_soft.jpg)

_Diagrama de flujo software_

Este programa se maneja a traves de eventos, después de inicializar la interfáz esta permanece constantemente a la espera de recibir datos por el puerto serial y mostrarlo en pantalla.

Al colocar los datos de entrada y presionar el botón enviar la interfaz enviará constantemente cada 500 milisegundos los datos empaquetados utilizando el siguiente entramado:


![Protocolo de comunicaciones](Imagenes/Anteproyecto/Protocolo_M2M.svg)

_Trama para la comunicación_


### Callbacks
Como mencionamos anteriormente, los callback son funciones que se activan a partir de condicionales que se pueden ejecutar en la interfaz gráfica a medida que sea requerido, los callbacks utilizados en la interfaz gráfica son:

* **readSerial**
* **TowersUIFigureRequest**
* **Torre1DropDownValueChanged / Torre2DropDownValueChanged / Torre3DropDownValueChanged / Torre4DropDownValueChanged**
* **MensajeaenviarEditFieldValueChanged**
* **EnviarButtonValueChanged**

El callback mas importante puede ser el `readSerial`, el cual se genera el evento cuando el buffer se encuentra lleno, y este se encarga de leer la data del buffer y mostrar en pantalla el mensaje recibido.

El otro callback destacado es `EnviarButtonValueChanged`, encargado de enviar los datos de las zonas y mensaje suministrado a la función de enviar para su empaquetado y envió al microcontrolador, utilizando para ello una función de timer que envía los datos cada 500ms

Por último los callbacks relacionados con `ValueChanged` son aquellos que se encargan de seleccionar los valores de zonas y mensaje seleccionados por el usuario.
