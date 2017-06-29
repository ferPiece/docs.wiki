#### Todo lo referente a Python.
***

### Contenido
* [Introducción](#introducción)
* [Modo interactivo](#modo-interactivo)
* [Sintaxis](#sintaxis)
***

## Introducción

Python es un lenguaje de programación fácil de aprender, muy poderoso, es un lenguaje orientado a objetos, multiparadigma,
dinámico, con una sintaxis elegante y tipado dinámico ademas de ser interpretado, lo cual te ahorra tiempo de compilar.

Python permite escribir programas compactos y legibles. Los programas en Python son típicamente más cortos que sus programas equivalentes en C, C++ o Java por varios motivos:

los tipos de datos de alto nivel permiten expresar operaciones complejas en una sola instrucción
la agrupación de instrucciones se hace por sangría en vez de llaves de apertura y cierre
no es necesario declarar variables ni argumentos.

#### OPA...
Python es extensible: si ya sabes programar en C es fácil agregar una nueva función o módulo al intérprete, ya sea para realizar operaciones críticas a velocidad máxima, o para enlazar programas Python con bibliotecas que tal vez sólo estén disponibles en forma binaria (por ejemplo bibliotecas gráficas específicas de un fabricante). Una vez que estés realmente entusiasmado, podés enlazar el intérprete Python en una aplicación hecha en C y usarlo como lenguaje de extensión o de comando para esa aplicación.

Por cierto, el lenguaje recibe su nombre del programa de televisión de la BBC “Monty Python’s Flying Circus” y no tiene nada que ver con reptiles. Hacer referencias a sketches de Monty Python en la documentación no sólo esta permitido, ¡sino que también está bien visto!

## Modo interactivo

El intérprete de Python se instala normalmente en /usr/local/bin/python3.6 en las máquinas dónde está disponible; poner /usr/local/bin en el camino de búsqueda de tu intérprete de comandos Unix hace posible iniciarlo ingresando la orden:

     $ python3.6
     Python 3.6.0 (default, Dec 23 2016, 08:06:12)
     [GCC 4.8.2] on Linux
     Type "help", "copyright", "credits", or "license" for more information.
     >>>

Para usar el windows, recomiendo instalar [Cmder](http://cmder.net)

     On Windows:
     Python 3.6.0 (v3.6.0:41df79263a11, Dec 23 2016, 08:06:12) [MSC v.1900 64 bit (AMD64)] on win32
     Type "help", "copyright", "credits" or "license" for more information.
     >>>

Probar python de modo interactivo:

     >>> print ("Hello, Python!")
     Hola, Python!
     >>> 

### Codificación del código fuente

Por defecto, los archivos fuente son codificados en UTF-8 codificación estándar, a pesar de que la biblioteca estándar utiliza solamente ASCII para los identificadores. Para indicar convenciones de que el código fuente soporta UTF-8 o algún
otro tipo de codificación usar el comando especial #!

## Sintaxis