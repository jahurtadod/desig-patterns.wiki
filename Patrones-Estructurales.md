> Estos patrones explican cómo ensamblar objetos y clases en estructuras más grandes, mientras se mantiene la flexibilidad y eficiencia de la estructura.

> * Decorator
> * Bridge
> * Facade
> * Flyweight
> * Composite
> * Proxy
> * Adapter

## Adapter

### Propósito
Adapter es un patrón de diseño estructural que permite la colaboración entre objetos con interfaces incompatibles.

### Problema
Imagina que estás creando una aplicación de monitoreo del mercado de valores. La aplicación descarga la información de bolsa desde varias fuentes en formato XML para presentarla al usuario con bonitos gráficos y diagramas.

En cierto momento, decides mejorar la aplicación integrando una inteligente biblioteca de análisis de una tercera persona. Pero hay una trampa: la biblioteca de análisis solo funciona con datos en formato JSON.

Podrías cambiar la biblioteca para que funcione con XML. Sin embargo, esto podría descomponer parte del código existente que depende de la biblioteca. Y, lo que es peor, podrías no tener siquiera acceso al código fuente de la biblioteca, lo que hace imposible esta solución.

### Solución
El patrón Adapter crea un intermediario entre dos interfaces de clase incompatibles, lo que permite que una funcione con la otra. Esto funciona de manera muy similar a los adaptadores físicos en el mundo real, como los que se conectan a un cable de alimentación para permitir que un dispositivo obtenga energía de una toma de corriente externa, o los que le permiten leer datos de un tipo de tarjeta de memoria en una unidad hecha para otro tipo o tamaño. La clase intermedia actúa como un puente entre su código de cliente y otra clase. También puede pensar en la clase de adaptador como un envoltorio alrededor de un objeto de otra clase.

### Estructura

<img src="https://refactoring.guru/images/patterns/diagrams/adapter/structure-object-adapter.png">

> Esta implementación utiliza la herencia, porque la clase adaptadora hereda interfaces de ambos objetos al mismo tiempo. Ten en cuenta que esta opción sólo puede implementarse en lenguajes de programación que soporten la herencia múltiple, como C++.

<img src="https://refactoring.guru/images/patterns/diagrams/adapter/structure-class-adapter.png">

### Aplicabilidad
* Utiliza la clase adaptadora cuando quieras usar una clase existente, pero cuya interfaz no sea compatible con el resto del código.
* Utiliza el patrón cuando quieras reutilizar varias subclases existentes que carezcan de alguna funcionalidad común que no pueda añadirse a la superclase.

### Ventajas
* _Principio de responsabilidad única._ Puedes separar la interfaz o el código de conversión de datos de la lógica de negocio primaria del programa.
* _Principio de abierto/cerrado._ Puedes introducir nuevos tipos de adaptadores al programa sin descomponer el código cliente existente, siempre y cuando trabajen con los adaptadores a través de la interfaz con el cliente.

### Desventajas
* La complejidad general del código aumenta, ya que debes introducir un grupo de nuevas interfaces y clases. En ocasiones resulta más sencillo cambiar la clase de servicio de modo que coincida con el resto de tu código.

### [[Ejemplo: Adapter DART-FLUTTER]]

## Composite

### Propósito
Composite es un patrón de diseño estructural que te permite componer objetos en estructuras de árbol y trabajar con esas estructuras como si fueran objetos individuales.

### Problema
> El uso del patrón Composite sólo tiene sentido cuando el modelo central de tu aplicación puede representarse en forma de árbol.

Digamos que decides crear un sistema de pedidos. Los pedidos pueden contener productos sencillos sin envolver, así como cajas llenas de productos... y otras cajas. ¿Cómo determinarás el precio total de ese pedido?

Puedes intentar la solución directa: desenvolver todas las cajas, repasar todos los productos y calcular el total. Esto sería viable en el mundo real; pero en un programa no es tan fácil como ejecutar un bucle. Tienes que conocer de antemano las clases de _Productos_ y _Cajas_ a iterar, el nivel de anidación de las cajas y otros detalles desagradables. Todo esto provoca que la solución directa sea demasiado complicada, o incluso imposible.

### Solución
La gran característica del Composite es la capacidad para ejecutar métodos de forma recursiva por toda la estructura de árbol y recapitular los resultados.

### Estructura

<img src="https://refactoring.guru/images/patterns/diagrams/composite/structure-es.png">

### Aplicabilidad 
* Utiliza el patrón Composite cuando tengas que implementar una estructura de objetos con forma de árbol.
* Utiliza el patrón cuando quieras que el código cliente trate elementos simples y complejos de la misma forma.

### Ventajas
* Puedes trabajar con estructuras de árbol complejas con mayor comodidad: utiliza el polimorfismo y la recursión en tu favor.
*_ Principio de abierto/cerrado._ Puedes introducir nuevos tipos de elemento en la aplicación sin descomponer el código existente, que ahora funciona con el árbol de objetos.

### Desventajas
* Puede resultar difícil proporcionar una interfaz común para clases cuya funcionalidad difiere demasiado. En algunos casos, tendrás que generalizar en exceso la interfaz componente, provocando que sea más difícil de comprender.

### [[Ejemplo: Composite DART-FLUTTER]]

