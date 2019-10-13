# Almacenamiento
* Almacenamiento primario: RAM.
* Almacenamiento secundario: Disco duro, disco solido, usb, ...

## Disco Duro
* Unidad de almacenamiento no volátil.
* Almacena información en platos rígidos que rotan rápidamente y tiene superficies magnéticas.
* Dispositivo de acceso local.

### Platos
* Cada plato está dividido en discos concéntricos.
* Cada plato tiene pistas, la más al centro se llama pista 0,
* Hay pistas a cada lado del plato  y hay pista cero a cada lado del plato.
* Las pistas se dividen en pequeñas unidades llamadas sectores y pueden almacenar cerca de 512 byts.
* Se tienen espacios entre las pistas para encontrar errores y corregirlos. ademas de dividir los sectores.

### Closter 
* Son superficies de almacenamiento.
* Convierte los byts en pulsos magnéticos(escritura).

# IDB
* AIA (Advance Technology Attachment)
* SCSI (Small Computer System Interface)
   * Conjunto de estándares para conectar computadoras con dispositivos.
* SASS (Syntactically Awesome Style Sheets)
   * Versión actual.
   * Versión serial.

## Data Striping
* Divide lógicamente datos secuenciales.

## Mirroring
* Replica discos duros en espacios físicos adyacentes para mejorar la capacidad.

## Bit de Chequeo
* Busca que se agregue al final de una cadena binaria y dice si es par o impar.
* Permite el chequeo de errores.
* Bit de paridad PAR: pone 1 si el numero de unos es impar y 0 si es par.
* Bit de paridad IMPAR: pone un 0 si el numero de unos es impar y 1 si es par.
 