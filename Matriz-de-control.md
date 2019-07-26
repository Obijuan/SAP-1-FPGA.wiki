## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Microórdenes](#micro%C3%B3rdenes)
* [Implementación](#implementaci%C3%B3n)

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

## Implementación

La matriz de control se puede implementar usando cables y puertas lógicas. Esto se denomina **implementación cableada**. Para ello sólo necesitamos conocer las **ecuaciones booleanas** que definen cada microorden: Nos indican cuándo se tienen que activar

| Nombre     | Descripción |  Ecuación |
|------------|-------------|-----------|
| CP         | Incrementar el PC en 1                  | Cp = T2 | 
| EP         | Sacar el contador de programa PC al Bus | Ep = T1 |
| LM#        | Cargar dato del bus en registro MAR     | LM = T1 + T4.(LDA + ADD + SUB)  |
| CE#        | Sacar la salida de la memoria al Bus    | CE = T3 + T5.(LDA + ADD + SUB)  |
| LI#        | Cargar el dato del bus en el registro de Instrucción | LI = T3  |
| EI#        | Sacar el registro de instrucción al Bus | EI = T4.(LDA + ADD + SUB) | 
| LA#        | Cargar dato del bus en registro A       | LA = T5.LDA + T6.(ADD + SUB) |   
| EA         | Sacar el registro A al Bus              | EA = T4.OUT  |
| SU         | Seleccionar operación de resta          | SU = T6.SUB |
| EU         | Sacar el resultado de la Alu por el Bus | EU = T6.(ADD + SUB)  |  
| LB#        | Cargar dato del bus en registro B       | LB = T5.(ADD + SUB)  |
| LO#        | Cargar dato del bus en registro OUT     | LO = T4.OUT  |

Para obtener las señales que son **activas a nivel bajo** (#), sólo hay que conocer su ecuación como si fuesen activas a nivel alto y simplemente aplicar una **puerta not**

Ejemplo: ¿Cuándo se debe activar la señal LA#?. Mirando su ecuación vemos que se activará en el ciclo **T5** cuando la instrucción es **LDA** o bien en el ciclo **T6** si se trata de la instrucción **ADD** o **SUB**. Luego aplicamos un not y ya tenemos la microorden LA#

(* Circuito *)


TODO

## Pruebas

Circuitos de **ejemplo** para **probar** la matriz de control

### Ejemplo 1: Visualizando las microórdenes de LDA

TODO

[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()


