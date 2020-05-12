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
- [ColorScheme class - material library - Dart API](https://api.flutter.dev/flutter/material/ColorScheme-class.html)

### References 
- [Theme System Updates (PUBLICLY SHARED) - Google Docs](https://docs.google.com/document/d/1kzIOQN4QYfVsc5lMZgy_A-FWGXBAJBMySGqZqsJytcE/edit#heading=h.pub7jnop54q0)
- [Building beautiful, flexible user interfaces with Flutter, Material Theming, and official Material Components (MDC)](https://medium.com/flutter/building-beautiful-flexible-user-interfaces-with-flutter-material-theming-and-official-material-13ae9279ef19)

#### Material Design 
- [Develop for Flutter - Material Design](https://material.io/develop/flutter/)
  - FEBRUARY 20, 2020: Transition patterns
  - [Code and documentation for implementing the most common Material transitions](https://pub.dev/packages/animations)
  - DECEMBER 11, 2019: Flutter - Google Fonts package
  - [An easy way to use hundreds of free, open-source fonts in your Flutter apps](https://pub.dev/packages/google_fonts)
  - DECEMBER 11, 2019: Flutter - Example apps
  - [Open-source code and documentation for four fully built sample applications](https://flutter.github.io/samples/#)
- [Implementing your theme - Material Design](https://material.io/design/material-theming/implementing-your-theme.html#color)
- [The color system - Material Design](https://material.io/design/color/the-color-system.html#color-theme-creation)


#### Flutter 
- [Code beautiful UI with Flutter and Material Design (Google I/O '18) - YouTube](https://www.youtube.com/watch?time_continue=8&v=hA0hrpR-o8U&feature=emb_title)
- Codelabs 
  - MDC 101 Flutter: Material Components Basics
  - Learn the basics of using Material Components by building a simple app with core components.
  - MDC 102 Flutter: Material Structure and Layout
  - Learn how to use Material for structure and layout in Flutter, adding navigation, structure, and data.
  - MDC 103 Flutter: Material Theming with Color, Shape, Elevation, and Type
  - Use Material Components for Flutter to differentiate your product, and express your brand through design.
  - MDC 104 Flutter: Material Advanced Components
  - Improve your design and learn to use our advanced component backdrop menu.

### Docs
- [Use themes to share colors and font styles - Flutter](https://flutter.dev/docs/cookbook/design/themes)

In order to store a theme in AppState, we defined a ThemeSet 

### Fonts 

[google_fonts | Flutter Package](https://pub.dev/packages/google_fonts)
- which areas of the app need different fonts? 