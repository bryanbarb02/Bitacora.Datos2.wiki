# Diseño

### Técnicas
* Divide y vencerás.
* Backtracking.
* Programación dinámica.
* Greedy algorithms.
* Algoritmos genéticos.
* Algoritmos probabilísticos.

## Divide y Vencerás
* Dividir el problema un subproblemas.
* Resolver los subproblemas para resolver los problemas más grandes, así dar solución al problema original.
* Caso recursivo: dividir un problema hasta que no se pueda dividir más.
* Todos los subproblemas son diferentes entre ellos.
### Características:
* Aplicar recursividad.
* Muy eficiente.
* Trabajo en paralelo.
* Resolver de arriba hacia abajo.
* Ejemplo: Búsqueda Binaria, Merge Sort; ...

## Backtracking
* Probar secuencias de decisiones hasta que alguna funcione.
* Se puede encontrar una o varias posibles soluciones.
* Es un algoritmo recursivo.
* Permite una ruta para estar de un lado a otro.
* Se representa como un árbol.

## Programación Dinámica
* Divide los problemas en subproblemas.
* Igual a Divide y vencerás.
### Características de uso:
* La solución del problemas puede ser encontrada por la solución de uno de sus subproblemas.
* Resolver el mismo subprograma varias veces.
* Subestructura optima: encontrar las solución mediante la solución de un problema.
* Overlapping: encontrar un caso donde los subproblemas se repitan.
* Resolver un caso base puede dar solución a varios casos a la vez.

## Memorización
* Almacena resultados para no volver a resolver casos que ya tienen solución.

## Problema de mochila
* n objetos con pesos pi y beneficios bi asociados a cada objeto.
* No se pueden fraccionar los objetos (se cogen o no se cogen).
* Se define un problema más general en función del número de objetos y la capacidad C de la mochila: mochila(k,l,C)
* Resolver el problema consiste en obtener: mochila(1,n,C)
* Demostración: Si existe una solución mejor para el problema correspondiente, entonces es mejor que para el problema mochila(1, n, C), en contra de la hipótesis. Lo mismo se cumple en cualquier etapa de decisión.

## Greedy Algorithms
* Tomar la mejor decisión con la información que tiene en el momento.
* Podría no encontrar la solución optima pero se obtiene una solución cercana a la mejor.
* Tener un conjunto de candidatos.
* Seleccionar cuales son los mejores candidatos.
* Seleccionar si los candidatos funcionan para la solución.
* Evaluar el vector o una solución parcial.
* Seleccionar un valor optimo.

## Algoritmos Probabilísticos
* Toma una decisión con un posible valor de random.
* Se utiliza cuando se quiere una posible solución.
* Con la misma entrada es muy posible que se tenga resultados diferentes.
* El tiempo de respuesta depende del tiempo que se deje ejecutarse.

### Algoritmos Probabilísticos
* Algoritmos Numéricos
   * 90% de probabilidad de encontrar una respuesta correcta.
* Algoritmos de la Vegas
   * Toma decisiones random.
   * Puede o no encontrar una respuesta.
* Algoritmo de Monte Carlo
   * Alta probabilidad de encontrar una respuesta correcta.

# Web Development
* Documento que se encuentra por un buscador en www.
* Static pages: no cambia.
* Dinamic pages: se puede cambiar el contenido.

* Web application: es software que se puede correr en un web browser
### Está compuesto por:
* UI.
* Logic layer.
* Data layer.
* Necesita:
   * Browser
   * DB server.
   * Application server.
* web 1.0
* web 2.0




