06/08/2019
# **Stack and Heap**

## Stack
* Cuando un programa se está ejecutando se le llama proceso.
   * Memory layout
   * En memoria se crea una sola versión del código aunque se ejecute varios procesos de un mismo programa
   * Heap crece hacia arriba y el Stack crece hacia abajo.  
   * Se comporta como un LIFO.
   * Cada Stack Frame corresponde a una llamada a esa función.
   * Cuando se retorna la llamada el Stack Frame es removido.
   * Cada Stack Frame almacena 3 funciones:
      1. Variables automaticas.
      2. Numero de linea que se está llamando.
      3. Argumentos o paramentros de la función que se está llamando.
   * El programador interactua indirectamente(llamados o returns de métodos).

### Cuándo se usa?
   * Cuando hay que guardar variables pequeñas.
   * Las variables existen mientras se ejecute la función

### Ventajas.
   * Memoria temporalmente independiente.
   * Eficiente: tiempo y espacio.
   * Copias locales.
### Desventajas.
   * Poco tiempo de vida.
   * No permite comunicación entre quien hace el llamado y quien está dentro.


## Heap
   * Sección del memory layout.
   * No se secciona automáticamente.
   * El programador interactua directamente con el Heap.

### Como comunicarse con el Heap:
   * Solo no se puede llegar a interactuar con el Heap utilizando otros lenguajes de programación.
   * Se tiene un API.
   * malloc:
      1. Asigna un solo bloque de memoria.
      2. Obtiene el puntero que nos da la dirección de memoria.
      3. Reserve un bloque de memoria y reserva un puntero. 
   * calloc:
      1. Se inicia a 0 el contenido de cada elemento del array dinámico.
      2. Asigna múltiples bloques de memoria y los inicializa en 0.
   * realloc:
      1. Asigna/cambia el tamaño.
   * free:
      1. librera memoria.

### Cuándo se usa?
   * Cuando necesito asignar bloques de memoria largos.
   * Requiere una variable durante mucho tiempo.
   * Estructuras que crecen dinamicamente.

### Ventajas.
   * Más tiempo de vida.
   * Tamaño: se define cuanto tamaño se necesita.
### Desventajas:
   * Requiere más trabajo.
   * Más bugs.
 

# **Punteros**
* El programador puede manipular la memoria.
* No almacena el valor, señala donde está la variable.
* Almacena una referencia hacia un valor.
* Es un tipo de dato especial(en C).
* Cuando declara un puntero se reserva un espacio de memoria.
* El espacio de memoria es equivalente a un integer.

***

08/08/2019
* Sin lección

***