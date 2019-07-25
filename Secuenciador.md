## Contenido

* [Descripción](https://github.com/Obijuan/SAP-1-FPGA/wiki/Secuenciador#descripci%C3%B3n)
* TODO
* [Mediciones](#mediciones)
* [Pruebas](#pruebas)
  * [Ejemplo 2: Salida del secuenciador en los LEDs](#ejemplo-2-salida-del-secuenciador-en-los-leds)
  * [Ejemplo 3: Modo en continuo](#ejemplo-3-ejecuci%C3%B3n-en-continuo)

## Descripción

El **secuenciador** es el elemento que genera la **señal de reloj** (clk) así como las **señales de estado** (T1,T2,T3,T4,T5 y T6) para la **ejecución** de las instrucciones

## Bloque
 
TODO

## Mediciones

Este es el **circuito de ejemplo** usado para realizar las **mediciones** del secuenciador

([01-Seq-mediciones.ice](https://github.com/Obijuan/SAP-1-FPGA/raw/master/examples/Secuenciador/01-Seq-mediciones.ice))

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/sequencer/seq-01.png)

Y este es el resultado de su captura con **Pulse-View**. Se ha utilizado un periodo de reloj de **2ms**:

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/sequencer/seq-02.png)


## Pruebas

Circuitos de **ejemplo** para **probar** el secuenciador

### Ejemplo 2: Salida del secuenciador en los LEDs

En este **ejemplo** se configura el secuenciador para que genere un **reloj** de **1 segundo de periodo** (1000 ms). Por los **LEDs** 0 - 5 se muestran las **señales de estado* T1 - T6 respectivamente. La señal de reloj se muestra por el **LED6. Por **LED7** se muestra el **estado del secuenciador**: cuando está encendido es que está ejecutando instrucciones (hay actividad) y cuando está en reposo se apaga

([02-Seq-LEDs.ice](https://github.com/Obijuan/SAP-1-FPGA/raw/master/examples/Secuenciador/02-Seq-LEDs.ice))

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/sequencer/seq-03.png)

En este **vídeo** lo vemos en acción. Al apretar el pulsador **arranca** un nuevo **ciclo de instrucción** y todas sus etapas se muestran en los **LEDs**. Al terminar el ciclo el secuenciador se queda en reposo, hasta que volvamos a apretar el botón. Esta es la **configuración manual**: Se ejecuta una instrucción cada vez que se aprieta el pulsador

[![Click to see the youtube video](http://img.youtube.com/vi/o9385jfFev0/0.jpg)](https://www.youtube.com/watch?v=o9385jfFev0)

### Ejemplo 3: Ejecución en continuo

El **modo manual** es muy cómodo porque nos permite **ejecutar las instrucciones paso a paso**: una instrucción cada vez que apretamos el botón (siempre que haya terminado la anterior). Pero lo podemos configurar para trabajar en el **modo continuo**, en el que se ejecuta una instrucción detrás de otra

![](https://github.com/Obijuan/SAP-1-FPGA/raw/master/wiki/sequencer/seq-04.png)

Simplemente hay que conectar la **señal done** del secuenciador con la de **start**, combinada con el arranque del pulsador mediante una **OR**. Con el **pulsador** emitimos el **tic inicial** que una vez que llega al secuenciador entra en el **bucle done-start** y no termina hasta que se haga un **reset**

En este **vídeo** se muestra en **acción**. El **periodo de reloj** está configurado a **200ms**. Para pararlo se hace un **reset** de la placa y el secuenciador vuelve al reposo. Al **apretar** el pulsador **arranca de nuevo**

[![Click to see the youtube video](http://img.youtube.com/vi/Kx84reMhPxE/0.jpg)](https://www.youtube.com/watch?v=Kx84reMhPxE)




