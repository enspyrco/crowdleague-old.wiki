# Summary 

We are using the [firebase_messaging](https://pub.dev/packages/firebase_messaging) package

## firebase_messaging 

### Android Configuration 

[flutterfire/packages/firebase_messaging > android integration](https://github.com/FirebaseExtended/flutterfire/tree/master/packages/firebase_messaging#android-integration)

Summary 
- setup using firebase in your Android app if not already done (dependencies, etc. in `build.gradle`) 
- if wanting to handle background messages 
  - add `firebase-messaging` dependency to `build.gradle` 
  - add a Application.java/kt 
  - edit AndroidManifest to use the new Application file 

### iOS Configuration 


[flutterfire/packages/firebase_messaging > ios integration](https://github.com/FirebaseExtended/flutterfire/tree/master/packages/firebase_messaging#ios-integration)

- enable push notifications on the app id and create dev and release certs 
- if not already done, create an ios firebase project and add `GoogleService-Info.plist` 
- in XCode add Capabilities for `Push Notifications` and `Background Modes`, and enable `Background fetch` and `Remote notifications` under `Background Modes`
- follow steps in "[Upload your APNs certificate](https://firebase.google.com/docs/cloud-messaging/ios/client#upload_your_apns_certificate)"
- don't bother with: 
> After that, add the following lines to the (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions method in the AppDelegate.m/AppDelegate.swift of your iOS project.

as the line was already added in the previous step ([Upload your APNs certificate](https://firebase.google.com/docs/cloud-messaging/ios/client#upload_your_apns_certificate))

### Flutter configuration 

- a function to handle background messages 
- create a firebase_messaging object and configure it with relevant callbacks 
- check for user permissions 

## Resources
- [FCM Push Notifications for Flutter](https://fireship.io/lessons/flutter-push-notifications-fcm-guide/)
- [Configuring APNs with FCM | Firebase](https://firebase.google.com/docs/cloud-messaging/ios/certs) 

# Issues 

Was getting this exception
```sh
E/MethodChannel#plugins.flutter.io/firebase_messaging(21240): java.lang.ClassCastException: io.flutter.app.FlutterPluginRegistry cannot be cast to io.flutter.embedding.engine.FlutterEngine
```
so created a separate FirebaseCloudMessagingPluginRegistrant object as described in [this comment](https://github.com/FirebaseExtended/flutterfire/issues/2223#issuecomment-603858526) 
- that fixed the problem 
- seems to be due to converting the Application.java to kotlin 