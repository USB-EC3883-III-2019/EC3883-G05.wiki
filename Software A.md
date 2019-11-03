# Contenido:
* [Código Software](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/software)
* [Diseño principal](#Diseño-principal)
* [Desentramado](#Desentramado)
* [Callbacks](#Callbacks)
* [Ejecución GUI](#Ejecución-GUI)

### Diseño principal
Para la interfaz gráfica se utilizo la siguiente metodología, para las funciones de recopilación de data, y configuración de los diferentes elementos involucrados en esta.

![Diagrama de flujo software](Imagenes/Anteproyecto/Diagrama_de_flujo_software.jpg)

_Diagrama de flujo software_

Podemos observar que una vez que incia el programa, primero se configura el puerto serial a utilizar, con la tasa de velocidad (igual en el microcontrolador), también se configuran los diferentes callbacks que actúan como condicionales para funciones como la selección del sensor que se desea visualizar, cambiar el puerto serial, y activar la opción de log, además de algunos de los mas importantes como lo son los callbacks para llenado de buffer y selección de data a graficar. Por último si la data es recibida, se decodifica y procesa los datos de los sensores y posición del motor y por ultimo actualiza la función de graficación.

### Desentramado
La decodificación de la trama es un aspecto muy importante, debido a que si no es recibida la data en el orden correcto y si tampoco es decodificada en el orden correcto, podemos obtener lecturas erróneas o errores en la gráfica bastantes notables. Para sincronizar la data que llega directamente del buffer, se utiliza el algoritmo mostrado a continuación.

![Diagrama de flujo desempaquetado](Imagenes/Anteproyecto/Diagrama_de_flujo_desempaquetado.jpg)

_Diagrama de flujo desentramado_

Es importante para la obtención de los datos, realizar la mascara correspondiente a cada byte según el protocolo de comunicación. Solo así se puede asegurar extraer los datos de cada byte luego de que estos hayan sido ordenados también según el protocolo establecido.

### Callbacks
Como mencionamos anteriormente, los callback son funciones que se activan a partir de condicionales que se pueden ejecutar en la interfaz gráfica a medida que sea requerido, los callbacks utilizados en la interfaz gráfica son:

* readSerial
* UIFigureRequest
* SonarButtonValueChanged/LidarButtonValueChanged/FusionButtonValueChanged
* SerialListValueChanged
* OnSwitchValueChanged

El callback mas importante puede ser el readSerial, el cual se genera el evento cuando el buffer se encuentra lleno, y este se encarga de leer la data del buffer y añadir los puntos a la gráfica en la aplicación.

El callback UIFigureRequest se encarga de detener el tiempo, cerrar el puerto serial y en resumen finalizar el proceso de lectura y graficación, con el fin de que cuando se cierre la aplicación sea todo ejecutado correctamente y en orden para que en la próxima ejecución todas las variables se encuentren ordenadas.

Por último los callbacks relacionados con ValueChanged son aquellos que se encargan de encender y apagar tanto las diferentes gráficas, así como la función de log.

### Ejecución GUI

Ejecución simulada para la GUI propuesta
![Simulación GUI](Imagenes/Proyecto/Simulacion_GUI.jpg)

_Prueba de la interfaz grágica_


