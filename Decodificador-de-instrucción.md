## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Códigos de operación](#c%C3%B3digos-de-operaci%C3%B3n)
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Ejemplo 1: Prueba serie](#ejemplo-1-prueba-serie)

## Descripción

El **decodificador de instrucción** es un circuito combinacional que recibe por su entrada el **código de la instrucción** (opcode), de 4 bits, y activa una única salida correspondiente a la instrucción

## Bloque
 
TODO

## Códigos de operación

El SAP-1 tiene **5 instrucciones**, de 8 bits. Cada una se identificada con un código único, llamado **código de instrucción** (opcode), de **4 bits**, situado en los 4 bits de mayor peso de la instrucción. Esta es la **tabla** de los 5 códigos de instrucción:

| Instrucción | Opcode (4 bits) | Descripción  |
|-------------|-----------------|-------------|
| LDA         | 0x0             | Cargar dato en el registro A |
| ADD         | 0x1             | Sumar dato al registro A     |
| SUB         | 0x2             | Restar dato al registro A    |
| OUT         | 0xE             | Transferir el registro A al registro OUT |
| HLT         | 0xF             | Detener el procesador                    |

## Implementación

El **decodificador** de instrucción se implementa muy fácilmente mediante **comparadores**. Sólo hay que comparar el **código de instrucción** recibido con el código correspondiente para activar la señal de la instrucción

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/Decoder-Inst/decoder-02.png)

## Pruebas

Circuitos de **ejemplo** para **probar** el decodificador

### Ejemplo 1: Prueba serie

Para **comprobar** que el decodificador está funcionando correctamente le enviaremos **instrucciones desde el ordenador** a través del **puerto serie**, usando el **Script Communicator**. Sus salidas las conectamos a los **LEDs** para confirmar que se genera la señal correcta

([01-Serial-test.ice](https://github.com/Obijuan/SAP-1-FPGA/raw/master/examples/Decodificador-Instruccion/01-Serial-test.ice))

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/Decoder-Inst/decoder-01.png)



[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()


