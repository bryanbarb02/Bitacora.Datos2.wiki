_27/08/2019_
## Lectura Proyecto#1.
## Entrega Quiz#2.

### Qué es tiempo?
* Cantidad de instrucciones en una cantidad de tiempo.
* ClockSpeed
   * Velocidad a la que corre un CPU.
   * Herts/Gigaherts

### Rendimiento de la CPU
* Ciclos por instrucción.
* Instrucciones por segundo.
* Instrucciones Elementales versus Instrucciones Compuestas.
* Instrucciones por ciclo.

## Instrucciones Elementales
* Instrucciones que dependen del input.
* Siempre toma la misma cantidad de tiempo.
* Cantidad de instrucciones elementales en un método.
* El tiempo(T) depende de la arquitectura o el hardware.
* 1T:
   * Basicos: +, -, /, %, ^
   * Bitwise: <<, >>
   * Logical: ==, !=, and, or, ~, ...
   * Jumps: returns, methodcalls
   * Asignación a una variable.


Clase Reposición
## Actividad: Contar el tiempo total que realiza una función.
## Problemas Comunes
Constante: 1 

Logarítmico: log N

Lineal: N

Lineal logarítmico: N log 

Cuadrático: N^2

Cubico: N^3

## Problemas Difíciles
Exponencial: 2^N

Factorial: N!


## Notación Asintótica.
* Como el algoritmo crece en la complejidad del N.
* Analizar el limite del algoritmo.
* Calcula los algoritmos con grandes inputs.

# Algoritmos de Búsqueda.
## Búsqueda Secuencial.
* Complejidad: O(n).
* El peor de los casos es que no esté.

## Busqueda Binaria.
* Complejidad: O log(O) (mayor complejidad).
* Siempre tienen que estar ordenado.

## Búsqueda por Interpolación.
* Complejidad: O(n).
* Trata de calcular el mejor medio.
* middle = low +((numbre - array[low])*(high - low))/(array[high] - array[low]);

## Hashing.
* Mapear un conjunto de datos.
* Convertir una llave en un indice.
* Restas sucesivas.
* Aritmetica modular.
* Mid-Square Method: desde el 0 hasta (2^r)-1.
* Folding Method
   * Dividir la llave en partes.
   * Combinar esas partes con operaciones.

## Colisiones.
* Son inevitables.
* Dos o más llaves tienen el mismo indice.

### Como lidiar con las condiciones?
* Propagar los registros: Buscar funciones que distribuyan muy aleatoriamente los registros podemos evitar "agrupaciones" de llaves que produzcan las mismas direcciones.
* Usar memoria extra: Se basa en poner un espacio de direcciones posibles mucho más grande que el número de registros a usar, de modo que si vamos a insertar 100 registros un espacio de 500 direcciones nos da una mejor opción de esparcir mejor.
* Colocar más de un registro en una dirección: A diferencia de los casos anteriores donde cada dirección almacena únicamente un registro, este concepto se basa en "buckets" o cubetas de datos en cada dirección, ahí se colocan algunos de los registros que colisionan de manera que al hacer una búsqueda debemos recuperar la cubeta entera y ahí buscar por el registro deseado. 

***

_29/08/2019_

# Pathfinding.
* Ruta más corta entre dos puntos.
* Basado en el Dijkstra.
* Implementado para matrices.
* La forma más simple es cuando no hay obstáculos.
* Ramdom Bounang: tiene un comportamiento errático.
* Object Tracing: seguir la pared de la izquierda o de la derecha.

### Breadth-First Serch: calcula todas las celdas que están alrededor, aumentando cada vez el radio de las celdas hasta encontrar el objetivo sabiendo el recorrido que tiene que hacer.
* Ineficiente.
### Distance-First Serch: asume que las distancia verticales y horizontales son iguales.
### Better Heuristic Pathfinding: con la misma entrada no siempre va a tener la misma salida.
* Distancias cerradas hacia el objetivo.
* Calcula la ruta mientras encuentra el objetivo.
* Toma menos tiempo e tomar una decisión.

## Pathfinding A*
* Preciso.
* Rapido.
* Común en juegos.
* Muy configurable según el contexto que se vaya a utilizar.
* Agrega el punto inicial a  una lista y chequea las adyacentes y así en forma recurrente.
* Costo de las celdas: F=G+H
   * G: Costo de punto inicial a un punto dado.
   * H(Heuristico): Costo de una posición cualquiera al objetivo.
   * F: Costo total.
   * Se escoge el Open-List que tenga menor valor.
   * Se asigna un valor a los movimientos vertical y horizontal, y uno mayor al diagonal.
 
### Como calcular H:
* Distancia de Euclides:
   * dx = targetX - currentX;
   * dy = targetY - currentY;
   * h = sqrt((dx+dy)+(dy*dy));
* Distancia Manhanttan:
   * dx = abs(targetX - currentX);
   * dy = abs(targetY - currentY);
   * h = dx + dy;
