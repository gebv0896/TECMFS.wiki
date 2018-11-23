## Lista de Features:

* 1.Crear el sistema de archivo (bajo esquema RAID 5)
   * Utilizada por: Sistema
   * Frecuencia: Siempre usada
   * Criticalidad: Alta
* 2.Establecer nodos para almacenar los datos del cliente o paridad
   * Utilizada por: Sistema
   * Frecuencia: Siempre usada
   * Criticalidad: Alta
* 3.Crear un servidor (Controller Node) encargado de los nodos.
   * Utilizada por: Sistema
   * Frecuencia: Siempre usada
   * Criticalidad: Alta
* 4.Gestionar el almacenamiento y lectura de los datos en los nodos.
   * Utilizada por: Servidor
   * Frecuencia: Siempre usada
   * Criticalidad: Alta.
* 5.Definir una estructura para el almacenamientos de los datos en el RAID.
   * Utilizada por: Servidor
   * Frecuencia: Siempre usada
   * Criticalidad: Alta
* 6.Gestionar el cálculo de la paridad
   * Utilizada por: Servidor
   * Frecuencia: Alta
   * Criticalidad: Media
* 7.Almacenar el metadata de los videos
   * Utilizada por: Servidor
   * Frecuencia: Media
   * Criticalidad: Baja
* 8.Reproducir los videos por streaming
   * Utilizada por: Servidor
   * Frecuencia: Alta
   * Criticalidad: Baja
* 9.Crear una aplicación (Odyssey Media Player) para reproducir.
   * Utilizada por: Cliente
   * Frecuencia: Alta
   * Criticalidad: Alta
* 10.Utilizar la configuración del metadata
   * Utilizada por: Cliente
   * Frecuencia: Media
   * Criticalidad: Media

## Lista de historias de usuario:

1. Como programador quiero crear un sistema de archivos bajo el esquema RAID 5.
1. Como programador quiero establecer nodos para almacenar los datos del cliente.
1. Como programador quiero crear un servidor que se encargue de los nodos.
1. Como programador quiero gestionar el almacenamiento y lectura de los datos.
1. Como programador quiero definir una estructura para el almacenamiento de los datos.
1. Como programador quiero gestionar el cálculo de la paridad.
1. Como programador quiero almacenar el metadata de los videos.
1. Como usuario quiero videos por medio de una aplicación.
1. Como usuario quiero reproducir los videos por streaming.
1. Como usuario quiero configurar el metadata del video.

## Distribución de historias de usuario por criticalidad:

![imagen](https://user-images.githubusercontent.com/22491018/48928997-20fb6f00-eeaa-11e8-823b-d15366cd73de.png)

## Plan de iteraciones que agrupen cada bloque de historias de usuario de forma que se vea un desarrollo incremental:

![imagen](https://user-images.githubusercontent.com/22491018/48929133-53599c00-eeab-11e8-9567-be590aa08f16.png)

## Descomposición de cada user story en tareas:

* 1.Como programador quiero crear un sistema de archivos bajo el esquema RAID 5.
   * Tareas:
       *  Crear el sistema de archivos con esquema RAID 5.
* 2.Como programador quiero establecer nodos para almacenar los datos del cliente.
   * Tareas:
       *  Almacenar los datos del cliente (bytes o paridad).
       *  Definir los parámetros de configuración de cada nodo.
       *  Parámetros: 
            *  IP/Port: Comunicación con el Controller Node
            *  Path: Dirección en el file system de la máquina dónde se guardarán los datos.
       *  Utilizar XML para establecer los parámetros de configuración.
       *  Definir un tamaño fijo para cada nodo.
       *  Definir un tamaño fijo de los bloques que conforman cada nodo.
* 3.Como programador quiero crear un servidor que se encargue de los nodos.
    * Tareas:
       * Almacenar los videos en los discos que forman parte del RAID.
       * Brindar la información almacenada de los videos (metadata).
* 4.Como programador quiero definir una estructura para el almacenamiento de los datos.
    * Tareas:
       * Definir una estructura para el almacenamiento de los datos.
       * Identificar dónde están almacenados los videos dentro del RAID.
       * Almacenar metadata de los videos que permita realizar búsquedas posteriores.
* 5.Como programador quiero gestionar el cálculo de la paridad.
    * Tareas:
       * Implementar un control del cálculo de la paridad.
       * Generar información de paridad.
       * Utilizar la información para la carga de los videos aún cuando se pierda algún disco del RAID.
* 6.Como programador quiero almacenar el metadata de los videos.
    * Tareas
       * Implementar los métodos de agregar, modificar, leer y eliminar para el metadata de los videos.
* 7.Como usuario quiero videos por medio de una aplicación.
    * Tareas:
       * Implementar un reproductor de videos.
       * Gestionar la búsqueda de videos para agregarlos al servidor.
       * Mostrar los controles para reproducir, pausar, adelantar y rebobinar el video.
* 8.Como usuario quiero reproducir los videos por streaming.
    * Tareas:
       * Proveer un mecanismo de streaming cliente servidor.
* 9.Como usuario quiero configurar el metadata del video.
    * Tareas:
       * Utilizar JSON para la configuración de la datos del cliente.
       * Agregar o eliminar vídeos.
       * Agregar, actualizar y eliminar el metadata (fecha, director, nombre, duración, entre otros).
       * Búsqueda de video utilizando el metadata.

## Asignación de tareas a cada miembro del equipo:
![imagen](https://user-images.githubusercontent.com/22491018/48929619-1cd25000-eeb0-11e8-9dfe-40814aa59880.png)


