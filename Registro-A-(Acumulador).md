## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Programa de prueba](#programa-de-prueba)
  * [Ejemplo 1: Visualizando el acumulador en los LEDs](#ejemplo-1-visualizando-el-acumulador-en-los-leds)

## Descripción

El **registro A** es de 8 bits, y es accesible desde nuestros programas. Mediante la **instrucción LDA** cargamos un valor en A desde memoria. Este registros sirve para almacenar los resultados de las operaciones (por eso se llama acumulador) y mostrarlas luego en el dispositivo de salida

El acumulador se carga desde el **BUS W** cuando se recibe la **microorden LA#** y llega un **flanco de subida** por el reloj (clk). Previamente en el bus se habrá volcado bien el dato a cargar de memoria (LDA) o bien el resultado de una operación en la ALU (ADD, SUB)

## Implementación

El **acumulador** se implementa igual que el registro IR, pero cambiando el nombre de la microorden. Está compuesto de un **registro de 8 bits** y la lógica para leer el dato del BUS cuando la microorden LA# sea 0 y llegue un flanco de subida por clk

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ACC/ACC-01.png)

También se le ha añadido la salida **changed** para visualizar su contenido fácilmente bien por el **puerto serie** o por el **display SPI**, facilitando la depuración del hardware

## Pruebas

Circuitos de **ejemplo** para **probar** el registro A. Continuamos con la **construcción del SAP-1**

### Programa de prueba

Con el acumulador implementado ya podemos **ejecutar** nuestra **segunda instrucción: LDA**. Esta instrucción accede a la dirección de memoria indicada como argumento y su valor lo carga en el **registro A**. El **programa de prueba** que colocamos en la **memoria**  es el siguiente:

| Dirección | Contenido | Instrucción | Descripción |
|-----------|-----------|-------------|-------------|
|  0        |  03       |  LDA 3      | Cargar en el registro A el valor contenido en la dirección 3 (0xAA) |
|  1        |  04       |  LDA 4      | Cargar en el registro A el valor contenido en la dirección 4 (0x55) |
|  2        |  F0       |  HLT        | Parar la ejecución y terminar |
|  3        |  AA       |  Dato       | Dato almacenado en la dirección 3 |
|  4        |  55       |  Dato       | Dato almacenado en la dirección 4 |

Ocupa **5 bytes**. De ellos los tres primeros se corresponden con instrucciones, y los dos últimos son datos. El programa carga primero el valor 0xAA en el registro A, luego carga el valor 0x55 y finalmente termina. El aspecto de la memoria es el siguiente:

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ACC/ACC-02.png)

### Ejemplo 1: Visualizando el acumulador en los LEDs

Continuamos con la **construcción del SAP-1**. En este ejemplo añadimos el **registro A** y su salida la conectamos a los **LEDs** para visualizarlo. El **registro de instrucción** (IR) lo conectamos al **BUS W** usando la microorden #EI. El registro A lee los datos del BUS W y se controla con la microorden #LA

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ACC/ACC-03.png)

En la **memoria** metemos el programa anterior, que carga dos valores en A y luego termina. Inicialmente los LEDs están apagado. Al **apretar el pulsador** se ejecuta la **instrucción LDA 3** y se carga en A el **valor 0xAA**, que es el que está en la dirección 3. Lo vemos en los LEDs

[![Click to see the youtube video](http://img.youtube.com/vi/dETt7wMrI5I/0.jpg)](https://www.youtube.com/watch?v=dETt7wMrI5I)

Con la **segunda pulsación** se ejecuta la **instrucción LDA 4**, que carga en A el **valor 0x55** y lo vemos también en los LEDs. Al apretar la tercera vez se **ejecuta HALT** y el procesador termina. Se enciende el **LED rojo** externo para indicar que ha parado. Si apretamos **reset** volvemos a comenzar

¡Nuestro SAP-1 ya ejecuta correctamente las instrucciones LDA! :-)
