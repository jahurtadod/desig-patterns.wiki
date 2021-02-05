> Para este ejemplo vamos a partir del ejemplo usado en Factory Method y agregaremos la misma compatibilidad para los interruptores:

```dart
import 'package:flutter/material.dart';
import 'package:flutter/cupertino.dart';

abstract class PlatformSwitch {
  factory PlatformSwitch(TargetPlatform platform) {
    switch (platform) {
      case TargetPlatform.android: return AndroidSwitch();
      case TargetPlatform.iOS: return IosSwitch();
      default: return null;
    }
  }

  Widget build({
    @required BuildContext context,
    @required value,
    @required ValueChanged<bool> onChanged
  });
}
```
A continuación, necesitamos clases para los dos interruptores diferentes que admitiremos.

```dart
class AndroidSwitch implements PlatformSwitch {
  @override
  Widget build({
    @required BuildContext context,
    @required value,
    @required ValueChanged<bool> onChanged
  }) {

    PlatformButton(Theme.of(context).platform);
    return Switch(
      value: value,
      onChanged: onChanged,
    );
  }
}

class IosSwitch implements PlatformSwitch {
  @override
  Widget build({
    @required BuildContext context,
    @required value,
    @required ValueChanged<bool> onChanged
  }) {
    return CupertinoSwitch(
      value: value,
      onChanged: onChanged,
    );
  }
}
```

Ahora que tenemos fábricas para dos controles de UI en su lugar (botones e interruptores), podemos construir una clase de fábrica abstracta para manejar la creación de la versión correcta de cada widget desde una fábrica de widgets central:

```dart
// WidgetFactory puede determinar la plataforma usando BuildContext, por lo que el código del cliente ni 
// siquiera tiene que proporcionarlo como un parámetro separado
class WidgetFactory {
  // Usa la clase de fábrica de botones, PlatformButton, para crear un botón de Android o iOS
  static Widget buildButton({
    @required BuildContext context,
    @required Widget child,
    @required VoidCallback onPressed
  }) {
    return PlatformButton(Theme.of(context).platform).build(
      context: context,
      child: child,
      onPressed: onPressed,
    );
  }

  static Widget buildSwitch({
    @required BuildContext context,
    @required value,
    @required ValueChanged<bool> onChanged
  }) {
    return PlatformSwitch(Theme.of(context).platform).build(
      context: context,
      value: value,
      onChanged: onChanged,
    );
  }
}
```

Para usar WidgetFactory, simplemente llame a uno de los métodos de compilación:
```dart
WidgetFactory.buildSwitch(
  context: context,
  value: myValue,
  onChanged: (bool value) => print(value),
)
```
