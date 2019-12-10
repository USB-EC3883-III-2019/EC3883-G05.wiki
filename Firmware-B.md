# Contenido:
* [Código del Microcontrolador](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/firmware/SOLINDAR)
* [Diseño principal](#Diseño-principal)
* [Protocolo de comunicación](#Protocolo-de-comunicación)
* [Estilo de Programación](#Estilo-de-programación)


### Diseño principal

El programa del microcontrolador tiene dos modos de operación:

* **Modo Master**: El microcontrolador se configura automáticamente en este modo cuando reciben datos desde la PC.
En este modo el microcontrolador reenvía a los esclavos el mensaje dado por la interfáz gráfica; y reenvía a la PC lo que reciba de algún esclavo si todas las zonas en la trama son cero, con esto se busca descartar el posible ruido debido a la transmisión de otras torres.

* **Modo Esclavo** (Por defecto): El microcontrolador inicia en este modo por defecto y se cambia automáticamente desde el modo master cuando pasan más de dos segundos sin recibir datos desde la PC, esto se realizá a través de una interrupción por _timer_.


![Modos de Operación](Imagenes/Proyecto/PB_firm_mode_op.jpg)

_Modos de Operación_


El algoritmo básico del programa principal se muesta a continuación:

![Diagrama de bloques Firmware](Imagenes/Anteproyecto/A2_Firm.jpg)

Además de la lógica del programa principal se tienen distintas interrupciones para manejar eventos asíncronos como la recepción de datos por serial, el control de velocidad del motor

### Protocolo de comunicación

Tanto para la comunicación PC-Microcontrolador como Microcontrolador-Microcontrolador se utilizó la siguiente trama:

![Protocolo de comunicaciones](Imagenes/Anteproyecto/Protocolo_M2M.svg)

_Trama para la comunicación_

Para el caso de la comunicación PC-Microcontrolador como la conexión es por cable se asume un estado de sincronización inicial por lo tanto se usan _buffers_ del tamaño de la trama (4 bytes)

Para la comunicación entre torres es necesario utilizar un método para la sincronización de los datos ya que no se sabe desde que momento se empezará a recibir los datos, para realizar la sincronización se tiene un _buffer_ del doble de la trama (8 bytes) y se busca dentro de este el byte de inicio

Esto ocurre cada vez que se llena el _buffer_ de entrada, a continuación se muestra un extracto del código para la sincronización


````c
void  IRSerial_OnFullRxBuf(void)
{
  char i;
  char tmp[8];
  
  IRSerial_RecvBlock(&tmp, 8, NULL);

  for(i = 0; i < 4; i++){
    if((tmp[i] & 0xF0) == 128){     // Se busca el byte de inicio
      DataM2M = (*(struct DATAM2M *) (&tmp[i]));
      break;
    } 
  }
  is_Data_Ready = TRUE;
}
````
_Sincronización de trama Events.c_


### Estilo de programación

A lo largo del proyecto se trabajó con estructuras esto permite una capa de abstracción, lo que facilita la lectura, implementación y mantenimiento del código

Algunos ejemplos de esto son:

* **_Estructura para entramado de datos:_**
````c
struct DATAM2M {
    char Msg_High  : 4;
    char Sync0     : 4;
    
    char Msg_Low   : 4;
    char Sync1     : 4;
    
    char Z2        : 3;
    char Z1        : 3;
    char Sync2     : 2;
    
    char Z4        : 3;
    char Z3        : 3;
    char Sync3     : 2;

};
````

* **_Estructura utilizada para parámetros del motor:_**

````c
struct StepperMotor {
    char Rotation : 1;
    char          : 7;
    signed char StepCount;
    signed char StateSequence;
    signed char CW_Limit;
    signed char CCW_Limit;
    void (*Port_Func)(byte);
};
````

Adicionalmente a esto el código esta realizado de manera modular con distintos archivos fuente (`*.c`) con sus respectivas cabecera (`*.h`) para de igual manera mejorar la legibilidad y calidad del código