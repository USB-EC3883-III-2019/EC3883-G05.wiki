# Contenido:
* [Código Software](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/software)
* [Diseño principal](#Diseño-principal)
* [Desentramado](#Desentramado)
* [Callbacks](#Callbacks)
* [Ejecución GUI](#Ejecución-GUI)

### Diseño principal
Para la interfaz gráfica se utilizo la siguiente metodología.
![Diagrama de flujo software](Imagenes/Anteproyecto/Diagrama_de_flujo_software_B.jpg)

_Diagrama de flujo software_

Podemos observar que luego de iniciar y configurar el entorno de la GUI, se procede a introducir los diferentes datos suministrados por el usuario dependiendo del tipo de ruta que desea realizar y el mensaje a enviar. Luego de enviado dichos datos al microcontrolador, la aplicación queda abierta para cuando el mensaje sea recibido por la misma torre Master.

### Desentramado
La decodificación de la trama es un aspecto muy importante, debido a que si no es recibida la data en el orden correcto y si tampoco es decodificada en el orden correcto, podemos obtener lecturas erróneas o errores en la gráfica bastantes notables. Para sincronizar la data que llega directamente del buffer, se utiliza el algoritmo mostrado a continuación.

![Diagrama de flujo desempaquetado](Imagenes/Anteproyecto/Diagrama_de_flujo_desempaquetado.jpg)

_Diagrama de flujo desentramado_

Es importante para la obtención de los datos, realizar la mascara correspondiente a cada byte según el protocolo de comunicación. Solo así se puede asegurar extraer los datos de cada byte luego de que estos hayan sido ordenados también según el protocolo establecido.

### Callbacks
Como mencionamos anteriormente, los callback son funciones que se activan a partir de condicionales que se pueden ejecutar en la interfaz gráfica a medida que sea requerido, los callbacks utilizados en la interfaz gráfica son:

* readSerial
* TowersUIFigureRequest
* Torre1DropDownValueChanged/Torre2DropDownValueChanged/Torre3DropDownValueChanged/Torre4DropDownValueChanged
* MensajeaenviarEditFieldValueChanged
* EnviarButtonValueChanged

El callback mas importante puede ser el readSerial, el cual se genera el evento cuando el buffer se encuentra lleno, y este se encarga de leer la data del buffer y mostrar en pantalla el mensaje recibido. El otro callback destacado es EnviarButtonValueChanged, encargado de enviar los datos de las zonas y mensaje suministrado a la función de enviar para su empaquetado y envió al microcontrolador.

Por último los callbacks relacionados con ValueChanged son aquellos que se encargan de seleccionar los valores de zonas y mensaje seleccionados por el usuario.

### Ejecución GUI

Ejecución simulada para la GUI propuesta
![Simulación GUI](Imagenes/Proyecto/Aplicacion_Interfaz.JPG)

_Prueba de la interfaz grágica_

