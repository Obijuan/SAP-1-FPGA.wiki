## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
 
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

Para probar la ALU usaremos este programa de ejemplo, que suma 8 al acumulador (inicialmente, después de reset A vale 0) y luego le resta 1. Así, el registro A valdrá 0 inicialmente, luego 8 y por último 7



### Ejemplo 1: 


[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()

