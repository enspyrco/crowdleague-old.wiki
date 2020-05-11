The [MaterialApp](https://api.flutter.dev/flutter/material/MaterialApp-class.html) widget has a [theme](https://api.flutter.dev/flutter/material/MaterialApp/theme.html) member that takes a [ThemeData](https://api.flutter.dev/flutter/material/ThemeData-class.html) 

A ThemeData object
- Holds the color and typography values for a material design theme.
- Is used to configure a [Theme](https://api.flutter.dev/flutter/material/Theme-class.html) or [MaterialApp](https://api.flutter.dev/flutter/material/MaterialApp-class.html) widget.
The ThemeData class 
- Will provide the current theme, use [Theme.of](https://api.flutter.dev/flutter/material/Theme/of.html).

Docs
- [Use themes to share colors and font styles - Flutter](https://flutter.dev/docs/cookbook/design/themes)

In order to store a theme in AppState 
Define a ThemeSet for

 greyscale
 default theme (crowdleague red, ... etc.)
 makes notes on how the app allows different themes
Choose font(s)

 review google_fonts | Flutter Package
 determine the various different areas where different fonts may be desirable
 select one font for now
 add to the themes wiki page notes on the different areas of the app that may warrant different fonts