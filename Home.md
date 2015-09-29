# Documentación básica sobre FileManager.
***
### acerca de
FileManager es una herramienta de uso personal que agiliza el proceso de entrada/salida de datos de ficheros en los formatos sopotados: "txt", "text-only"(actualmente).

Para usar FileManager, deberás instanciarlo en tu proyecto con el constructor siguiente:
```
FileManager fm = new FileManager("/");
```
Si no encuentra ninguno, solicitará una ruta donde trabajar mediante un [JFileChooser](http://docs.oracle.com/javase/7/docs/api/javax/swing/JFileChooser.html) y cogerá la ruta del archivo nuevo como referencia.

### Entrada y Salida basica.

La entrada de datos se lleva a cabo auxiliándonos en la clase [Scanner](http://docs.oracle.com/javase/7/docs/api/java/util/Scanner.html) y procederemos del modo siguiente para extraer información del archivo al que previamente se habrá comprobado su existencia:

```
[...]
fm.abrirScanner();
/*
Queremos, en este caso ver los métodos más útiles.
*/
while(fm.hasNext()){
  fm.almacenarLinea(); //Almacena una línea en un buffer interno de la clase Concatenador.
  fm.mostrarBuffer();  //Este método imprime por pantalla lo que tiene el buffer mediante un System.out.println
  fm.almacenar();  //Almacena el siguiente token que tenga el Scanner.
  fm.alternar();  // En este caso, cierra el scanner y abre el impresor, nos preparamos para escribir.
  fm.volcar();    //Vuelca el contenido del buffer en el archivo que tiene abierto el impresor.
  fm.endl();      //Similar al método de C++ << endl; o a concatenar un "\n" funcional al archivo.
  fm.print("perro"); //Coloca la cadena "perro" en el puntero del impresor.
  fm.print(" muy grande.");  //Imprime con salto de linea.
  fm.close();  //Cierra cualquier dispositivo que estubiese abierto (Scanner o Impresor).
}
```