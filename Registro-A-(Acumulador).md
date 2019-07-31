## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)

## Descripción

El **registro A** es de 8 bits, y es accesible desde nuestros programas. Mediante la **instrucción LDA** cargamos un valor en A desde memoria. Este registros sirve para almacenar los resultados de las operaciones (por eso se llama acumulador) y mostrarlas luego en el dispositivo de salida

El acumulador se carga desde el **BUS W** cuando se recibe la **microorden LA#** y llega un **flanco de subida** por el reloj (clk). Previamente en el bus se habrá volcado bien el dato a cargar de memoria (LDA) o bien el resultado de una operación en la ALU (ADD, SUB)

## Implementación

El **acumulador** se implementa igual que el registro IR, pero cambiando el nombre de la microorden. Está compuesto de un **registro de 8 bits** y la lógica para leer el dato del BUS cuando la microorden LA# sea 0 y llegue un flanco de subida por clk

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ACC/ACC-01.png)

También se le ha añadido la salida **changed** para visualizar su contenido fácilmente bien por el **puerto serie** o por el **display SPI**, facilitando la depuración del hardware

## Pruebas

Circuitos de **ejemplo** para **probar** el registro A. Continuamos con la **construcción del SAP-1**

### Ejemplo 1: Visualizando el acumulador en los LEDs



[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()

