## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Microórdenes](#micro%C3%B3rdenes)
* [Microinstrucciones](#microinstrucciones)
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Ejemplo 1: Visualizando las microórdenes de LDA](#ejemplo-1-visualizando-las-micro%C3%B3rdenes-de-lda)
  * [Ejemplo 2: Microinstrucciones por puerto serie](#ejemplo-2-microinstrucciones-por-puerto-serie)

## Descripción

La **matriz de control** es el circuito **combinacional** que genera las **señales de control** (microórdenes) necesarias en el **estado actual** para ejecutar la instrucción. Recibe como entrada el estado actual (las señales T1 - T6) y la instrucción en curso

## Bloque
 
TODO

## Microórdenes

Las **señales de control** que llegan a todos los elementos del procesador se denominan microórdenes. Así, por ejemplo, para cargar un dato en el registro A desde el bus se debe activar la microorden LA# (El símbolo # significa que es una señal activa a nivel bajo)

En esta **tabla** se resumen las **12 microórdenes** que tiene el procesador SAP-1. Se generan en la matriz de control, a partir del estado y la instrucción actual. Algunas son **activas a nivel bajo** y otras a **nivel alto**

| Nombre     | Descripción                             | 
|------------|-----------------------------------------|
| CP         | Incrementar el PC en 1                  | 
| EP         | Sacar el contador de programa PC al Bus | 
| LM#        | Cargar dato del bus en registro MAR     | 
| CE#        | Sacar la salida de la memoria al Bus    | 
| LI#        | Cargar el dato del bus en el registro de Instrucción |
| EI#        | Sacar el registro de instrucción al Bus | 
| LA#        | Cargar dato del bus en registro A       |   
| EA         | Sacar el registro A al Bus              | 
| SU         | Seleccionar operación de resta          | 
| EU         | Sacar el resultado de la Alu por el Bus |  
| LB#        | Cargar dato del bus en registro B       | 
| LO#        | Cargar dato del bus en registro OUT     | 

## Microinstrucciones

En total hay **12 microórdenes** que varían según los ciclos T1 - T6. A la **agrupación** de estas microórdenes en una **palabra de 12 bits** la denominamos **microinstrucción**. Así, en cada ciclo se genera una microinstrucción de 12-bits. Este es el **formato** de las microinstrucciones:

**CP EP LM# CE# LI# EI# LA# EA SU EU LB# LO#**

Por ejemplo, la **microinstrucción 0x5E3** se corresponde el siguiente estado de las microórdenes:

| CP |EP |LM#| CE#| LI#| EI#| LA#| EA| SU| EU| LB#| LO#|
|----|---|----|---|----|----|----|---|----|---|---|---|
| 0  | 1 | 0  | 1 | 1  |  1 |  1 | 0 |  0 | 0 | 1 | 1 |

Los tres primeros ciclos (T1, T2 y T3) son los **mismos** para todas las instrucciones. Control el acceso a memoria para la lectura de la instrucción e incremento del contador de programa (PC). Las **microinstrucciones** que se generan son:

| Estado |  Microinstrucción | Microórdenes activas |
|--------|-------------------|-------------------|
|  T1    |  0x5E3            |  EP y LM#         |
|  T2    |  0xBE3            |  CP               |
|  T3    |  0x263            |  CE# y LI#        |

En los ciclos T4, T5 y T6 las microinstrucciones dependen de la instrucción a ejecutar. Se muestran en esta **tabla**:

|Instrucción| Estado | Microinstrucción | Microórdenes activas |
|-----------|--------|------------------|----------------------|
| LDA       |   T4   |  0x1A3           | LM# y EI#            |
| LDA       |   T5   |  0x2C3           | CE# y LA#            |
| LDA       |   T6   |  0x3E3           | Ninguna              |
|-----------|
| ADD       |   T4   |  0x1A3           | LM# y EI#            |
| ADD       |   T5   |  0x2E1           | CE# y LB#            |
| ADD       |   T6   |  0x3C7           | LA# y EU#            |
|-----------|
| SUB       |   T4   | 0x1A3            | LM# y EI#            |
| SUB       |   T5   | 0x2E1            | CE# y LB#            |
| SUB       |   T6   | 0x3CF            | LA#, SU y EU         |
|-----------|
| OUT       |   T4   | 0x3F2            | EA y LO#             |
| OUT       |   T5   | 0x3E3            | Ninguna              |
| OUT       |   T6   | 0x3E3            | Ninguna              |


## Implementación

La matriz de control se puede implementar usando cables y puertas lógicas. Esto se denomina **implementación cableada**. Para ello sólo necesitamos conocer las **ecuaciones booleanas** que definen cada microorden: Nos indican cuándo se tienen que activar

| Nombre     |  Ecuación |
|------------|-----------|
| CP         |  Cp = T2 | 
| EP         |  Ep = T1 |
| LM#        |  LM = T1 + T4.(LDA + ADD + SUB)  |
| CE#        |  CE = T3 + T5.(LDA + ADD + SUB)  |
| LI#        |  LI = T3  |
| EI#        |  EI = T4.(LDA + ADD + SUB) | 
| LA#        |  LA = T5.LDA + T6.(ADD + SUB) |   
| EA         |  EA = T4.OUT  |
| SU         |  SU = T6.SUB |
| EU         |  EU = T6.(ADD + SUB)  |  
| LB#        |  LB = T5.(ADD + SUB)  |
| LO#        |  LO = T4.OUT  |

Para obtener las señales que son **activas a nivel bajo** (#), sólo hay que conocer su ecuación como si fuesen activas a nivel alto y simplemente aplicar una **puerta not**

Ejemplo: ¿Cuándo se debe activar la señal LA#?. Mirando su ecuación vemos que se activará en el ciclo **T5** cuando la instrucción es **LDA** o bien en el ciclo **T6** si se trata de la instrucción **ADD** o **SUB**. Luego aplicamos un not y ya tenemos la microorden LA#

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-matrix/control-mat-02.png)

## Pruebas

Circuitos de **ejemplo** para **probar** la matriz de control

### Ejemplo 1: Visualizando las microórdenes de LDA

Usamos el **secuenciador** y el **decodificador de instrucciones** para **probar** la matriz de control. Introducimos el código de operación de la instrucción LDA y capturamos con el **analizador lógico** 7 microórdenes y el reloj. Este es el **circuito**:

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-matrix/control-mat-03.png)

Este es el **resultado** que obtenemos. Sólo se muestran **7 microórdenes** más el reloj. En total 8 canales, que es lo máximo disponible en el **analizador lógico** que tengo

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-matrix/control-mat-04.png)

En la **página 149** del libro de referencia "Digital Computer Electronics", **figura 10-5** vemos todas las microórdenes correspondientes al **ciclo de instrucción de LDA**. Lo comparamos con el generado por nuestro **circuito en la FPGA**, y es igual, aunque no están todas las microórdenes. ¡Vamos bien! :-)

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-matrix/control-mat-05.png)

### Ejemplo 2: Microinstrucciones por puerto serie

Para **verificar** que la matriz de control está generando todas las **microórdene**s correctamente usaremos este **circuito de ejemplo** que envía las **microinstrucciones** por el **puerto serie** al ordenador, para así comprobar si los valores son los mismos que los indicados en el libro de referencia

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-matrix/control-mat-06.png)

Las **12 microórdenes** generadas por la **matriz de control** se agrupan una **palabra de 16 bits**, rellenando los **4 bits de mayor** peso con **0**. Esta palabra se transmite por el puerto serie en cada **flanco de subida** de la señal de reloj

**Cargamos** el circuito en la FPGA para probarlo. En el ordenador abrimos el **Script Communicator**. Al apretar el **pulsador** nos aparecerá en el terminal la cadena:  **05 e3 0b e3 02 63 01 a3 02 c3 03 e3**. La agrupamos en palabras de 16 bits y eliminamos el 0 de la izquierda: **5E3 BE3 263 1A3 2C3 3E3**. Se muestra en este **vídeo**

[![Click to see the youtube video](http://img.youtube.com/vi/w_M3xzIuRok/0.jpg)](https://www.youtube.com/watch?v=w_M3xzIuRok)

Repetimos para el resto de instrucciones y **comparamos** los resultados con la **tabla de microinstrucciones**. El resultado es correcto. **¡Nuestra matriz de control funciona perfectamente!** :-)

