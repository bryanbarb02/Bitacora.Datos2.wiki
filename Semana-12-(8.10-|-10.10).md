## Raid 1
* Implementación de espejado de datos.
* Uso frecuente.
* Tolerancia a fallos.
* 

## Raid 2
* No se usa actualmente.
* Shcanning implements exists.
* Rotan de forma simultanea.
* Paridad.
* Bit level striping.

## Raid 3
* Envío a nivel de bloque.
* Abogar por la paridad.
* Rota de forma sincronizada.
* Poco común.

## Raid 4
* Envío a nivel de bloque.
* Abogar por la paridad.
* Equivalente al raid 5.
* Cada disco trabaja de forma independiente.
* Input/Output pueden trabajar de forma paralela.

## Raid 5
* Envío a nivel de bloque.
* Tiene paridad distribuida.
* Tolerancia a fallos.
* Requiere almenos dos discos.
* Buen rendimiento.
* Rápida lectura.
* Lentas estructuras.
* Cantidad de espacios disponibles: (cantidad de discos - 1) x disco más pequeño.
* Se bajan todos los disco a nivel más pequeño.
* Capaz de repararse cuando falla un disco pero se vuelve más lento.
* XOR reconstruir características.

## Raid 6
* Paridad doble.
* Tolerancia a fallos.
* Envío a nivel de bloque.