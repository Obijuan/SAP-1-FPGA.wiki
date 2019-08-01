## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Programa de prueba](#programa-de-prueba)

## Descripción

El **registro B** es de **8 bits** y se usa para **cargar datos desde memoria** para realizar **operaciones** con el registro A: sumas y restas. Es un registro que NO se usa explícitamente desde una instrucción, sino que es **interno**. Se carga desde el **BUS W** con la **microorden LB#**



TODO

## Implementación

TODO

## Pruebas

TODO

### Programa de prueba

TODO

| Dirección | Contenido | Instrucción | Descripción |
|-----------|-----------|-------------|-------------|
|  0        |  03       |  LDA 3      | Cargar en el registro A el valor contenido en la dirección 3 (0xAA) |
|  1        |  04       |  LDA 4      | Cargar en el registro A el valor contenido en la dirección 4 (0x55) |
|  2        |  F0       |  HLT        | Parar la ejecución y terminar |
|  3        |  AA       |  Dato       | Dato almacenado en la dirección 3 |
|  4        |  55       |  Dato       | Dato almacenado en la dirección 4 |


[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()


