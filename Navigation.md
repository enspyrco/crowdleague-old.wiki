
### Relevant Classes 

- [Navigator class - widgets library - Dart API](https://api.flutter.dev/flutter/widgets/Navigator-class.html)
- [NavigatorState class - widgets library - Dart API](https://api.flutter.dev/flutter/widgets/NavigatorState-class.html)
- [Route class - widgets library - Dart API](https://api.flutter.dev/flutter/widgets/Route-class.html)
- [Overlay class - widgets library - Dart API](https://api.flutter.dev/flutter/widgets/Overlay-class.html) 

### Navigation without a BuildContext 

We can navigate from within a service by creating a GlobalKey<NavigatorState> in `main.dart` that is passed to both the NavigationService and the CrowdLeagueApp widget (where the MaterialApp widget uses it for the `navigatorKey` property).

- [Navigate without context in Flutter with a Navigation Service](https://medium.com/flutter-community/navigate-without-context-in-flutter-with-a-navigation-service-e6d76e880c1c)
- [Flutter Redux Navigator GlobalKey.currentState returns null - Stack Overflow](https://stackoverflow.com/questions/50303441/flutter-redux-navigator-globalkey-currentstate-returns-null)

