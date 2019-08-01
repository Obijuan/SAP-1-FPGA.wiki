## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Programa de prueba](#programa-de-prueba)
  * [Ejemplo 1: Visualizando el registro B en los LEDs](#ejemplo-1-visualizando-el-registro-b-en-los-leds)

## Descripción

El **registro B** es de **8 bits** y se usa para **cargar datos desde memoria** para realizar **operaciones** con el registro A: sumas y restas. Es un registro que NO se usa explícitamente desde una instrucción, sino que es **interno**. Se carga desde el **BUS W** con la **microorden LB#**

Cada vez que se ejecuta una **instrucción de suma** (ADD) o de **resta** (SUB) el **registro B** se **carga** con el valor de la memoria situado en la dirección indicada por la instrucción. Así, la instrucción **ADD 3** carga el valor de la **dirección 3** en **B**

## Implementación

La implementación del **registro B** es exactamente igual que la del registro A. Sólo se ha cambiado el nombre de la microorden de carga: **LB#**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/Reg-B/Reg-B-01.png)

## Pruebas

Circuitos de **ejemplo** para **probar** el registro B. Continuamos con la **construcción del SAP-1**

### Programa de prueba

En la **primera fase** de la **ejecución** de las instrucciones **ADD** y **SUB**, se carga el **registro B** con el dato indicado en la dirección del argumento. En este **programa de prueba** se usan ambas instrucciones para comprobar si dos valores se cargan correctamente en el registro B. El **programa** es:

| Dirección | Contenido | Instrucción | Descripción |
|-----------|-----------|-------------|-------------|
|  0        |  13       |  ADD 3      | Sumar el contenido de la dirección 3 (0xC0) al registro A |
|  1        |  24       |  SUB 4      | Restar el contenido de la dirección 4 (0x03) del registro A |
|  2        |  F0       |  HLT        | Parar la ejecución y terminar |
|  3        |  C0       |  Dato       | Dato almacenado en la dirección 3 |
|  4        |  03       |  Dato       | Dato almacenado en la dirección 4 |

El programa no funciona porque todavía no están implementadas las instrucciones ADD y SUB. Simplemente nos servirá para **comprobar** que se **cargan** los valores correctos (0xC0 y 0x03) en el **registro B**. Con la primera instrucción se carga 0xC0 en el registro B. Con la segunda 0x03. Y por último termina

El programa ocupa **5 bytes**. Los tres primeros son instrucciones y los dos segundos datos. La memoria en Icestudio la configuraremos de la siguiente manera:

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/Reg-B/Reg-B-03.png)

### Ejemplo 1: Visualizando el registro B en los LEDs

**Ampliamos** nuestro **SAP-1** para añadirle el **registro B**, cuya salida conectamos a los LEDs para comprobar si está funcionando correctamente. Lo conectamos al **BUS W** y a la microorden **LB#** de la **unidad de control**. **Reordenamos** un poco el circuito:

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/Reg-B/Reg-B-04.png)

En la **memoria** metemos el programa anterior, que **carga dos valores en B** y luego termina. Inicialmente los LEDs están apagados. Al apretar el pulsador se ejecuta la **instrucción ADD 3** y se carga en B el valor **0xC0**, que es el que está en la dirección 3. Lo vemos en los LEDs

[![Click to see the youtube video](http://img.youtube.com/vi/1xQZCH-ztjM/0.jpg)](https://www.youtube.com/watch?v=1xQZCH-ztjM)

Con la segunda pulsación se ejecuta la **instrucción SUB 4**, que carga en **B** el **valor 0x03** y lo vemos también en los LEDs. Al apretar la tercera vez se **ejecuta HALT** y el procesador termina. Se enciende el LED rojo externo para indicar que ha parado. Si apretamos reset volvemos a comenzar

Este programa de pruebas no es espectacular, pero... ¡Nuestro SAP-1 sigue avanzando! :-)
