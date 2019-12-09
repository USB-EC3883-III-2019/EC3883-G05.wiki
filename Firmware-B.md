# Contenido:
* [Código del Microcontrolador](https://github.com/USB-EC3883-III-2019/EC3883-G05/tree/master/firmware/SOLINDAR)
* [Diseño principal](#Diseño-principal)
* [Protocolo de comunicación](#Protocolo-de-comunicación)

### Diseño principal

El programa del microcontrolador tiene dos modos de operación:

* **Modo Master**: El microcontrolador se configura automáticamente en este modo cuando reciben datos desde la PC.
En este modo el microcontrolador reenvía a los esclavos el mensaje dado por la interfáz gráfica; y reenvía a la PC lo que reciba de algún esclavo si todas las zonas en la trama son cero, con esto se busca descartar el posible ruido debido a la transmisión de otras torres.

* **Modo Esclavo** (Por defecto): El microcontrolador inicia en este modo por defecto y se cambia automáticamente desde el modo master cuando pasan más de dos segundos sin recibir datos desde la PC.


![Modos de Operación](Imagenes/Proyecto/PB_firm_mode_op.jpg)

_Modos de Operación_

### Protocolo de comunicación

Tanto para la comunicación PC-Microcontrolador como Microcontrolador-Microcontrolador se utilizó la siguiente trama:

![Protocolo de comunicaciones](Imagenes/Anteproyecto/Protocolo_M2M.svg)

_Trama para la comunicación_
