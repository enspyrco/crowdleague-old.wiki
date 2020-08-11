
[Navigation < Flutter < TechStack - Google Docs](https://docs.google.com/document/d/1WLRqCLXnHlJ7g1VB6Yd53NSZUR3GPJDfFg4R1y9jmmQ/edit#)

# Navigation without a BuildContext 

We navigate from within a service by creating a GlobalKey<NavigatorState> in `main.dart` that is passed to both the NavigationService and the CrowdLeagueApp widget (where the MaterialApp widget uses it for the `navigatorKey` property).

## Problems 

### Dialog not displayed till after hot reload
When `showDialog` function is called inside `addPostFrameCallback` but no frame is drawn 
- current solution: ensure frame is called with 

#### From [Dialog not displayed till after hot reload · Issue #110 · nickmeinhold/crowdleague](https://github.com/nickmeinhold/crowdleague/issues/110)
Ideas for a solution: 
- cause a rebuild in `NavigationService.display(Problem)` after `addPostFrameCallback` is called 
  - call [WidgetsFlutterBinding](https://api.flutter.dev/flutter/widgets/WidgetsFlutterBinding-class.html).ensureVisualUpdate() 
- don't use `addPostFrameCallback` and instead make the function async, meaning it runs after the build it is called from 
  - not sure if this will cause other problems, need to test 
  - see [Is there any callback to tell me when "build" function is done in Flutter? - Stack Overflow](https://stackoverflow.com/questions/51216448/is-there-any-callback-to-tell-me-when-build-function-is-done-in-flutter) for some discussion 
