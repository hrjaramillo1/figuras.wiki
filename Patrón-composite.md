## ¿Qué es?

El patrón estructural Composite permite componer objetos en estructuras arbóreas para representar jerarquías de todo-parte, de modo que los clientes puedan tratar a los objetos individuales y a los compuestos de manera uniforme.

## Estructura 

![](https://github.com/hrjaramillo1/figuras/blob/master/patronComposite.png)

### * Component (Grafico):

* define la interfaz común para los objetos de la composición
* define la interfaz para acceder y gestionar los hijos
* puede definir un comportamiento por defecto común a las subclases
* (opcional) define la interfaz para acceder al padre de un componente en la estructura recursiva, y la implementa si es apropiado

### * Leaf (Linea, Rectangulo, Texto):

* representa los objetos hoja (sin hijos) de la composición
* define comportamiento para los objetos primitivos

### * Composite (Dibujo):

* define comportamiento para los componentes que tienen hijos
* almacena componentes hijo
* implementa las operaciones de Component para la gestión de hijos

### * Client:

* manipula los objetos de la composición a través de la interfaz Component

## Aplicaciones

* Representar jerarquías de parte-todo.
* Que los clientes traten por igual los objetos individuales y los compuestos.

## Ventajas

* Permite jerarquías de objetos tan complejas como se quiera. Allá donde el cliente espere un objeto primitivo, podrá recibir un compuesto y no se dará cuenta
* Simplifica el cliente. Al eliminar el código para distinguir entre unos y otros
* Se pueden añadir nuevos componentes fácilmente.

## Desventajas

* Podría hacer el diseño demasiado general, especialmente cuando queremos restringir los componentes que pueden formar parte de un compuesto determinado.

## Consecuencias

* Define jerarquías de clases hechas de objetos primitivos y compuestos. Si el código cliente espera un objeto simple, puede recibir también uno compuesto
* Simplifica el cliente. Objetos simples y compuestos se tratan homogéneamente
* Hace más fácil la inserción de nuevos hijos.
* Puede hacer el diseño demasiado general. Es complicado restringir el tipo de componentes de un composite.
* Si la operación es compleja, puede ensuciar mucho el código y hacerlo ilegible.

## Bibliografía 

http://informaticapc.com/patrones-de-diseno/composite.php 

http://arantxa.ii.uam.es/~eguerra/docencia/0809/05%20Composite.pdf 

http://www.seas.es/blog/informatica/patrones-de-diseno-en-java-patron-composite/ 

http://rootear.com/desarrollo/patron-composite 

http://migranitodejava.blogspot.com.es/2011/06/composite.html 

http://java-white-box.blogspot.com/2014/10/patrones-de-diseno-composite.html
