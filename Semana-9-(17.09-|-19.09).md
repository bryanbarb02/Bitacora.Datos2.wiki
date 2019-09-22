_17/09/2019_
## Patrones Creaciónales

## Patrón Observer
* Crea una dependencia de un objeto.
* Notifica que se ha producido un cambio 
* Después del cambio el ConcretObserver detalla la información del cambio.

### Cuando aplica:
* Cuando una abstracción depende de otras condiciones.
* Cuando un cambio en un objeto sea notificado.
* Un objeto tenga la capacidad de notificar a otros objetos.

### Consecuencias:
* Desacopla al sujeto de los observadores.
* Permite comunicación masiva.
* Los observadores no tienen conocimiento de los otros sujetos(notifica pero no sabe a quienes).
* Es difícil para los observadores que fue lo que cambio.

## Cadena de Responsabilidades
* Un cliente recibe más respuestas.
* Existen varios destinatarios que puede responder una solicitud.

### Cuando aplica:
* Cuando un objeto puede atender más de una solicitud.
* Enviar información a varios objetos sin seleccionar uno en especifico.

### Consecuencias:
* Reduce el acoplamiento.
* Permite flexibilidad entre tareas(Distribuir tareas).
* Un paquete no sea entregado(una solicitud no sea respondida).

## Como seleccionar un patrón de diseño
* Que caso podría cambiar sin tener que cambiar el diseño.

# Calidad en el proceso.
## QA
* Aseguramiento de la calidad (**PROCESO**).
* Asegura que el proceso de desarrollo adecuado y cumpla con los objetivos del sistema.
* Auditoria.

## QC
* Control de calidad (**PRODUCTO**).
* Evaluar el producto que se está desarrollando.

## Testing
* Evaluar si el producto se está desarrollando de forma correcta.
* Ejecuta pruebas para encontrar defectos.

* QA y QC son esenciales para crear software de calidad.
* QA aplica calidad al proceso.
* QC aplica calidad al producto.

### Qué es calidad?
Grado en que un conjunto de características cumplen con los requerimientos.

## Requerimiento Funcional

## Requerimiento No Funcional
Atributos de calidad

***
_19/09/2019_

# Calidad de Software
* ISO/IEC 9126-1
* Crear las bases respecto a la calidad de desarrollo y software.
* Divisiones:
   * Modelo de Calidad.
   * Internal metries.
   * External metries.
   * Quality in use metries.
* Define los atributos internos y externos de calidad.
* Internos: estructura, código(atributos estáticos).
* Externos: como se comporta ante ciertas circunstancias, cualidades internas y externas.
* Finalidad: como prevee el sistema las necesidades.
* Confiabilidad: como el software mantiene el funcionamiento aunque las condiciones no sean las adecuadas.
* Usabilidad: que tan fácil es entender el sistema o que tan fácil alguien puede usar el sistema.
* Eficiencia: cuantos recursos está utilizando.
* Mantenibilidad.
* Portabilidad: como el sistema es trasladable de un sistema a otro.

## Buen software
* Fácil de controlar.
* Diseño sencillo.
* Cualquier persona puede trabajarlo.

## Testing
* Proceso para identificar errores.
* Se deja hasta el final del desarrollo.
* Test-lazy.
* test-Driven Desing.
   * Crea un código de prueba y luego prueba el código final.
* Black box testing.
   * Encontrar circunstancias en que el programa no funciona de forma adecuada.
   * Realizar pruebas exhaustivas.
   * Encontrar la mayor cantidad de errores posibles con una caso de prueba.
* White box texting.
   * Casos de prueba apartir de la estructura del programa.
   * Se enfoca en ejecutar la mayoría del código al menos una vez.
* Otras:
   * Unit testing.
   * Integration.
   * Component interfase testing.
   * System testing.

## Unit testing
* Pruebas de White Box.
* Mejorar la calidad del código.

## Buenas pruebas
* Automatizadas y predecibles.
* Fácil de implementar.
* Cualquiera puede ejecutarlas.
* Debe correr rápidamente.
* C++ => CppUnit.

## Disinn small
* Rigidity.
   * Software frágil.
* Inmovilidad.
   * Parte del sistema puede ser reutilizado pero es riesgos para el sistema.
* Viscosidad.
   * hay dos formas de hacer los casos, la rápida: haciendo parches y solucionando después, o la forma correcta.
* Needless complexity.
   * Contiene funciones que no son útiles.
* Repetición innecesaria.
   * Código repetido que se puede centralizar en un solo lugar.
* Opacidad.
   * Código difícil de entender.

# Algoritmos Geneticos
* Búsqueda inteligente para solucionar un problema.
* Simular el proceso de selección natural.
* Selección Natural.
* Genetic Inter.
* Mutación.
* Recombinación.

### Como puede representar la solución.
* Encontrar una solución dominante(Rep. Genética).
* Solución de Fitness.

### Conceptos
* Células: contienen cromosomas (cadenas de ADN).
* Cromosomas: conjunto de genes (Bloques de ADN).
* Genotipo: colección de genes.
* Reproducción: combinación de genes.
* Mutación: errores durante la reproducción.
* Fitness: que tanto puede reproducirse un individuo antes de morir.

### Como funciona
* Con una población random.
* Se calcula el fitness a cada generación para mantener a los más aptos.

### Cunado se detiene
* Numero de generaciones.
* No hay cambios genéticos.
* Encontrar un individuo con ciertas características.
* Puede que nunca se encuentre una solución.

### Definiciones
* Individuo: posible solución.
* Población: grupo de individuos.
* Espacio de búsqueda: todas las posibles soluciones al problema.
* Cromosomas: identificador de un individuo.
* Razgo.
* Genoma: colección de cromosomas en un individuo.

### Posibles soluciones
* Usando arreglos de bits.
* Usando representaciones de tamaño fijo.

### Vectores de bits
* Un arreglo que guarda bits (0, 1).

### Ahorro de espacio
* Tiene menos costo un arreglo de bits.
* Uso eficiente de los recursos.
* Usado para compilar datos encriptados o adyacentes.

## Función Fitness
* Medir la cantidad de todas las posibles soluciones.
* Definir cual solución tiene mayor probabilidad de reproducirse y de sobrevivir.

## Población inicial
* Se genera aleatoriamente.
* El tamaño depende del problema.
* Poblaciones muy grandes requieren más recursos.

## Selección
* Se selecciona parte de la población apartir del fitness para crear nueva población.

## Reproducción
* Cruce, mutación, invención.

## Mutación e invención
* Probabilidad baja (Mutación).
* Probabilidad muy baja (Invención).
* Mutación: 
   * Selecciona un bit random y la aplica un 1.
   * Selecciona X cantidad de individuos y les aplica un 1