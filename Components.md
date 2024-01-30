### TUIDraggableCard

<img width="395" alt="TUIDraggableCard" src="https://github.com/tarkalabs/tarka-ui-kit-flutter/assets/17860233/5b6d25d3-49f7-4c83-8ba2-bdcd582b34ee">


#### Usage

**Parameters**

- `backgroundDark`: To show dark background, uses themes background color.
- `child`: Widget to be displayed inside `TUIDraggableCard`.

##### Examples

- Without Dark Background
```dart
TUIDraggableCard(
  child: Text("Hello"),
),
```

- With Dark Background
```dart
TUIDraggableCard(
  backgroundDark: true,
  child: Text("Hello"),
),
```

**Full Example**

```dart
import 'package:flutter/material.dart';
import 'package:tarka_ui/components/draggable_card/draggable_card.dart';

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: ListView(
          children: [
            TUIDraggableCard(
              child: Text("Hello"),
            ),
            TUIDraggableCard(
              backgroundDark: true,
              child: Text("Hello"),
            ),
          ],
        ),
      ),
    );
  }
}
```