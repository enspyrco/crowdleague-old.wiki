The [MaterialApp](https://api.flutter.dev/flutter/material/MaterialApp-class.html) widget has a [theme](https://api.flutter.dev/flutter/material/MaterialApp/theme.html) member that takes a [ThemeData](https://api.flutter.dev/flutter/material/ThemeData-class.html) 

A ThemeData object
- Holds the color and typography values for a material design theme.
- Is used to configure a [Theme](https://api.flutter.dev/flutter/material/Theme-class.html) or [MaterialApp](https://api.flutter.dev/flutter/material/MaterialApp-class.html) widget.
The ThemeData class 
- Will provide the current theme, use [Theme.of](https://api.flutter.dev/flutter/material/Theme/of.html).

The most useful values to give are, in order (according to the [docs](https://api.flutter.dev/flutter/material/ThemeData-class.html)):
- The desired theme [brightness].
- The primary color palette (the [primarySwatch]), chosen from one of the swatches defined by the material design spec. This should be one of the maps from the [Colors] class that do not have "accent" in their name.
- The [accentColor], sometimes called the secondary color, and, if the accent color is specified, its brightness ([accentColorBrightness]), so that the right contrasting text color will be used over the accent color.

Relevant Classes 
- [Color class - dart:ui library - Dart API](https://api.flutter.dev/flutter/dart-ui/Color-class.html)
- [Colors class - material library - Dart API](https://api.flutter.dev/flutter/material/Colors-class.html)
- [ColorSwatch class - painting library - Dart API](https://api.flutter.dev/flutter/painting/ColorSwatch-class.html)
[ColorScheme class - material library - Dart API](https://api.flutter.dev/flutter/material/ColorScheme-class.html)

References 
- [Theme System Updates (PUBLICLY SHARED) - Google Docs](https://docs.google.com/document/d/1kzIOQN4QYfVsc5lMZgy_A-FWGXBAJBMySGqZqsJytcE/edit#heading=h.pub7jnop54q0)

Docs
- [Use themes to share colors and font styles - Flutter](https://flutter.dev/docs/cookbook/design/themes)

In order to store a theme in AppState, we defined a ThemeSet 

### Fonts 

[google_fonts | Flutter Package](https://pub.dev/packages/google_fonts)
- which areas of the app need different fonts? 