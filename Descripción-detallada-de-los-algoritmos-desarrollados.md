* **Cliente**
  * **sendFile(string Path):** Método encargado de comunicar al cliente con el servidor, por medio del envío de solicitudes en formato JSON y del envío de vídeos para ser procesados por el servidor y posteriormente guardados en la base de datos. Para mantener la comunicación esté posee un Thread. Recibe como parámetro el Path del archivo a enviar. 
  * **Listen():** Método encargado de mantenerse a la espera de una respuesta del servidor, para esto implementa un Thread; en la mayoría de los casos recibe un archivo de video para ser reproducido, en otros recibe información de los videos guardados en la base de datos.

* **Servidor**
  * **particiona(string archivo):** Método encargado de particionar el archivo de vídeo(en bytes) en partes iguales(pesan lo mismo), esto para poder ser enviado a los discos del RAID 5 y posteriormente realizar el cálculo de paridad y almacenar dichos archivos para su posterior uso. Recibe como parámetro el archivo que será particionado para su almacenamiento.

  * **readByBits(string archivo):** Método encargado de leer el archivo enviado por el cliente (vídeo) como texto, es decir que se abre el vídeo como si fuera un archivo de texto y se van cambiando los caracteres que se obtiene a su representación en bits, posteriormente se pasan a un método de partición.

  * **binToChar(char string[]):** Método encargado de cambiar 8 bits(cadena de 1 y 0) a un carácter (ASCII); la unión de estos caracteres es la representación del vídeo en texto. Recibe como parámetro un arreglo de string(cadena a convertir).

  * **readByAscii(const char archivo):** Este método es empleado cuando el cliente solicita un vídeo de la base de datos, el servidor realiza la solicitud al RAID 5, el cual lo busca y retorna un archivo en binario, el método se encarga de ir leyendo el documento cada 8 bits, los cuales son enviados al método binToChar().

  * **sendFile():** Método encargado de comunicar al servidor con el cliente, por medio del envío de respuestas en formato JSON y del envío de vídeos para ser reproducidos por medio de streaming. Para mantener la comunicación esté posee un Thread.
  * **Listen()**:Método encargado de mantenerse a la espera de una solicitud del cliente por medio del protocolo definido en formato JSON, para esto implementa un Thread; puede recibir una solicitud o un archivo de video para ser procesado y posteriormente guardado en la base de datos.

