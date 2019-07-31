## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](https://github.com/Obijuan/SAP-1-FPGA/wiki/Registro-de-instrucci%C3%B3n-(IR)#pruebas)
  * [Ejemplo 1: Visualización del IR en los LEDs](#ejemplo-1-visualizaci%C3%B3n-del-ir-en-los-leds)
  * [Ejemplo 2: Visualización del IR en el Display y el PC en los LEDs](#ejemplo-2-visualizaci%C3%B3n-del-ir-en-display-y-pc-en-los-leds)
  * [Ejemplo 3: Visualización del IR por el puerto serie y el PC en los LEDs](#ejemplo-3-visualizaci%C3%B3n-del-ir-por-el-puerto-serie)

## Descripción

El **registro de instrucción** almacena la **instrucción** apuntada por el contador de programa (PC), para ser **ejecutada**. Con la **microorden LI#** se captura el dato del bus en este registro, al llegar un **flanco de subida** en clk. La unidad de control debe también **CE#** para que la memoria vuelque al BUS la instrucción

El **registro RI es de 8 bits**, ya que las instrucciones del SAP-1 son de 8 bits. Los **4 bits de mayor peso** almacenan el **código de la operación** y los **4 de menor peso** el **operando**, en las instrucciones que lo requieren

## Implementación

La implementación del regitro IR es similar a la del MAR. Se usa un **registro de 8 bits** que emite un tic por su entrada de load cuando la **señal LI# está a cero** y llegue un **flanco de subida por clk_in**. Su salida se saca directamente

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/IR/IR-01.png)

Adicionalmente se añade la **salida changed** que emite un **tic** cuando se ha **cargado un valor** en este registro. Esto nos permite conectar el display SPI fácilmente para mostrar su contenido, o bien enviarlo por el puerto serie para visualizarlo en el ordenador

## Pruebas

Circuitos de **ejemplo** para **probar** el registro de instrucción. Continuamos con la **construcción del SAP-1**

### Ejemplo 1: Visualización del IR en los LEDs

Añadimos a nuestro ejemplo 1 de la memoria el **registro de instrucción**. Usamos la **microorden CE#** para **volcar** al **bus W** la instrucción almacenada en la memoria. Esta señal la conectamos a la **entrada CS1** del **HUB del bus** mediante una puerta not (ya que es activa a nivel bajo)

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/IR/IR-02.png)

La instrucción almacenada en la **RAM** se envía al bus por el slot 1, usando la etiqueta **RAM[7:0]**. La entrada del IR se conecta al bus directamente (etiqueta W[7:0]) y por su entrada LI# se conecta la **microorden LI#** de la unidad de control. La salida de IR se lleva a los **LEDs** para visualizar la instrucción

El **código de operación** de la instrucción almacenada en IR se lleva a la entrada de la **unidad de control**, a través de la etiqueta op[3:0]. Ahora ya puede generar las microórdenes necesarias para **ejecutar la instrucción** leída desde la memoria

En este **vídeo** lo vemos en funcionamiento. Cada vez que **apretamos el pulsador** se **carga** la siguiente **instrucción** desde la memoria al **registro IR** y se muestra en binario en los **LEDs**. En los 4 bits superiores vemos el código de operación. Con la sexta pulsación se ejecuta **HALT**, se enciende el **LED externo** rojo y se para la ejecución

[![Click to see the youtube video](http://img.youtube.com/vi/VCw9PQaPLIU/0.jpg)](https://www.youtube.com/watch?v=VCw9PQaPLIU)

Una vez ejecutada la instrucción HALT (código de operación 0xF0) sólo se puede volver a empezar haciendo un **reset de la placa**. **Nuestro SAP-1 ya es capaz de cargar las instrucciones de un programa**, una a una, y distinguirlas. Aunque de momento **sólo sabe cómo ejecutar HALT**

### Ejemplo 2: Visualización del IR en display y PC en los LEDs

Este es el mismo ejemplo anterior, pero mostrando el **registro IR en el display**. El contenido del **PC** se muestra en los **LEDs**. Hay que tener en cuenta que tras un ciclo de instrucción, el PC siempre apunta a la **siguiente instrucción**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/IR/IR-03.png)

Lo **cargamos** y lo **probamos**. En este **vídeo** lo vemos en funcionamiento. Al ejecutarse HALT, en el display vemos su código de operación: 0xF0 y el PC tiene el valor binario 6, ya que está apuntando a la dirección de la siguiente instrucción

[![Click to see the youtube video](http://img.youtube.com/vi/kaKooDcev6g/0.jpg)](https://www.youtube.com/watch?v=kaKooDcev6g)

### Ejemplo 3: Visualización del IR por el puerto serie

Este es el mismo ejemplo, pero mostrando el **registro IR** por el **puerto serie** en vez del display SPI. Es muy útil para hacer pruebas si no se dispone del display. Por los LEDs se muestra el PC

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/IR/IR-04.png)

En este **vídeo** lo vemos en acción. En el terminal del **Script Communicator** vemos las **6 instrucciones**: 09, 1A, 1B, 2C, E0 y  F0:

[![Click to see the youtube video](http://img.youtube.com/vi/eGrOPyBdGU0/0.jpg)](https://www.youtube.com/watch?v=eGrOPyBdGU0)

