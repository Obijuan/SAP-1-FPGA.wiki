## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO
* [Implementación](#implementaci%C3%B3n)
* [Pruebas](#pruebas)
  * [Ejemplo 1: Probndo HALT](#ejemplo-1-probando-halt)

## Descripción

La **unidad de control** es la encargada de enviar las señales para **coordinar** el resto de componentes. Es el **cerebro** del procesador. Está formada por **tres elementos**:

* [Secuenciador](https://github.com/Obijuan/SAP-1-FPGA/wiki/Secuenciador)
* [Decodificador de Instrucción](https://github.com/Obijuan/SAP-1-FPGA/wiki/Decodificador-de-instrucci%C3%B3n)
* [Matrix de control](https://github.com/Obijuan/SAP-1-FPGA/wiki/Matriz-de-control)

## Bloque
 
TODO

## Implementación

La **unidad de control** se implemente a partir de los tres componentes que ya conocemos: **Secuenciador**, **Decodificador de instrucción** y **Matriz de control**. Tiene un **biestable RS de estado**, que indica si la unidad está funcionando o no. Al hacerse un reset por defecto se enciende

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-unit/control-01.png)

Cuando le llega la **instrucción HALT** por su entrada **opcode**, su estado cambia a **desconectada**, por lo que este **biestable RS** se pone a **0** y **bloquea** la **señal de reloj**, que deja de llegar al resto de componentes. Todo el procesador se **detiene**. Sólo volverá a arrancar si se hace un **reset**

En esta primera versión, la unidad de control ejecuta un **ciclo completo de instrucción** cada vez que recibe un **tic por start** (y siempre que esté encendida). Terminado el ciclo se queda esperando a que llegue otro tic. Esto nos permite ejecutar los programas paso a paso

La **salida** de la unidad de control son las **12 microórdenes**, la **señal de reloj** (clk) y su estado (busy)

## Pruebas

Circuitos de **ejemplo** para **probar** la unidad de control

### Ejemplo 1: Probando HALT

Al **probar** la matriz de control prácticamente ya hemos probado toda la **unidad de control**. Sólo nos falta comprobar que la **instrucción HALT** detiene el sistema. Lo probamos en este ejemplo. Inicialmente tenemos el **LED7** que estará **apagado** (porque la unidad de control está encendida)

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/control-unit/control-02.png)

Al **apretar el pulsador**, se captura el **código de operación** de **HALT** y llega a la Unidad de control. Veremos cómo el **LED7 se enciende** y si conectamos el analizador, comprobamos que a partir de ese momento las microórdenes no cambian. Ni hay señal reloj

[![Click to see the youtube video](http://img.youtube.com/vi/B-2FEkudqWM/0.jpg)](https://www.youtube.com/watch?v=B-2FEkudqWM)

Si ponemos el **código de operación** de otra instrucción, por ejemplo el de LDA, entonces el **LED NO se encience** y sí vemos correctamente las señales con el **analizador**, igual que en los ejemplos la matriz de control. **¡Nuestra unidad de control está operativa y lista!**
