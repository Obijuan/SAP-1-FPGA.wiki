## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Microórdenes](#micro%C3%B3rdenes)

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

TODO

## Pruebas

Circuitos de **ejemplo** para **probar** la matriz de control

### Ejemplo 1: Visualizando las microórdenes de LDA

TODO

[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()


