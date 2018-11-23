Un RAID 5 es una división de datos a nivel de bloques que distribuye la información de paridad entre todos los discos miembros del conjunto (un mínimo de 3 discos para ser implementado). El RAID 5 posee un bajo coste de redundancia, generalmente se implementa con soporte a hardware para el cálculo de la paridad.

Cada vez que un bloque de datos se escribe en un RAID 5, se genera un bloque de paridad dentro de la misma división. Un bloque se compone a menudo de muchos sectores consecutivos de disco. El disco utilizado por el bloque de paridad está escalonado de una división a la siguiente, por eso se emplea el término “bloques de paridad distribuidos”. Las escrituras en un RAID 5 son costosas en términos de operaciones de disco.

Los bloques de paridad no se leen en las operaciones de lectura de datos, ya que esto sería una sobrecarga innecesaria y disminuiría el rendimiento. Sin embargo, los bloques de paridad se leen cuando la lectura de un sector de datos provoca un error (se encuentra dañado ). En caso de que falle un disco del conjunto, los bloques de paridad de los restantes discos son combinados matemáticamente para reconstruir los datos del disco que ha fallado.

![imagen](https://user-images.githubusercontent.com/22491018/48929763-33c57200-eeb1-11e8-8738-80382b1e8534.png)

* **checkDirectory(string path):** Es un método desarrollado para poder saber si el path ingresado es un directorio, un archivo, o no existe. esto se logra realizando una serie de comprobaciones al string ingresado y retornando un 0 si no existe, un 1 si es un directorio, o un 2 si es un archivo.

* **writeToFile(string data, string name, int disk):** writeToFile es el método encargado de crear un archivo dentro del RAID conteniendo la información ingresada en data, creando un archivo de nombre name y guardandolo en uno de los cuatro discos del RAID dependiendo del número ingresado en disk. 

* **readFromFile (string name, int disk):** Se trata del método encargado de obtener la información almacenada dentro del archivo de nombre name, almacenado dentro del disco disk en el RAID. Este método retorna un string con la información que puede ser luego utilizado para otras actividades.

* **readFromFile (string dir):** Cumple el mismo propósito del primer readFromFile, la diferencia se encuentra en que este solamente recibe un string que contiene el path completo al archivo que se desea obtener.

* **XOR(string first, string second):** El XOR es una operación lógica en la cual se comparan dos cadenas de caracteres del mismo tamaño, como resultado, el XOR retorna una tercera cadena de caracteres que contiene 0 si las dos cadenas coinciden en el carácter ubicado en una posición x, o 1 en caso contrario.

* **DeleteFile( string name):** Como lo indica el nombre, este método se encarga de eliminar el archivo ubicado en el path ingresado. 

* **getDisk(string dir):** Recibe un string que contiene un directorio y de ahí extrae el número de disco dentro del RAID y lo retorna, utilizado principalmente para volver a generar un disco cuando éste es borrado. 

* **RenameFile(string oldname, string newname):** Encuentra el archivo de nombre oldname dentro del RAID y lo reemplaza con un archivo de nombre newname que contenga la misma información.

* **BlockExists(string name):** Busca un bloque dentro del RAID de nombre name, y retorna el path al archivo si lo ha encontrado o “Sorry” si el bloque no existe.

* **getAllByName(string movieName):** Encuentra todos los archivos en el RAID de nombre name y retorna la información de todos los archivos en un mismo string pero separada por comas.

* **tokenize(string data):** Recibe un string y retorna un vector que contiene distintos string separando data en un nuevo string cada vez que encuentra una coma.

* **getMovie(string movieName):** Encuentra todos los archivos de nombre movieName y retorna toda la información unida en forma de string.


