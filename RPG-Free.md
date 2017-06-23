### Contenido
---

 * [Introducción](#introducción)
 * []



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

#### Referencias
---

[IBM developWorks](https://www.ibm.com/developerworks/ibmi/library/i-ibmi-rpg-support/index.html)