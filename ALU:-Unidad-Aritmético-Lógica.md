## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
 
## Descripción

El **registro B** es de **8 bits** y se usa para **cargar datos desde memoria** para realizar **operaciones** con el registro A: sumas y restas. Es un registro que NO se usa explícitamente desde una instrucción, sino que es **interno**. Se carga desde el **BUS W** con la **microorden LB#**

Cada vez que se ejecuta una **instrucción de suma** (ADD) o de **resta** (SUB) el **registro B** se **carga** con el valor de la memoria situado en la dirección indicada por la instrucción. Así, la instrucción **ADD 3** carga el valor de la **dirección 3** en **B**

## Implementación

La implementación del **registro B** es exactamente igual que la del registro A. Sólo se ha cambiado el nombre de la microorden de carga: **LB#**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/Reg-B/Reg-B-01.png)

## Pruebas

Circuitos de **ejemplo** para **probar** la ALU. Continuamos con la **construcción del SAP-1**

### Ejemplo 1: Visualizando el registro B en los LEDs


[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()

