### Contenido
---

 * [Introducción](#introducción)
 * [Comandos](#comandos-basicos)



### Introducción

El RPG Free  es un estilo de formato libre de desarrollo, similar a los leguajes de programacion como JAVA, Python, C++.
El RPG provee en sus especificaciones hojas de desarrollo, como la H, F, D, C, I entre otras.

    Algunas equivalentes en formato free:

    + CTL-OPT para especificaciones de control (H)
    + DCL-F para especificaciones de archivos (F)
    + DCL-S, DCL-DS, DCL-SUBF, DCL-C, DCL-PR, DCL-PARM para especificaciones de datos (D)
    + DCL-PROC para especificación de procedimientos (P)
    
    Ventajas

    La sintaxis del RPG-Free es similar a los lenguajes modernos por lo que es puede ser mas
    fácil de aprender, ya que resulta un poco mas familiar para los programadores y mas 
    beneficiosa.

#### Ejemplo de definición.

    Formato columna                                   Formato Free
    D name       S         10A                        DCL-S name char(10);

    Declaración con directivas del compilador.
    DCL-S Salario
      /IF DEFINED(large_vals)
          PACKED(13:3)
      /ELSE
          PAcKED(7:3)
      /ENDIF
      ;

#### Comandos basicos:

* EDTLIBL      -->     Editar listado de las bibliotecas
* ADDLIBLE   -->    Añadir biblioteca al listado de bibliotecas existentes, solo dura la sesión
* STRPDM      -->    Para Desarrollo de programas, trabajar con miembros, objetos, bibliotecas.
* STRSEU       -->    Editor nativo del AS400


#### AVANZADOS

* WRKACTJOB  -  Trabajar con trabajos activos, muestra el rendimiento de los trabajos básicamente un administrador de tareas.
* WRKOBJ - Trabajar con objetos, muestra información referente a los objetos.
* DSPPFM - Muestra miembro de archivo físico, los datos que contiene.
* WRKPF -   Emisión de estructura
* WRKF -     Trabajar con archivos, solo con archivos 
* STRSQL - SQL interactivo
* CHGPRTF - Cambia los atributos del archivo de impresora
* WRKMSG *SYSOPR - Visualizar mensajes
* CHGJOB - Cambiar trabajo
* CPYF - Copiar archivo
* CLRPFM - Limpiar tabla || archivo fisico


#### Referencias
---

[IBM developWorks](https://www.ibm.com/developerworks/ibmi/library/i-ibmi-rpg-support/index.html)