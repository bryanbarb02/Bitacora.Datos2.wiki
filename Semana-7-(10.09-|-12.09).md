# Modelado de UML
### Por qué es modelaje es necesario?
* Comunicar.
* Visualizar y controlar. 
* Entender.
* Gestionar riesgo.

### Por qué modelamos?
Es una técnica de ingeniería aceptada.
* Construcción y arquitectura.
* Electrónica.
* Sociología.
* Economía.
Es una simplificación de la realidad.

## Modelos
* Funcional. 
* Objeto.
* Dinámico.

### Casos de uso.
* Captura el comportamiento del sistema desde la experiencia del usuario.
* Intercambio de mensaje entre el sistema y el usuario.
* Descripción lógica de un caso de las necesidades.
* Diagrama de casos de uso.
   * include
   * extends: podría o no el caso de uso.  

## Diagrama de Clases
* No muestra el tiempo de ejecución(static view).
* Captura la estructura de los objetos.
* Asociación: 
   * 0...1 => de 0 a 1 suscripciones.
   * * => de cero a muchas suscripciones.
   * agrupación -<> => relación débil.
   * composición -<//> => relación fuerte. 

### Generalización(Herencia)
* Se generan objetos de clases concretas.

## Diagrama de Componentes
* Diagrama de módulos del sistema.
* Establece la relación entre cada uno de los módulos.

## Diagrama de Despliegue
* Librerías que se deben instalar para utilizar el programa.

## Diagrama de Secuencia(Modelo Dinámico)
* Formalizar el sistema.
* Visualizar la comunicación entre los objetos para la creación requerida.

# Patrones de Diseño 
* Es una solución que se puede reutilizar.
* Patrón: regularidad discernible en el mundo / diseño hecho por el hombre.
* Nombre.
* Problema: cuando aplica el caso.
* Solución: como definirla para dar solución.
* Consecuencia: lo positivo o negativo del patrón.

## Patrón Creacional
* Abstracción.

## Patrón Builder

### Cuando aplica:
* Componentes que se pueden hacer de forma independiente y unirlos luego.

### Consecuencias:
* Ocultar la estructura interna de un producto.

## Patrones Estructurales
* Asociado a tiempo de ejecución cuando es en objetos.

## Facade
* Proveer una interface que simplifica las operaciones.
* Crea un único punto de entrada para simplificar el uso.
* El cliente no tiene acceso directamente al sistema

### Cuando aplica:
* Para proveer una interface más simple a un sistema complejo.
* Cuando hay muchas dependencias de los clientes y las diferentes clases.
* Desacoplar el sistema del cliente.
* Los módulos deben tener la menor interacción posible.
* Tener un alto nivel de acoplamiento, para que las clases estén bien unidas entre ellas.
* Para definir un único punto de acceso para un subsistema.

### Consecuencias
* Bajo acoplamiento entre el cliente y el sistema. 

## Patrón Adapter
* Convertir la interface de la clase en otra que el cliente espera.
* Permite que las clases trabajen juntas.
* El cliente llama a operaciones en el adapter para obtener lo que se está solicitando.

### Cuando aplica:
* Cuando las clases de trabajo no son compatibles.











