## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Ejemplo 1: Visualización del MAR en los LEDs](#ejemplo-1-visualizaci%C3%B3n-del-mar-en-los-leds)

## Descripción

El **registro MAR** es de **4 bits**, y contiene la **dirección** a la que **acceder a memoria**. Los acceso a memoria son bien para **leer una instrucción** o un **dato**. En ambos casos esta dirección se almacena en el MAR. Cuando se accede para leer una **instrucción**, la dirección se carga desde el **PC**. Cuando es para **acceder a un dato** llega del **registro de Instrucción**

El MAR se **carga** con el dato que hay en el **bus W** cuando la **microorden #LM** está activada (#LM = 0) y llega un **flanco de subida** por el reloj **clk**

## Bloque
 
TODO

## Implementación

El Registro MAR se implementa directamente con un **registro de 4 bits**. Su entrada es de 8 bits para conectarlo directamente al **BUS W**, pero sólo se leen los **4 bits de menor peso**. Mediante una AND y una NOT se captura el dato del bus cuando **LM# es 0** y llega un **flanco de subida**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/MAR/MAR-01.png)

## Pruebas

Circuitos de **ejemplo** para **probar** el MAR. En vez de hacer circuitos independientes, continuamos con la construcción del SAP-1

### Ejemplo 1: Visualización del MAR en los LEDs

Partimos del **ejemplo 1 del PC** y lo ampliamos para añadir el **registro MAR**. En este ejemplo visualizamos la dirección del MAR en los LEDs. **Añadimos el BUS W** y conectamos el **PC al slot 0**. La **microórden EP** la conectamos al HUB del bus para volcar el contenido del PC cuando lo indique la unidad de control

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/MAR/MAR-02.png)

El resto de **entradas de control** del HUB las conectamos a **0**. La entrada del MAR se conecta al BUS y le conectamos la **microorden #LM** de la **unidad de control**. Las etiquetas fuxia son el BUS W, las verdes son microórdenes, y las amarillas la señal de reloj del SAP-1

Lo **cargamos** y lo **probamos**. En el **vídeo** vemos que el funcionamiento es casi igual que el ejemplo 1 del PC: al apretar el pulsador se captura la dirección del PC y se incrementa (que inicialmente es 0). Según apretamos el pulsador veremos en los leds los números de 0 al 15

[![Click to see the youtube video](http://img.youtube.com/vi/CMq0I-njxaY/0.jpg)](https://www.youtube.com/watch?v=CMq0I-njxaY)

La primera vez que apretamos el pulsador, los LEDs todavía no se encienden porque el MARS ha captura un 0. En la siguiente pulsación ya se ve el 1.Nuestro **SAP-1** todavía no hace nada, pero al menos es capaz de **almacenar la dirección de memoria** para leer las instrucciones

