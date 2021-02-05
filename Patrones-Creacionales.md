> Estos patrones proporcionan mecanismos de creación de objetos que incrementan la flexibilidad y la reutilización del código existente.

> * Simple Factory
> * Factory Method
> * Abstract Factory
> * Builder
> * Prototype
> * Singleton

## Factory Method

### Propósito
Factory Method es un patrón de diseño creacional que proporciona una interfaz para crear objetos en una superclase, mientras permite a las subclases alterar el tipo de objetos que se crearán.

### Problema

> Añadir una nueva clase al programa no es tan sencillo si el resto del código ya está acoplado a clases existentes.

Imagina que estás creando una aplicación de gestión logística. La primera versión de tu aplicación sólo es capaz de manejar el transporte en camión, por lo que la mayor parte de tu código se encuentra dentro de la clase _Camión_.

Al cabo de un tiempo, tu aplicación se vuelve bastante popular. Cada día recibes decenas de peticiones de empresas de transporte marítimo para que incorpores la logística por mar a la aplicación.

Estupendo, ¿verdad? Pero, ¿qué pasa con el código? En este momento, la mayor parte de tu código está acoplado a la clase Camión. Para añadir barcos a la aplicación habría que hacer cambios en toda la base del código. Además, si más tarde decides añadir otro tipo de transporte a la aplicación, probablemente tendrás que volver a hacer todos estos cambios.

Al final acabarás con un código bastante sucio, plagado de condicionales que cambian el comportamiento de la aplicación dependiendo de la clase de los objetos de transporte.

### Solución

> Siempre y cuando todas las clases de producto implementen una interfaz común, podrás pasar sus objetos al código cliente sin descomponerlo.

El patrón Factory Method define un método que debe utilizarse para crear objetos, en lugar de una llamada directa al constructor (operador _new_). Las subclases pueden sobrescribir este método para cambiar las clases de los objetos que se crearán.

### Estructura

<img src="https://refactoring.guru/images/patterns/diagrams/factory-method/structure.png">

### Aplicabilidad 
* Utiliza el Factory Method cuando no conozcas de antemano las dependencias y los tipos exactos de los objetos con los que deba funcionar tu código.
* Utiliza el Factory Method cuando quieras ofrecer a los usuarios de tu biblioteca o framework, una forma de extender sus componentes internos.
* Utiliza el Factory Method cuando quieras ahorrar recursos del sistema mediante la reutilización de objetos existentes en lugar de reconstruirlos cada vez.

### Ventajas
* Evitas un acoplamiento fuerte entre el creador y los productos concretos.
* _Principio de responsabilidad única._ Puedes mover el código de creación de producto a un lugar del programa, haciendo que el código sea más fácil de mantener.
* _Principio de abierto/cerrado._ Puedes incorporar nuevos tipos de productos en el programa sin descomponer el código cliente existente.

### Desventajas
* Puede ser que el código se complique, ya que debes incorporar una multitud de nuevas subclases para implementar el patrón. La situación ideal sería introducir el patrón en una jerarquía existente de clases creadoras.

### [[Ejemplo: Factory Method DART-FLUTTERs]]






