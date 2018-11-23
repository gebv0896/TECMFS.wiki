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

