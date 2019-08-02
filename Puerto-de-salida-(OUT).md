## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Programa de pruebas](#programa-de-pruebas)
  * [Ejemplo 1: Mostrando resultados en el display](#ejemplo-1-mostrando-resultados-en-el-display)
 
## Descripción

El SAP-1 dispone de un **puerto de salida de 8 bits**, denominado **OUT**. Le permite **sacar el dato** que se encuentra en el **registro A** hacia el exterior, para visualizarlo bien en **LEDs** o bien en **displays de 7 segmentos**. Para sacar la información se usa la instrucción OUT

## Implementación

Se implementa igual que **cualquiera de los registros** anteriores. De hecho, un puerto de salida no es más que un registro. Al recibirse la **microorden LO#** y llegar un **flanco de subida** por **clk** se carga con el valor del bus W. Este puerto es de **8 bits**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/OUT/OUT-01.png)

Por la **salida out** se **emite un tic** cada vez que se **saca un valor** por el puerto. Es decir, cada vez que se ejecuta la **instrucción OUT**. Esto nos permite capturar el valor en otro registros, o enviarlo por el **puerto serie** o por un **display SPI**

## Pruebas

Circuitos de **ejemplo** para **probar** el puerto de salida. Finalizamos la **construcción del SAP-1**

### Programa de pruebas

Para hacer las **pruebas** utilizaremos el **programa de ejemplo** 10-3 del libro de referencia "Digital Computer Electronics" que calcula la operación aritmética: 16 + 20 + 24 - 32. Pero añadimos más **instrucciones OUT** para ver los **resultados intermedios**. El código máquina se muestra en **tabla**

| Dirección | Contenido | Instrucción | Descripción |
|-----------|-----------|-------------|-------------|
| 0         |  0x09     | LDA 9       | Cargar en el acumulador A el valor almacenado en la dirección 9 (0x10) |
| 1         |  0xE0     | OUT         | Mostrar el acumulador en el display  |
| 2         |  0x1A     | ADD 10      | Sumar al acumulador el contenido de la dirección 10 (0x14)      |
| 3         |  0xE0     | OUT         | Mostrar el acumulador en el display  |
| 4         |  0x1B     | ADD 11      | Sumar al acumulador el contenido de la dirección 11 (0x18)      |
| 5         |  0xE0     | OUT         | Mostrar el acumulador en el display  |
| 6         |  0x2C     | SUB 12      | Restar al acumulador el contenido de la dirección 12 (0x20)     |
| 7         |  0xE0     | OUT         | Mostrar el acumulador  |
| 8         |  0xF0     | HLT         | Detener el procesador |
| 9         |  0x10     |  Dato       | Número 16 en decimal  |
| 10        |  0x14     |  Dato       | Número 20 en decimal  |
| 11        |  0x18     |  Dato       | Número 24 en decimal  |
| 12        |  0x20     |  Dato       | Número 32 en decimal  |
| 13        |  0x00     | No usado    | ----   |
| 14        |  0x00     | No usado    | ----   |
| 15        |  0x00     | No usado    | ----   |


### Ejemplo 1: Mostrando resultados en el display

Llega el momento de **completar** nuestro SAP-1. La salida del **registro A** la conectamos al **BUS W** a través del slot 4 y usando la **microorden EA** de la unidad de control para volcar su contenido. La entrada del **registro OUT** se conecta al **BUS W**, y se usa la **microorden LO#** para capturar el dato

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/OUT/OUT-02.png)

Al **apretar el pulsador** la primera vez, se carga el valor **0x10** en el **registro A**, pero todavía no se muestra nada en el display. Al apretar la segunda vez, se ejecuta la **instrucción OUT** y ya se muestra su valor en hexadecimal: 0010. Los siguientes valores mostrados son: 24, 3C y 1C (Final)

[![Click to see the youtube video](http://img.youtube.com/vi/slfHs3QRjHE/0.jpg)](https://www.youtube.com/watch?v=slfHs3QRjHE)

En los **LEDs** se muestra el valor del **PC**, que apunta a la siguiente instrucción a ejecutar. El parpadeo en el display es efecto de la cámara: al verlo en real no se aprecia. Una vez mostrado el resultado final: 1C, al apretar el pulsador se ejecuta HLT y termina. Se enciede el LED externo

Para volver a ejecutarlo hay que apretar **reset** y repetir el proceso. **¡Nuestro SAP-1 está completado!**. Ya ejecuta las **cinco instrucciones**: LDA, ADD, SUB, OUT y HLT. Lo siguiente será encapsularlo en un bloque y programarlo


