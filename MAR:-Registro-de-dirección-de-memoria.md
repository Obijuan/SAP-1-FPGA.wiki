## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)

## Descripción

El **registro MAR** es de **4 bits**, y contiene la **dirección** a la que **acceder a memoria**. Los acceso a memoria son bien para **leer una instrucción** o un **dato**. En ambos casos esta dirección se almacena en el MAR. Cuando se accede para leer una **instrucción**, la dirección se carga desde el **PC**. Cuando es para **acceder a un dato** llega del **registro de Instrucción**

## Bloque
 
TODO

## Implementación

El Registro MAR se implementa directamente con un **registro de 4 bits**. Su entrada es de 8 bits para conectarlo directamente al **BUS W**, pero sólo se leen los **4 bits de menor peso**. Mediante una AND y una NOT se captura el dato del bus cuando **LM# es 0** y llega un **flanco de subida**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/MAR/MAR-01.png)

## Pruebas

Circuitos de **ejemplo** para **probar** el PC. En vez de hacer circuitos independientes, empezamos con la construcción del SAP-1

### Ejemplo 1: Visualización del PC en los LEDs


[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)](https://www.youtube.com/watch?v=)

