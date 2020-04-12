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

### FlutterPluginRegistry cannot be cast to FlutterEngine

Initially we were getting this exception in Android
```sh
E/MethodChannel#plugins.flutter.io/firebase_messaging(21240): java.lang.ClassCastException: io.flutter.app.FlutterPluginRegistry cannot be cast to io.flutter.embedding.engine.FlutterEngine
```
so I created a separate FirebaseCloudMessagingPluginRegistrant object as described in [this comment](https://github.com/FirebaseExtended/flutterfire/issues/2223#issuecomment-603858526) 
- that fixed the problem 
- seems to be due to converting the Application.java to kotlin 

### MissingPluginException: FcmDartService#start

[[firebase_messaging] Unhandled Exception: MissingPluginException(No implementation found for method FcmDartService#start on channel plugins.flutter.io/firebase_messaging) #0 MethodChannel.invokeMethod (package:flutter/src/services/platform_channel.dart:319:7) · Issue #1695 · FirebaseExtended/flutterfire](https://github.com/FirebaseExtended/flutterfire/issues/1695)
- a workaround is to only set a backgroundMessageHandler callback on Android 
- there is a PR up with a fix of not using the callback on iOS 
- I decided not to use the workaround for and see if the fix lands soon - it's a non-fatal exceptional so we can set the debugger to not catch exceptions, or just keep hitting continue 