## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Programa de pruebas](#programa-de-pruebas)
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas) 
  * [Ejemplo 1: Visualización de la RAM en el display](#ejemplo-1-visualizaci%C3%B3n-de-la-ram-en-el-display)
  * [Ejemplo 2: Visualización de la RAM por el puerto serie](#ejemplo-2-visualizaci%C3%B3n-de-la-ram-por-el-puerto-serie)

## Descripción

El **SAP-1** utiliza una **memoria RAM de 16x8**: 16 direcciones de memoria de 8 bits. En ella se almacenan tanto las **instrucciones** como los **datos**. La dirección de acceso es la que está guardada en el **registro MAR**. Para volcar su salida al **BUS W** se usa la **microorden CE#**

## Programa de pruebas

Para hacer las pruebas utilizaremos el **programa de ejemplo** 10-3 del libro de referencia "Digital Computer Electronics" que calcula la operación aritmética: 16 + 20 + 24 - 32. En esta **tabla** se muestra el **contenido de la memoria**

| Dirección | Contenido | Instrucción | Descripción |
|-----------|-----------|-------------|-------------|
| 0         |  0x09     | LDA 9       | Cargar en el acumulador A el valor almacenado en la dirección 9 |
| 1         |  0x1A     | ADD 10      | Sumar al acumulador el contenido de la dirección 10 (0xA)      |
| 2         |  0x1B     | ADD 11      | Sumar al acumulador el contenido de la dirección 11 (0xB)      |
| 3         |  0x2C     | SUB 12      | Restar al acumulador el contenido de la dirección 12 (0xC)     |
| 4         |  0xE0     | OUT         | Mostrar el acumulador  |
| 5         |  0xF0     | HLT         | Detener el procesaador |
| 6         |  0x00     | No usado    |  ----  |
| 7         |  0x00     | No usado    |  ----  | 
| 8         |  0x00     | No usado    |  ----  |
| 9         |  0x10     |  Dato       | Número 16 en decimal  |
| 10        |  0x14     |  Dato       | Número 20 en decimal  |
| 11        |  0x18     |  Dato       | Número 24 en decimal  |
| 12        |  0x20     |  Dato       | Número 32 en decimal  |
| 13        |  0x00     | No usado    | ----   |
| 14        |  0x00     | No usado    | ----   |
| 15        |  0x00     | No usado    | ----   |

## Implementación

Puesto que es una memoria de sólo lectura, la implementamos desde icestudio con una **tabla de 4 bits de entrada** y **8 de salida**. Como parámetro se introducen las **instrucciones en código máquina** junto a los **datos**. Esta es la memoria con el programa de ejemplo cargado

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/RAM/RAM-01.png)

La columna de la izquierda muestra la **dirección** en hexadecimal. En la siguiente columna está su **contenido**, en hexadecimal también. En algunas líneas se han añadido los caracteres // que permiten añadir **comentarios**, que no están en la memoria. Son para nosotros

## Pruebas

Circuitos de **ejemplo** para **probar** la memoria RAM. Continuamos con la construcción del SAP-1

### Ejemplo 1: Visualización de la RAM en el display

Ampliamos el ejemplo 1 del registro MAR **añadiendo la memoria RAM** con el **programa de ejemplo cargado**. Su salida la conectamos al **display SPI** para ver su contenido. La salida del **registro MAR** la sacamos por los **LEDs**. Así en los LEDs vemos la dirección y en el display su contenido

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/RAM/RAM-02.png)

En este **vídeo** se muestra en funcionamiento. Cada vez que se aprieta el **pulsador** se accede a la siguiente **dirección de memoria**, cuyo **contenido** se ve en el **display**. El parpadeo del display es efecto de la cámara. Al natural no se aprecia

[![Click to see the youtube video](http://img.youtube.com/vi/dQ0nlXowjrQ/0.jpg)](https://www.youtube.com/watch?v=dQ0nlXowjrQ)

https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/RAM/RAM-03.png

### Ejemplo 2: Visualización de la RAM por el puerto serie

Este es el mismo **ejemplo** pero mostrando el contenido de la memoria a través del **puerto seri**e, en vez de usar el display SPI. En un terminal de comunicaciones con vista hexadecimal veremos cómo llegan todos los bytes almacenados en la memoria, cada vez que se aprieta el botón 1

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/RAM/RAM-03.png)

En este **vídeo** se ve en funcionamiento

[![Click to see the youtube video](http://img.youtube.com/vi/Scxroc1P4E4/0.jpg)](https://www.youtube.com/watch?v=Scxroc1P4E4)


