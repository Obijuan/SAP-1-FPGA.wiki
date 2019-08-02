## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
 
## Descripción

El SAP-1 dispone de un **puerto de salida de 8 bits**, denominado **OUT**. Le permite **sacar el dato** que se encuentra en el **registro A** hacia el exterior, para visualizarlo bien en **LEDs** o bien en **displays de 7 segmentos**. Para sacar la información se usa la instrucción OUT

## Implementación

Se implementa igual que **cualquiera de los registros** anteriores. De hecho, un puerto de salida no es más que un registro. Al recibirse la **microorden LO#** y llegar un **flanco de subida** por **clk** se carga con el valor del bus W. Este puerto es de **8 bits**

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/OUT/OUT-01.png)

## Pruebas

Circuitos de **ejemplo** para **probar** el puerto de salida. Finalizamos la **construcción del SAP-1**

### Ejemplo 1: 

[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()



