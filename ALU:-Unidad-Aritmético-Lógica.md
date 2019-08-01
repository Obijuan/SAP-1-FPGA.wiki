## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Programa de pruebas](#programa-de-pruebas)
  * [Ejemplo 1: Prueba de la ALU](#ejemplo-1-prueba-de-la-alu)
 
## Descripción

La **ALU** es un **circuito combinacional** que tiene **dos operandos** de entrada: A y B, y es capaz de ejecutar **dos operaciones** diferente. Según lo que indique la **microorden SU**, se realiza bien la operación de suma: **A+B** o bien la operación de resta **A-B**

La única diferencia entre A+B y A-B es el **signo de B**. En el primer caso se suma tal cual, mientras que en el segundo lo que se suma es el **complemento a 2 de B**. En ambos casos se realiza una **suma**. Esta es la **tabla de verdad** de la ALU

| SU | Operación |
|----|-----------|
| 0  |  A + B    |
| 1  |  A + (-B) |


## Implementación

Esta **ALU** de dos operaciones se implementa mediante un **sumador de 8 bits**, al que le llegan el **operador A** y por el otro lado bien **B** ó bien **-B**. Un **multiplexor de 2 a 1** de 8 bits selecciona el operador B. 

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ALU/ALU-01.png)

Al multiplexor le llegan directmente el **operador B**, y por la otra entrada el **complemento a 2 de B**, que se calcula **negando** todos los bits de B, usando una **puerta NOT de 8 bits**, y luego sumando 1. Es la **microorden SU** la que se usa para realizar esta selección

## Pruebas

Circuitos de **ejemplo** para **probar** la ALU. Continuamos con la **construcción del SAP-1**

### Programa de pruebas

Para **probar** la ALU usaremos este **programa de ejemplo**, que suma **8** al acumulador (inicialmente, después de reset A vale 0) y luego le resta **1**. Así, el **registro A** valdrá **0** inicialmente, luego **8** y por último **7**

| Dirección | Contenido | Instrucción | Descripción |
|-----------|-----------|-------------|-------------|
|  0        |  13       |  ADD 3      | Sumar el contenido de la dirección 3 (0x08) al registro A |
|  1        |  24       |  SUB 4      | Restar el contenido de la dirección 4 (0x01) del registro A |
|  2        |  F0       |  HLT        | Parar la ejecución y terminar |
|  3        |  08       |  Dato       | Dato almacenado en la dirección 3 |
|  4        |  01       |  Dato       | Dato almacenado en la dirección 4 |

El programa ocupa **5 bytes**. Los tres primeros son instrucciones y los dos segundos datos. La memoria en Icestudio la configuraremos de la siguiente manera:

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ALU/ALU-02.png)

### Ejemplo 1: Prueba de la ALU

Añadimos la **ALU** a nuestro SAP-1. Los operandos A y B llegan de los registros A y B respectivamente. La conectamos también al **bus W**, a través del slot 3 y con la activación de la **microorden EU**. Conectamos la **microorden SU** de la unidad de control a la ALU

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/ALU/ALU-03.png)

La salida del **acumulador A** lo mostramos por los **LEDs**, para comprobar si las operaciones se están realizando correctamente. Lo **cargamos** y lo probamos. Efectivamente aparece el número 8 (en binario) en los LEDs, y luego el 7. **¡La suma y la resta funcionan!**

[![Click to see the youtube video](http://img.youtube.com/vi/XQWWyOo3TpU/0.jpg)](https://www.youtube.com/watch?v=XQWWyOo3TpU)

¡Nuestro SAP-1 está casi terminado! Ejecuta las instrucciones LDA, ADD, SUB y HLT


