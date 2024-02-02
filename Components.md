### TUIDraggableCard

<img width="395" alt="TUIDraggableCard" src="https://github.com/tarkalabs/tarka-ui-kit-flutter/assets/17860233/5b6d25d3-49f7-4c83-8ba2-bdcd582b34ee">


**Usage**

**Parameters**

- `backgroundDark`: To show dark background, uses themes background color.
- `child`: Widget to be displayed inside `TUIDraggableCard`.

**Examples**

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

***

### TUIAccordion

**Usage**
**Parameters**

- `title`: Title of the Accordion.
- `subtitle`: The text which is displayed in the expanded state.

**Example**

```dart
const TUIAccordion(
                title: "Is this an accordion row?",
                subtitle: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.",
),

```

***

### TUIAnchor

**Usage**

***

### TUIAppTopBar

**Usage**

***

### TUIAttachmentUpload

**Usage**

***

### TUIAvatar

**Usage**

***

### TUIBadge

**Usage**

***

### TUIBreadCrumb

**Usage**

***

### TUIButton

**Usage**

***

### TUICheckBox

**Usage**

***

### TUICheckBoxRow

**Usage**

***

### TUIChip

**Usage**

***

### TUIDivider

**Usage**

***

### TUIDraggableCard

**Usage**

***

### TUIEmailField

**Usage**

***

### TUIEmailSubjectField

**Usage**

***

### TUIFloatingActionButton

**Usage**

***

### TUIIconButton

**Usage**

***

### TUIInputField

**Usage**

***

### TUIMediaThumbnail

**Usage**

***

### TUIMenuItem

**Usage**

***

### TUIMobileOverlayFooter

**Usage**

***

### TUINavigationRow

**Usage**

***

### TUIRadioButton

**Usage**

***

### TUIRangeSlider

**Usage**

***

### TUISnackBar

**Usage**

***

### TUISlider

**Usage**

***

### TUISuccessCheckMark

**Usage**

***

### TUISwitch

**Usage**

***

### TUITag

**Usage**

***

