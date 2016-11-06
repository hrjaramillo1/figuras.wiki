## ¿Qué es?
El patrón de diseño Adapter establece una capa intermedia que permita comunicarse a dos clases que de otro modo no podrían hacerlo, realizando una adaptación de la interfaz de la clase que proporciona el servicio a la que la solicita.

## Aplicabilidad 

* Quieras utilizar una clase ya existente, pero cuya interfaz no coincide con la que necesitas.
* Quieras crear una clase reutilizable que coopere con otras no relacionadas, es decir, con clases que puedan no tener una interfaz compatible.
* (sólo object adapter) Necesites usar varias subclases existentes, pero no sea práctico adaptar sus interfaces. Un object adapter puede adaptar la interfaz de la clase padre.

## Estructura - Object adapter

![](https://github.com/hrjaramillo1/figuras/blob/master/patronAdapterObjetos.png)

## Estructura – class adapter

![](https://github.com/hrjaramillo1/figuras/blob/master/patronAdapterClases.png)

* Target (Shape): define la interfaz específica de dominio que el cliente usa 
* Client (DrawingEditor): colabora con los objetos que implementan la interfaz definida por el target 
* Adaptee (TextView): define una interfaz existente que necesita adaptarse
* Adapter (TextShape): adapta la interfaz del objeto adaptado a la definida por el target

### Versión de objetos

* Permite que un único adaptador funcione no sólo como objeto de la clase adaptada, sino de cualquiera de sus subclases.
* No es del tipo del objeto adaptado.
* Dificulta sobreescribir el comportamiento del adaptee

### Versión de clases

* Adaptar una clase concreta a una interfaz.
* Permite que el adaptador redefina el comportamiento de la clase adaptada.
* El adapter hereda el comportamiento del adaptee, y puede sobreescribirlo
* No sirve para adaptar una clase y todas sus subclases
* Introduce un único objeto, no hace falta un nivel de indirección para obtener el adaptee

## Consecuencias

* El cliente y las clases Adaptee permanecen independientes unas de las otras.
* Puede hacer que un programa sea menos entendible.
* Permite que un único Adapter trabaje con muchos Adaptees, es decir, el Adapter por sí mismo y las subclases (si es que la tiene). El Adapter también puede agregar funcionalidad a todos los Adaptees de una sola vez.

## Bibliografía

http://arantxa.ii.uam.es/~eguerra/docencia/0708/02%20Adapter.pdf 

http://arantxa.ii.uam.es/~eguerra/docencia/0809/03%20Adapter.pdf 

http://java-white-box.blogspot.com/2014/10/patrones-de-diseno-patron-adapter.html 

http://rootear.com/desarrollo/patron-adapter 

http://informaticapc.com/patrones-de-diseno/adapter.php 

http://migranitodejava.blogspot.com.es/2011/06/adapter.html 

http://www.genbetadev.com/metodologias-de-programacion/patrones-de-diseno-adapter 

http://codejavu.blogspot.com/2013/08/ejemplo-patron-adapter.html 

https://es.wikipedia.org/wiki/Adapter_(patr%C3%B3n_de_dise%C3%B1o) 

