## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Ejemplo 1: Visualización del PC en los LEDs](#ejemplo-1-visualizaci%C3%B3n-del-pc-en-los-leds)
  * [Ejemplo 2: Visualización del PC en los displays de 7 segmentos](#ejemplo-2-visualizaci%C3%B3n-del-pc-en-los-displays-de-7-segmentos)


## Descripción

El **contador de programa** (PC) es un **registro de 4 bits** que contiene la dirección de memoria de la **instrucción a ejecutar**. En el SAP-1 sólo se puede acceder a **16 posiciones de memoria** (Desde la 0x0 a la 0xF). El PC se incrementa cuando la **unidad de control** activa la **microorden CP** y llega un **flanco de bajada** por la señal de reloj (clk#)

## Bloque
 
TODO

## Implementación

El **PC** se implementa mediante un **registro de 4 bits**. Su salida se pasa por un **sumador** para incrementarlo en una unidad y se lleva a la **entrada del registro**. El **tic de load** se genera cuando se activa la **entrada CP** y  llega un **flanco de bajada** en clk#

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/PC/PC-01.png)

Como el **bus W** es de 8 bits, la salida final del bloque PC se amplia a 8 bits. Los cuatro bits de mayor peso se ponen a 0. Se ha añadido la **salida done** para simplificar la depuración. Esto nos permitirá conectarlo directamente al **display** de dígitos de 7 segmentos

## Pruebas

Circuitos de **ejemplo** para **probar** el PC. En vez de hacer circuitos independientes, empezamos con la construcción del SAP-1

### Ejemplo 1: Visualización del PC en los LEDs

En este ejemplo colocamos la **unidad de control** y la conectamos al **contador de programa**. Por los LEDs vemos el PC, en binario. Cada vez que **apretamos** el pulsador SW1 se inicia un **ciclo de instrucción** y el PC se incrementa en uno

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/PC/PC-02.png)

Por la entrada **opcode** de la **unidad de control** colamos el **código de operación** de una instrucción válida, como por ejemplo LDA (0x0). Si ponemos el de HALT se enciendo un **LED externo** y el PC no se incrementa

En este **vídeo** se muestra en funcionamiento. Inicialmente todos los **LEDs están apagados**, porque el PC vale 0. Significa que la próxima instrucción a ejecutar es la de la **dirección 0**. Al apretar el pulsador se incrementa y vemos los valores binarios desde 1 hasta 15 en los LEDs. 

[![Click to see the youtube video](http://img.youtube.com/vi/frbPCgFBmeo/0.jpg)](https://www.youtube.com/watch?v=frbPCgFBmeo)

Cuando llega a 15 y se aprieta el botón, el PC vuelve a 0, porque es de 4 bits, y sólo cuenta de 0 a 15. Al apretar el **botón de reset** el PC inicializa a 0. Nuestro SAP-1 todavía NO ejecuta instrucciones, pero es capaz recordar la dirección de la instrucción que debe leer de memoria

### Ejemplo 2: Visualización del PC en los displays de 7 segmentos

Si conectamos el **display SPI** de 7 segmentos que pusimos en funcionamiento en el [cuaderno técnico 7](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.7:-Display-SPI-de-4-d%C3%ADgitos-de-7-segmentos), veremos el **valor del PC en hexadecimal** en vez de binario. Usamos la señal **done** que añadimos en el PC para **actualizar el display** con cada cambio del PC. 

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/PC/PC-03.png)

El circuito es igual que el ejemplo 1, pero visualizando el PC en el display en vez de los LEDs. En este **vídeo** se muestra en funcionamiento. El parpadeo de los dígitos del display es efecto de la cámara. En las pruebas reales se ve perfectamente

[![Click to see the youtube video](http://img.youtube.com/vi/qk2SowAQxbY/0.jpg)](https://www.youtube.com/watch?v=qk2SowAQxbY)


