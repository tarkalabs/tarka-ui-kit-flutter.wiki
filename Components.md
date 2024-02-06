### TUIAccordion

<img width="320" alt="TUIAccordion" src="https://drive.google.com/uc?export=view&id=1rJlyqF1_pTFpJ0B9qbUwVReCWOmixKVQ">

**Usage**

**Parameters**

- `subtitle`: (Required) The text which is displayed in the expanded state.
- `title`: (Required) Title of the Accordion.

**Example**

```dart
const TUIAccordion(
    title: "Is this an accordion row?",
    subtitle: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."
);

```

***

### TUIAnchor

<img width="320" alt="TUIAnchor" src="https://drive.google.com/uc?export=view&id=1568bWLte189SMDW0c-ihXEsfkNXocNpv">

**Usage**

**Parameters**
- `title`: (Required) Title of the TUIAnchor.
- `onPressed`: The callback when the anchor is tapped.

**Example**
```dart
TUIAnchor(
    title: "Link Text",
    onPressed: () {
        print("Anchor tapped");
    },
);
```
***

### TUIAppTopBar

<img width="320" alt="TUIAppTopBar" src="https://drive.google.com/uc?export=view&id=1qBGHyypHXYdH56A_uj0Tjow4KVg0OIfH">

**Usage**

**Parameters**
- `currentIndex`: (Required) Currently selected index.
- `items`: (Required) List of items List<TUIAppBarItem>.
- `showLabels`: (Required) Show or hide the label.
- `onTap`: Selection changed callback.

**Example**
```dart
Scaffold(
    bottomNavigationBar: TUIAppTopBar(
        items: [
          TUIAppBarItem(
              iconData: FluentIcons.bookmark_24_regular, label: "Saved"),
          TUIAppBarItem(
              iconData: FluentIcons.search_24_regular, label: "Discover"),
          TUIAppBarItem(iconData: FluentIcons.home_24_regular, label: "Home"),
          TUIAppBarItem(
              iconData: FluentIcons.person_24_regular, label: "Profile"),
          TUIAppBarItem(
              iconData: FluentIcons.settings_24_regular, label: "Settings"),
        ],
        currentIndex: selectedBottomNavBarItem,
        onTap: (value) => {
          setState(() {
            print("On tap, item selected: $value");
            selectedBottomNavBarItem = value;
          })
        },
    ),
    body: body: const Center(child: Text("hello")),
);
```
***

### TUIAttachmentUpload

<img width="320" alt="TUIAttachmentUpload" src="https://drive.google.com/uc?export=view&id=1Sr3Xp_v50_1mBb-63NL9_P8IMka8y2Ns">

**Usage**

**Parameters**
- `isIconUsed`: (Required) Show or hide the icon.
- `title`: (Required) Title of the attachment upload widget.
- `deleteTapped`: Callback when the delete is tapped.
- `description`: Description of the widget.
- `downloadTapped`: Callback when the download icon is tapped.
- `icon`: Icon to be used inside the widget.
- `image`: Image to be used inside the widget.

**Example**
```dart
TUIAttachmentUpload(
    title: "Title",
    isIconUsed: false,
    image: TUIImage(
        imageUrl: "https://images.unsplash.com/photo-1579353977828-2a4eab540b9a",
        height: TUIMediaThumbnailSize.large.height,
        width: TUIMediaThumbnailSize.large.width,
        fit: BoxFit.fill,
    ),
);
```

***

### TUIAvatar

<img width="320" alt="TUIAvatar" src="https://drive.google.com/uc?export=view&id=1ZhIecLt_LxGevYSW9GhWaWK_lxYCkkP2">

**Usage**

**Parameters**
- `avatarContent`: (Required) Avatar content. This can contain either the icon, image, or text.
- - `type` (Required)
- - - `image`
- - - `icon`
- - - `text`
- - `icon`
- - `image`
- - `text`
- `avatarSize`: (Required) Defines the size of the avatar.
- - `xxs`
- - `xs`
- - `s`
- - `m`
- - `l`
- - `xl`
- - `xxl`
- `isBadged`: (Required) Show or hide the badge.
- `backgroundColor`: Background Color of the widget, default value is `Color(0xff924F92)`.
- `foregroundColor`: Foreground color, default value is `Color(0xffFFFFFF)`.
- `textColor`: Text color of the Avatar text, default value is `Color(0xffFFF5FF)`.

**Example**

**Avatar with text**
```dart
TUIAvatar(
    avatarSize: TUIAvatarSize.xxl,
    avatarContent: TUIAvatarContent(
        text: "TUI",
        type: TUIAvatarContentType.text,
    ),
);
```

**Avatar with Icon and badge**

```dart
TUIAvatar(
    avatarSize: TUIAvatarSize.m,
    avatarContent: TUIAvatarContent(
        type: TUIAvatarContentType.icon,
        icon: Symbol.export.value,
    ),
    isBadged: true,
);
```

**Avatar with Image and badge**

```dart
TUIAvatar(
    avatarSize: TUIAvatarSize.xxl,
    backgroundColor: Colors.grey[200],
    avatarContent: TUIAvatarContent(
        type: TUIAvatarContentType.image,
        image: const TUIImage(imageUrl: "https://avatars.githubusercontent.com/u/8043494?v=4"),
    ),
    isBadged: true,
);
```

***

### TUIBadge
<img width="320" alt="TUIBadge" src="https://drive.google.com/uc?export=view&id=1tQaDH8onbMCJUMcAAez2E2GWEWdmd-3Z">

**Usage**

**Parameters**

- `badgeSize`: (Required) Defines the size of the badge.
- - `xs` 
- - `s` 
- - `l`
- `isNumbered`: (Required) Is the badge number.
- `content`: Text of the badge.

**Example**
```dart
TUIBadge(
    isNumbered: true,
    content: "1",
    badgeSize: TUIBadgeSize.xs,
);
```

***

### TUIBreadCrumb

<img width="320" alt="TUIBreadCrumb" src="https://drive.google.com/uc?export=view&id=1oL7xZxadccD1VVX3F3xBNT0KxOgObRVO">

**Usage**

**Parameters**
- `onTap`: (Required) Callback for tap.
- `titles`: (Required) Titles of the items.

**Example**

```dart
TUIBreadCrumb(
    titles: const [
        "one",
        "two",
        "three",
        "four",
        "five",
        "six",
        "seven",
        "eight",
        "nine",
        "ten"
    ],
    onTap: (index) {
        print("The tapped index is ${index}");
    },
);
```

***

### TUIButton

<img width="320" alt="TUIButton" src="https://drive.google.com/uc?export=view&id=1vuvL9qwWurHckjLK-igBd1kW_3LUqxMS">

**Usage**

**Parameters**
- `type`: (Required) Button type, possible values are
- - `primary`
- - `secondary`
- - `outlined`
- - `ghost`
- - `danger`
- `onPressed`: (Required) Callback for button pressed.
- `height`: Height of the icon.
- `iconData`: Icon of the button.
- `iconPosition`: Position of the icon, possible values are:
- - `left`
- - `right`
- `label`: Title of the button.
- `onLongPress`: Callback for long press of the button.
- `size`: Button size.
- - `xs`
- - `s`
- - `m`
- - `l`

**Example**

```dart
TUIButton(
    type: TUIButtonType.outlined,
    label: "Success",
    onPressed: () {
        print ("Button pressed");
    },
);
```

***

### TUICheckBox

<img width="320" alt="TUICheckBox" src="https://drive.google.com/uc?export=view&id=1jrzgxNEt6BRikdWJ62NO2ZgPbhtwin-r">

**Usage**

**Parameters**
- `enableMixedState`: Enable mixed state, default is `false`.
- `onChanged`: Callback for checkbox selection state.
- `state`: Checkbox state, default is `unchecked`.
- - `unchecked`
- - `mixed`
- - `checked`

**Example**

```dart
TUICheckBox(
    enableMixedState: true,
    onChanged: (state) {
        print("The tapped index is ${state}");
    },
);
```

***

### TUICheckBoxRow

<img width="320" alt="TUICheckBoxRow" src="https://drive.google.com/uc?export=view&id=1L_X56R7c-jBNovwJrp4EnJ0Hsz9RRZRs">

**Usage**

**Parameters**
- `title`: (Required) Title of the widget.
- `backgroundDark`: To show dark background, uses themes background color.
- `description`: Description of the widget.
- `enableMixedState`: Enables the mixed state.
- `onChanged`: Callback when checkbox selection is changed.
- `state`: State of the widget.
- - `unchecked`
- - `mixed`
- - `checked`

**Example**

```dart
TUICheckBoxRow(
    enableMixedState: true,
    title: "Title",
    description: "Description",
    state: TUICheckBoxRowState.checked,
    onChanged: (state) {
        print("The tapped index is $state");
    }
);
```

***

### TUIChip

<img width="320" alt="TUIChip" src="https://drive.google.com/uc?export=view&id=1MOvTWpGbtrHQXCAQwqfwKfa6NVCROZWt">

**Usage**

**Parameters**
- `title`: (Required) Title of the chip.
- `size`: Size of the chip, default size is `m`.
- - `m`
- - `l`
- `badgeValue`: String value of the badge.
- `highlighted`: Is the chip highlighted.
- `leftIcon`: Left icon for the widget.
- `leftIconImage`: Left image for the widget.
- `onRightIconTap`: Callback when the right icon is tapped.
- `rightIcon`: Right icon of the widget.

**Example**

```dart
TUIChip(
    leftIcon: Icons.abc_outlined,
    title: "Chip",
    size: TUIChipSize.m,
    rightIcon: Icons.access_alarm,
    onRightIconTap: () {
        print("Right Icon Tapped");
    },
    badgeValue: "4",
);
```

***

### TUIDivider

<img width="320" alt="TUIDivider" src="https://drive.google.com/uc?export=view&id=1e8M99OBW9EfBrOnbCP7adbOXnkKBep_1">

**Usage**

**Parameters**
- `type`: Type of TUIDivider, default is horizontal.
- - `horizontal`
- - `vertical`
- `color`: Color of the divider.
- `horizontalPadding`: Horizontal padding of the divider, default value is `none.
- - `none`
- - `s`
- - `m`
- - `l`
- - `xl`
- `verticalPadding`: Vertical padding of the divider.
- - `none`
- - `s`

**Example**

```dart
const TUIDivider(horizontalPadding: TUIDividerHorizontalPadding.s);
```

***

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

### TUIEmailField

<img width="320" alt="TUIEmailField" src="https://drive.google.com/uc?export=view&id=1WYS9_CjsYTNTaSI7Ab_hvc3ptxCD_jI1">

**Usage**

**Parameters**
- `emails`: (Required) List of emails.
- `label`: email type cc, bcc, or to.
- `onAdd`: Callback when add is tapped.
- `onRemove`: Callback when remove is tapped.

**Example**

```dart
TUIEmailField(
    emails: [],
    showSuffix: true,
    onAdd: () {
        print("Hello");
    },
);
```

***

### TUIEmailSubjectField

<img width="320" alt="TUIEmailSubjectField" src="https://drive.google.com/uc?export=view&id=1Zad-M7tLNratWrzwe5T69EONF96aIxDe">

**Usage**

**Parameters**
- `onTextChanged`: (Required) Callback for the text changes with the current string content.

**Example**

```dart
TUIEmailSubjectField(
    onTextChanged: (String text) {
        print("text changed: ${text}");
    },
);
```
***

### TUIFloatingActionButton

<img alt="TUIFloatingActionButton" src="https://drive.google.com/uc?export=view&id=1B_vt1jWgg6JNQC6xN9Kk3QkQYDiPALn1">

**Usage**

**Parameters**
- `iconData`: (Required) Icon for the floating action button.
- `size`: (Required) Size of the Floating action button.
- - `large`
- - `regular`
- - `small`
- `onPressed`: Callback when the floating action button is tapped.

**Example**

```dart
Scaffold(
    floatingActionButton: TUIFloatingActionButton(
    iconData: Symbol.map.value,
    onPressed: () {},
    ),
    body: const Center(child: Text("Example")),
);
```

***

### TUIIconButton

<img width="320" alt="TUIIconButton" src="https://drive.google.com/uc?export=view&id=1B9cOuI2CX8R7naPNakJOaC20FxXeDKXt">

**Usage**

**Parameters**
- `iconData`: (Required) Icon for the Button.
- `size`: (Required) `TUIIconButtonSize` is used to define the size of button.
- - `px20`
- - `px24`
- - `px32`
- - `px40`
- - `px48`
- `type`: (Required) `TUIIconButtonType` is used to define the type of button.
- - `primary`
- - `secondary`
- - `outlined`
- - `ghost`
- `onLongPress`: Called when the button is long-pressed.
- `onPressed`: Called when the button is tapped or otherwise activated.

**Example**
```dart
TUIIconButton(
    type: TUIIconButtonType.primary,
    size: TUIIconButtonSize.px20,
    onPressed: () {},
    iconData: Symbol.documentDownload.value
);
```
***

### TUIInputField

<img width="320" alt="TUIInputField" src="https://drive.google.com/uc?export=view&id=1EL6nZ_O-xJ5NqcIOnrOIV5IPscYQqZtH">

**Usage**

**Parameters**
- `enabled`: Defaults to `true`.
- `readOnly`: Defaults to `false`.
- `hintText`: Defaults to `null`.
- `labelText`: Defaults to `"label"`.
- `errorText`: Defaults to `null`.
- `prefixText`: Defaults to `null`.
- `suffixText`: Defaults to `null`.
- `textAlign`: Defaults to `TextAlign.start`.
- `textAlignVertical`: Defaults to `TextAlignVertical.center`.
- `textCapitalization`: Defaults to `TextCapitalization.none`.
- `textDirection`: Defaults to `TextDirection.ltr`.
- `maxLines`: Defaults to `1`.
- `minLines`: Defaults to `null`.
- `expands`: Defaults to `false`. 
- `maxLength`: Defaults to `null`. 
- `prefixIcon`: Defaults to `null`.
- `prefixIconColor`: Defaults to `Color(0xff1A1B1F)`. 
- `suffixIcon` Defaults to `null`.
- `suffixIconColor`: Defaults to `Color(0xff1A1B1F)`.
- `obscureText`: Defaults to `false`.
- `obscuringCharacter`: Defaults to `"*"`.
- `controller`: `TextEditingController` defaults to `null`.
- `keyboardType`: Defaults to `null`. 
- `textInputAction`: Defaults to `null`.
- `onChanged`: Callback for the text change event with the current string.
- `onEditingComplete`: Callback when the editing is completed.
- `onSubmitted`: Callback when the submit button is pressed.
- `onTap`: Callback when the widget is tapped.

**Example**

```dart
const TUIInputField(
    hintText: "Label",
    labelText: "Hello World",
    errorText: "Error message goes here.",
);
```

***

### TUIMediaThumbnail

<img width="320" alt="TUIMediaThumbnail" src="https://drive.google.com/uc?export=view&id=1PlsF76aoGA7S7iWCIKj3cLPAtRYm--Af">

**Usage**

**Parameters**
- `mediaType`: (Required) Media type photo, video, document, audio.
- - `photo`
- - `video`
- - `document`
- - `audio`
- `size`: (Required) Size of the media thumbnail. It can be large or regular.
- - `large`
- - `regular`
- `customThumbnailImage`: Image for the thumbnail.
- `isSelectable`: Is the media thumbnail selectable, default is `true`.
- `onPressed`: Callback when the thumbnail is tapped.

**Example**
```dart
TUIMediaThumbnail(
    size: TUIMediaThumbnailSize.large,
    mediaType: TUIMediaThumbnailType.video,
    onPressed: () {
        print("Video thumbnail tapped.");
    },
    customThumbnailImage: TUIImage(
        imageUrl:"https://images.unsplash.com/photo-1579353977828-2a4eab540b9a",
        height: TUIMediaThumbnailSize.large.height,
        width: TUIMediaThumbnailSize.large.width,
        fit: BoxFit.fill,
    ),
);
```

***

### TUIMenuItem

<img width="320" alt="TUIMenuItem" src="https://drive.google.com/uc?export=view&id=1WrXTly2TPp3JMRB49EvZXCvQ-K171P4A">

**Usage**

**Parameters**
- `item`: (Required)
- - `title`: (Required) Title of the menu item.
- - `style`: (Required) Menu item style - `none`, `onlyLeft`, `onlyRight` and `both`.
- - - `none`
- - - `onlyLeft`
- - - `onlyRight`
- - - `both`
- - `state`: Default is `unchecked`.
- - - `unchecked`
- - - `leftChecked`
- - - `rightChecked`
- - - `bothChecked`
- `backgroundDark`: Is the dark theme used, default value is `false`.
- `action`: Callback when the menu item is tapped.
- `onLeftTap`: Callback when the left icon is tapped.
- `onRightTap`: Callback when the right icon is tapped.

**Example**
```dart
TUIMenuItem(
    item: TUIMenuItemProperties(
        title: "Item",
        style: TUIMenuItemStyle.none,
    ),
    action: (state) {
        print("hello");
    },
);
```

***

### TUIMobileOverlayHeader

<img width="320" alt="TUIMobileOverlayHeader" src="https://drive.google.com/uc?export=view&id=1fBfs86iQ5DSw8JGJu_5TdxTLSYLS1jlb">

**Usage**

**Parameters**
- `style` (Required):
- - `style`: (Required)
- - - `handle`
- - - `onlyTitle`
- - - `left`
- - - `right`
- - `title`: Title of the overlay header.
- - `action`: Callback for the header tapped.
- - `icon`: Right icon for the header.

**Example**

```dart
TUIMobileOverlayHeader(
    style: TUIOverlayMobileStyle(
    style: TUIOverlayMobileStyleType.left,
        title: "Hello",
        action: () {
            print("hello tapped");
        },
    ),
);
```

***

### TUINavigationRow

<img width="320" alt="TUINavigationRow" src="https://drive.google.com/uc?export=view&id=1Dgy2pTfF0QVk7_Jbyt6t8z1HyTuba97w">

**Usage**

**Parameters**
- `title`: (Required) Title of the widget.
- `accessoryView`: Right side widget.
- `icon`: Left Icon for the widget.

**Example**
```dart
TUINavigationRow(
    title: "hello world, hello world, hello world, hello world, hello world, hello world, hello world, ",
    icon: FluentIcons.fluent_20_filled,
    accessoryView: Container(
        width: 80,
        height: 60,
        clipBehavior: Clip.hardEdge,
        decoration: BoxDecoration(
            color: Colors.yellow, 
            borderRadius: BorderRadius.circular(8.0), 
            ),
    ),
);
```

***

### TUIRadioButton

<img width="320" alt="TUIRadioButton" src="https://drive.google.com/uc?export=view&id=1REnkshe_qVtjkFl4C5Nm84LHprpTF8zH">

**Usage**
**Parameters**
- `onPressed`: Callback when the radio button is pressed.
- `isSelected`: Defines if the Radio Button is selected programatically or not, defaults to `false`.

**Example**
```dart
TUIRadioButton(
    onPressed: () {
        print("Anchor tapped");
    },
);
```

***

### TUIRangeSlider

<img width="320" alt="TUIRangeSlider" src="https://drive.google.com/uc?export=view&id=1LvvZpODuLw6LeabTLl1XJJtl23p9S2Tf">

**Usage**

**Parameters**
- `max`: (Required) Maximum value of the slider. 
- `min`: (Required) Minimum value of the slider.
- `values`: (Required) Contains the range of the Slider type `RangeValues`.
- `onChanged`: Callback when the value of the slider changes.
- `onChangeEnd`: Callback that is called when a value change is complete.
- `onChangeStart`: Callback that is called when a value change begins.

**Example**
```dart
TUIRangeSlider(
    values: rangeSliderValue,
    onChanged: (value) {
        updateRangeSliderValue(value);
    },
    onChangeStart: (value) => {print("Range change Started $value")},
    onChangeEnd: (value) => {print("Range change Ended $value")},
    max: 1,
    min: 0,
);
```

***

### TUISnackBar

<img width="320" alt="TUISnackBar" src="https://drive.google.com/uc?export=view&id=17-NSOY-EjU1FELKseC5Y9lhfCHd31u1_">

**Usage**
**Parameters**
- `type`: Type of the snack bar, possible types: `success`, `information`, `warning`, and `error`. 
- `message`: String content of the snack bar.
- `action`: 
- - `label`
- - `onActionPressed`
- `duration`: Callback that is called when a value change begins.
- `onVisible`: Callback when the snack bar is visible.

**Example**
```dart
TUISnackBar(
    context: context,
    type: TUISnackBarType.error,
    message: "This is an error Snackbar with action",
    action: TUISnackBarAction(
    label: "Retry",
    onActionPressed: () {
         print("Snackbar Retry onPressed");
    }),
);
```

***

### TUISlider

<img width="320" alt="TUISlider" src="https://drive.google.com/uc?export=view&id=1TfmaW9FtRsyTrMBTse3jwbtOVbrM6Xfz">

**Usage**

**Parameters**
- `max`: (Required) Maximum value of the slider. 
- `min`: (Required) Minimum value of the slider.
- `value`: (Required) Current value of the slider.
- `onChanged`: Callback when the value changes.
- `onChangeStart`: Callback when the value change begins.
- `onChangeEnd`: Callback when the value change ends.

**Example**
```dart
TUISlider(
    value: sliderValue,
    onChanged: (value) {
        updateSliderValue(value);
    },
    max: 1,
    min: 0,
);
```

***

### TUISuccessCheckMark

<img width="320" alt="TUISuccessCheckMark" src="https://drive.google.com/uc?export=view&id=1i2XqZLqE8jPBtEUI4aEBIqzARGmPOMoL">

**Usage**

**Example**
```dart
const TUISuccessCheckMark(),
```

***

### TUISwitch

**Usage**

**Parameters**
- `value`: (Required) Value of the switch.
- `onChanged`: Callback when the switch state is changed.

**Example**
```dart
TUISwitch(
    value: _enable,
    onChanged: (bool val) {
        setState(() {
            _enable = val;
        });
    },
);
```

***

### TUITag

<img width="320" alt="TUITag" src="https://drive.google.com/uc?export=view&id=1_AiovjoDFde_NO0-SA6j2etqLNhyitwo">

**Usage**

**Parameters**
- `tagIconType`: (Required) TUITagIconType is used to define the position of the icon in the tag.
- - `none`
- - `left`
- - `right`
- `tagSize`: (Required) IconSize, leftPadding, rightPadding, space between icon and text, tag height, text style, and vertical padding are computed based on tag size.
- `tagText`: (Required) Content of the tag.
- `tagContrast`: The text color and icon color are computed based on contrast, default value is `TUITagContrast.low`.
- - `low`
- - `high`

**Example**

```dart
TUITag(
    tagSize: TUITagSize.s,
    tagText: "Label",
    tagIconType: TUITagIconType.none,
);
```
***