## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO

## Descripción

El **registro de instrucción** almacena la **instrucción** apuntada por el contador de programa (PC), para ser **ejecutada**. Con la **microorden LI#** se captura el dato del bus en este registro, al llegar un **flanco de subida** en clk. La unidad de control debe también **CE#** para que la memoria vuelque al BUS la instrucción

El **registro RI es de 8 bits**, ya que las instrucciones del SAP-1 son de 8 bits. Los **4 bits de mayor peso** almacenan el **código de la operación** y los **4 de menor peso** el **operando**, en las instrucciones que lo requieren

## Implementación

TODO

## Pruebas

Circuitos de **ejemplo** para **probar** el registro de instrucción. Continuamos con la construcción del SAP-1

### Ejemplo 1: Visualización del IR en los LEDs


[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()
