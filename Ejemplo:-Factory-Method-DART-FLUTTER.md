Un uso obvio para el patrón Factory Method en una aplicación Flutter sería generar elementos de interfaz de usuario con estilo nativo para diferentes plataformas. Para este ejemplo, crearemos una fábrica de botones compatible con la plataforma que devolverá botones para Android o iOS:

```dart
// Primero importamos las bibliotecas Flutter apropiadas.
import 'package:flutter/material.dart';
import 'package:flutter/cupertino.dart';

// Crear una clase abstracta para albergar el método fábrica.
abstract class PlatformButton {
  // El constructor devolverá una instancia de una clase que implementa PlatformButton
  factory PlatformButton(TargetPlatform platform) {
    switch (platform) {
      case TargetPlatform.android: return AndroidButton();
      case TargetPlatform.iOS: return IosButton();
      default: return null;
    }
  }
  
  // Toma los parámetros requeridos por los widgets de botones específicos de la plataforma
  Widget build({
    @required BuildContext context,
    @required Widget child,
    @required VoidCallback onPressed
  });
}
```

Implementaciones para AndroidButton e IosButton:

```dart
// AndroidButton e IosButton implementan la interfaz establecida por PlatformButton
class AndroidButton implements PlatformButton {
  @override
  // Devuelve un widget de botón diseñado de acuerdo con esas respectivas plataformas
  Widget build({
    @required BuildContext context,
    @required Widget child,
    @required VoidCallback onPressed
  }) {
    return FlatButton(
      child: child,
      onPressed: onPressed,
    );
  }
}

class IosButton implements PlatformButton {
  @override
  Widget build({
    @required BuildContext context,
    @required Widget child,
    @required VoidCallback onPressed
  }) {
    return CupertinoButton(
      child: child,
      onPressed: onPressed,
    );
  }
}
```

En algún lugar de la aplicación, se puede crear una fábrica PlatformButton de la siguiente manera:

```dart
PlatformButton(TargetPlatform.android)
```
O más probablemente, la plataforma se identificaría dinámicamente usando un tema de Flutter:

```dart
PlatformButton(Theme.of(context).platform)
```

Para construir un botón, necesitará llamar al _build()_ método:
```dart
PlatformButton(Theme.of(context).platform).build(
  context: context,
  child: Text('My Button'),
  onPressed: () => print('Button pressed!'),
)
```