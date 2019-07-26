## Contenido

* [Descripción](#descripci%C3%B3n)
* TODO

## Descripción

El **BUS** es el componente por el que viajan los **datos de 8 bits** de una parte del procesador a otra. En la arquitectura del SAP-1 todos los elementos están interconectados a través de él

## Bloque
 
TODO

## HUB de acceso al BUS

El **BUS W** es un "cable" de 8 bits por el que viaja la información. Los elementos realizan **dos operaciones en este bus**: lectura y escritura. La **operación de lectura** es igual que en cualquier cable: simplemente conectamos los cables y ya podemos leer. Desde Icestudio usaremos etiquetas

El **volcado de datos** al bus no se puede realiar de cualquier forma, ya que si más de dos componentes escriben sus datos a la vez, se produciría una **colisión**, y la información se corrompería. En el SAP-1 se resuelve en la unidad de control. Se garantiza que en todo momento sólo hay uno o ningún elemento escribiendo en el bus

Los elementos vuelcan sus datos mediante una **puerta triestado**. Tienen una **entrada de 8 bits** con los datos a llevar a bus, y una **entrada de control** para realizar la escritura. Las** microórdene**s que controlan el volcado de datos al bus son:

| Microórdenes de volcado al bus |  Descripción |
|--------------------------------|--------------|
| EP                             | Volcado del registro PC |
| CE#                            | Volcado de la posición de memoria direccionada |
| EI#                            | Volcado del registro de instrucción |
| EA                             | Volcado del registro A |
| EU                             | Volcado del resultado de la Unidad Aritmético-Lógica (ALU) |











TODO

## Implementación


## Pruebas

Circuitos de **ejemplo** para **probar** el BUS

### Ejemplo 1: 

[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)]()


