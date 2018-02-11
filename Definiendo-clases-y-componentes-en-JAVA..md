Definir clases en java permite llevar la realidad a código, lo cual es fundamental para poder esquematizar alguna necesidad de una corporación u otra entidad, en el siguiente capitulo se detallan las principales estructuras y definiciones de las llamadas clases, las cuales son una representación de la realidad con la intención de ser usados en un futuro para la construcción de un objeto, por lo cual las principales estructuras son:

   * Estructura y componentes de una clase en JAVA
   * Comprendiendo los ejecutables en JAVA
   * Comprendiendo los paquetes en JAVA
   * importando paquetes JAVA a tu código.
## Definiendo la estructura de una clase en JAVA

En el siguiente esquema se aprecia como la __persona__ (Objeto) es abstraída a una __clase persona__ la cual reside dentro del archivo __Persona.java__ el cual a su vez sera el archivo encargado de ingresar al __compilador__ (javac) para que este pueda ejecutar su contenido y emitir un resultado el cual sera conocido como __Persona.class__ el cual contiene lo necesario para la maquina virtual de JAVA __(JVM)__ lo tome y ejecute su contenido.

_el archivo Persona.class es ilegible para un humano._    

![](https://preview.ibb.co/bRFDD7/primer_ejemplo_de_clase.png)

## Componentes de una clase en JAVA

Los Componentes son una parte esencial a la hora de crear una clase, el orden es un factor muy importante y es por eso que continuación se detalla en el siguiente esquema el orden de estos componentes para una correcta compilación:

    `1-  packages <-- definición de ubicación de fichero (Orden estricto)
     2-  imports  <-- declaración de clases a usar en nuestro código (Orden estricto)
     2.a Comments <-- comentarios buena practica es comentar tu código!
     3-  class{    <-- Sección declarativa de la clase`
          
          4-   Variables       <-- declaraciones de variables (Orden dinámico)
          2.b  Comments        <-- comentarios de igual forma opcionales.
          5-   Constructores   <-- por defecto toda clase contiene un constructor sin parámetros.
          6-   Methods         <-- métodos de la clase, orden dinámico el cual influye en resultados.
          7-   Clases anidadas <-- Clases que pertenecen a otra clase, pero no entran en el examen.
          8-   Interfaces ani. <-- Interfaces anidadas, tampoco entran en el examen actual.
          9-   Enum            <-- Componente de la cual se obtienen valores finales, no entra en examen.
          
          }