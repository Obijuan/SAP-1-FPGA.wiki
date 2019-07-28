## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Hub de acceso al BUS](#hub-de-acceso-al-bus)
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Ejemplo 1: Secuencia en los LEDs](#ejemplo-1-secuencia-en-los-leds)

## Descripción

El **BUS** es el componente por el que viajan los **datos de 8 bits** de una parte del procesador a otra. En la arquitectura del SAP-1 todos los elementos están interconectados a través de él. Se llama **BUS W**

## Bloque
 
TODO

## HUB de acceso al BUS

El **BUS W** es un "cable" de 8 bits por el que viaja la información. Los elementos realizan **dos operaciones en este bus**: lectura y escritura. La **operación de lectura** es igual que en cualquier cable: simplemente conectamos los cables y ya podemos leer. Desde **Icestudio** usaremos **etiquetas**

En el **diseño original del SAP-1**, los elementos **vuelcan** sus datos al bus mediante una **puerta triestado**. Tienen una **entrada de 8 bits** con los datos a llevar a bus, y una **entrada de control** para realizar la escritura

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/BUS-W/bus-w-01.png)

En total hay **5 elementos** que **escriben** en el BUS: el registro PC, la memoria, el registro de instrucción, el registro A y la unidad aritmético-lógica (ALU). Las **5 microórdenes** necesarias para realizar este volcado se muestran en esta **tabla**

| Microórdenes de volcado al bus |  Descripción |
|--------------------------------|--------------|
| EP                             | Volcado del registro PC |
| CE#                            | Volcado de la posición de memoria direccionada |
| EI#                            | Volcado del registro de instrucción |
| EA                             | Volcado del registro A |
| EU                             | Volcado del resultado de la Unidad Aritmético-Lógica (ALU) |

Nosotros desde la FPGA utilizaremos un componente **HUB**, de **acceso al bus**, similar a los Hubs que se utilizan para conectar los ordenadores a las redes: Dispone de **5 entradas de datos** (Slots) de 8 bits, donde se conectan los 5 elementos que escriben en el bus

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/BUS-W/bus-w-02.png)

Cada slot se controla con su correspondiente **señal de control** (CSi). Cuando se activa la señal de control del **slot i**, se envía al **BUS W** el dato del componente conectado a ese slot

## Implementación

Este **HUB** de acceso al **BUS W** se implementa muy fácilmente con un **multiplexor de 8 a 1** de 8 bits, y un **codificador de 8 a 3**. Como sólo escriben 5 elementos, dejamos los 3 de mayor peso sin conectar. En el codificador conectamos estas tres entradas a **0**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/BUS-W/bus-w-03.png)


## Pruebas

Circuitos de **ejemplo** para **probar** el BUS W

### Ejemplo 1: Secuencia en los LEDs

**Prueba** de funcionamiento del **HUB** de acceso al **bus W**. Se introducen **5 datos** por los **slots de datos**, y se usa el bloque secuenciador para volcarlos al BUS, uno detrás de otro. Los LEDs están conectados al BUS W para mostrar su contenido. Al apretar el pulsador se reproduce una secuencia de 5 estados en los LEDs, que cambia cada medio segundo

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/BUS-W/bus-w-04.png)

En este **vídeo** lo vemos en funcionamiento. Nuestro HUB de bus funciona y está listo para usarlo en la ruta de datos del SAP-1. **¡Ya tenemos BUS W!**

[![Click to see the youtube video](http://img.youtube.com/vi/Q8jJl_le-kY/0.jpg)](https://www.youtube.com/watch?v=Q8jJl_le-kY)


