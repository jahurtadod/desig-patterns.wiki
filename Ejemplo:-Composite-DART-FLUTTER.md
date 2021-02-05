Para demostrar el patrón de diseño compuesto con Dart , veremos un modelo de datos que admite elementos y contenedores genéricos, como una aplicación de envío de paquetes. Los artículos tendrán propiedades por su valor monetario y su peso, y los contenedores también admitirán esos atributos. Cualquier contenedor puede contener tanto artículos como otros contenedores:

```dart
// Un artículo es una clase simple e inmutable que almacena price y weight.
class Item {
  final double price;
  final double weight;

  const Item(this.price, this.weight);
}
// La clase Container implementa la interfaz implícita exportada por Item
// 
class Container implements Item {
  final List<Item> items = [];

  void addItem(Item item) => items.add(item);

  // Se utiliza el metodo fold de la clase List para devolver el precio total y el 
  // peso de todos los artículos dentro del contenedor
  double get price =>
      items.fold(0, (double sum, Item item) => sum + item.price);

  double get weight =>
      items.fold(0, (double sum, Item item) => sum + item.weight);
}
```

Como Container implementa la interfaz Item, se puede tratar como un Item y se puede incluir en una _List<Item>_ colección:

```dart
// Aquí, creamos un contenedor y le agregamos tres elementos.
final container1 = Container()
  ..addItem(Item(5.95, 1.5))
  ..addItem(Item(9.99, 2))
  ..addItem(Item(25, 2.3));

// A continuación, creamos otro contenedor con un solo elemento dentro.
final container2 = Container()
  ..addItem(Item(16.5, 9));

// Luego agregamos el segundo contenedor al primero
container1.addItem(container2);

print("Price: ${container1.price}");
print("Weight: ${container1.weight}");
```