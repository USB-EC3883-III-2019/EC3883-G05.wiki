# Contenido:
* [Código Software](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/software)
* [Diseño principal](#Diseño-principal)
* [Desentramado](#Desentramado)
* [Callbacks](#Callbacks)
* [Ejecución GUI](#Ejecución-GUI)

### Diseño principal
Para la interfaz gráfica se utilizo la siguiente metodología, para las funciones de recopilación de data, y configuración de los diferentes elementos involucrados en esta.

![Diagrama de flujo software](Imagenes/Anteproyecto/Diagrama de flujo software.JPG)

_Diagrama de flujo software_

Podemos observar que una vez que incia el programa, primero se configura el puerto serial a utilizar, con la tasa de velocidad (igual en el microcontrolador), también se configuran los diferentes callbacks que actúan como condicionales para funciones como la selección del sensor que se desea visualizar, cambiar el puerto serial, y activar la opción de log, además de algunos de los mas importantes como lo son los callbacks para llenado de buffer y selección de data a graficar. Por último si la data es recibida, se decodifica y procesa los datos de los sensores y posición del motor y por ultimo actualiza la función de graficación.

### Desentramado
La decodificación de la trama es un aspecto muy importante, debido a que si no es recibida la data en el orden correcto y si tampoco es decodificada en el orden correcto, podemos obtener lecturas erróneas o errores en la gráfica bastantes notables. Para sincronizar la data que llega directamente del buffer, se utiliza el algoritmo mostrado a continuación.
![Diagrama de flujo desempaquetado](Imagenes/Anteproyecto/Diagrama de flujo desempaquetado.JPG)

_Diagrama de flujo desentramado_

Es importante para la obtención de los datos, realizar la mascara correspondiente a cada byte según el protocolo de comunicación. Solo así se puede asegurar extraer los datos de cada byte luego de que estos hayan sido ordenados también según el protocolo establecido.

### Callbacks


