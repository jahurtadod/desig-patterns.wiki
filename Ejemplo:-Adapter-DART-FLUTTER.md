Imagina que estás creando una aplicación que necesita hacer uso de una biblioteca de formas más antigua para representar formas en la pantalla. En esta biblioteca, los rectángulos se definen especificando su posición 2D, junto con un ancho y alto. En su aplicación, sería más conveniente poder crear rectángulos a partir de cuatro coordenadas. Puede usar el patrón Adaptador para crear una envoltura alrededor de la clase rectangular de la biblioteca anterior. El adaptador tomará los argumentos preferidos de su aplicación y los adaptará automáticamente para su uso con la antigua clase rectangular.

Veamos cómo se hace:

```dart
class OldRectangle {
  final int x;
  final int y;
  final int width;
  final int height;

  const OldRectangle(this.x, this.y, this.width, this.height);

  void render() {
    print("Rendering OldRectangle...");
  }
}

// La clase Rect es el adaptador, que envuelve una instancia privada de OldRectangle
// Rect adaptará la entrada a las necesidades de OldRectangle
class Rect {
  OldRectangle _oldRect;

  Rect(int left, int top, int right, int bottom) {
    _oldRect = OldRectangle(left, top, right - left, bottom - top);
  }

  // Cuando el cliente llama al método de la clase Rect
  // La llamada se redirige de forma invisible a la de OldRectangle
  void render() => _oldRect.render();
}
```

Cabe señalar que el patrón Adaptador a menudo se implementa con una interfaz explícita para el contenedor. Pero Dart no admite interfaces explícitas, ya que cada clase exporta implícitamente una interfaz. Puede crear una clase abstracta para hacer un trabajo similar.

```dart
// Ejemplo para el uso de una clase abstracta
abstract class IPostsAPI {
  List<Post> getPosts();
}
```
