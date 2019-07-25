# Procesador SAP-1

El **procesador SAP-1** (Simple As Possible) es un procesador académico extremadamente sencillo. Sólo tiene **5 instrucciones**. Está totalmente documentando en el **libro de referencia**: "Digital Computer Electronics", por Albert Paul Malvino y Jerald A, editado por primera verz en 1977

En este repositorio se están implementando varias versiones el SAP-1 en **FPGAs libres**, usando la herramienta [Icestudio](https://icestudio.io/). Todas las pruebas se están haciendo con la placa [Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki)

## Resumen

* Sólo **5 instrucciones**: LDA, ADD, SUB, OUT, HLT
* Códigos de operación compatibles con los procesadores **4004** y **8080** de Intel
* **Direccionamiento directo**: Las instrucciones LDA, ADD y SUB indican la dirección de memoria donde está el operando
* Un único **registro** accesible, de propósito general: A (Acumulador)
* Tamaño de **memoria**: 16 bytes

