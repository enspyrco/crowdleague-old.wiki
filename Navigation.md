
### Navigation without a BuildContext 

We navigate from within a service by creating a GlobalKey<NavigatorState> in `main.dart` that is passed to both the NavigationService and the CrowdLeagueApp widget (where the MaterialApp widget uses it for the `navigatorKey` property).



### Further Notes 

[Navigation < Flutter < TechStack - Google Docs](https://docs.google.com/document/d/1WLRqCLXnHlJ7g1VB6Yd53NSZUR3GPJDfFg4R1y9jmmQ/edit#)
