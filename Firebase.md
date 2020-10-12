# Contents
- [Authentication](#authentication)
    + [Cloud Functions for Authentication](#cloud-functions-for-authentication)
    + [Apple Sign In](#apple-sign-in)
- [Cloud Functions](#cloud-functions)
    + [Using Storage in Cloud Functions](#using-storage-in-cloud-functions)
    + [Known Limitations](#known-limitations)
    + [Using Typescript](#using-typescript)
    + [Error Reporting](#error-reporting)
    + [Testing](#testing)
    + [Monitering](#monitering)
    + [References](#references)
- [Crashlytics](#crashlytics)
  * [Issues](#issues)
    + [Missing dSYMS](#missing-dsyms)
  * [Questions](#questions)
- [Messaging](#messaging)
    + [Android Configuration](#android-configuration)
    + [iOS Configuration](#ios-configuration)
    + [Flutter configuration](#flutter-configuration)
  * [Resources](#resources)
  * [Issues](#issues-1)
    + [FlutterPluginRegistry cannot be cast to FlutterEngine](#flutterpluginregistry-cannot-be-cast-to-flutterengine)
    + [MissingPluginException: FcmDartService#start](#missingpluginexception--fcmdartservice-start)
- [Storage](#storage)
  * [Download URLs](#download-urls)
    + [Profile Pic Download URLs](#profile-pic-download-urls)
    + [Buckets](#buckets)
    + [Access](#access)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Authentication 

### Cloud Functions for Authentication 

We use functions to trigger on first sign in and save auth data to the firestore.

The Admin SDK calls our function with a UserRecord object:
[UserRecord | Admin Node.js SDK  |  Firebase](https://firebase.google.com/docs/reference/admin/node/admin.auth.UserRecord) 

### Apple Sign In 

- [App Store Review Guidelines - Apple Developer](https://developer.apple.com/app-store/review/guidelines/?cid=siwa-e-en-0008#4.8) 
- [Introduction - Sign in with Apple - Human Interface Guidelines - Apple Developer](https://developer.apple.com/design/human-interface-guidelines/sign-in-with-apple/overview/introduction/?cid=siwa-e-en-0008)
- [Getting Started - Sign in with Apple - Apple Developer](https://developer.apple.com/sign-in-with-apple/get-started/?cid=siwa-e-en-0008)



# Cloud Functions 

[How-to Guides  |  Cloud Functions Documentation  |  Google Cloud](https://cloud.google.com/functions/docs/how-to) > Calling Cloud Functions
- [Google Cloud Firestore Triggers  |  Cloud Functions Documentation](https://cloud.google.com/functions/docs/calling/cloud-firestore)
- [Google Cloud Storage Triggers  |  Cloud Functions Documentation](https://cloud.google.com/functions/docs/calling/storage) 
- [Firebase Authentication Triggers  |  Cloud Functions Documentation](https://cloud.google.com/functions/docs/calling/firebase-auth) 

We [Use TypeScript for Cloud Functions  |  Firebase](https://firebase.google.com/docs/functions/typescript) 

### Using Storage in Cloud Functions 

Both "@google-cloud/storage" and "firebase-admin" have Storage types but they are not supposed to be compatible: 
- admin.storage.Storage is Admin SDK's Storage API and has one method (bucket)
- GCS Storage type supports many other things (createBucket, getBuckets, etc.) 
  - [Typescript: @google_cloud/storage and firebase-admin have conflicting definitions of Storage · Issue #289 · firebase/firebase-admin-node](https://github.com/firebase/firebase-admin-node/issues/289)

### Known Limitations 

In `storage/on_profile_pic.ts` we import { Bucket } from 'firebase-admin/node_modules/@google-cloud/storage'. 
- before trying to build this location may not exist 
- just run a build, there will be an error the first time but subsequent builds will be OK 
- if we instead install and import from '@google-cloud/storage' there are errors that Bucket and another type are declared twice

### Using Typescript 

[Can I write my Cloud Functions in separate files? ·](https://javebratt.com/functions-multiple-files/)

### Error Reporting 

[Report errors  |  Firebase](https://firebase.google.com/docs/functions/reporting-errors)

### Testing 
We can [Run functions locally  |  Firebase](https://firebase.google.com/docs/functions/local-emulator) and [Test functions interactively  |  Firebase](https://firebase.google.com/docs/functions/local-shell#invoke_storage_auth_and_crashlytics_functions). There is also [Unit testing of Cloud Functions  |  Firebase](https://firebase.google.com/docs/functions/unit-testing).

### Monitering 

[Write and view logs  |  Firebase](https://firebase.google.com/docs/functions/writing-and-viewing-logs)
[Report errors  |  Firebase](https://firebase.google.com/docs/functions/reporting-errors)
[View monitored metrics  |  Firebase](https://firebase.google.com/docs/functions/monitored-metrics)

### References

Firebase docs:
- [Manage functions deployment and runtime options  |  Firebase](https://firebase.google.com/docs/functions/manage-functions)
- [Sync, async, and promises  |  Firebase](https://firebase.google.com/docs/functions/terminate-functions)
- [Retry asynchronous functions  |  Firebase](https://firebase.google.com/docs/functions/retries)
- [Environment configuration  |  Firebase](https://firebase.google.com/docs/functions/config-env)
- [Organize multiple functions  |  Firebase](https://firebase.google.com/docs/functions/organize-functions)
- [Handling dependencies  |  Firebase](https://firebase.google.com/docs/functions/handle-dependencies)
- [Optimizing networking  |  Firebase](https://firebase.google.com/docs/functions/networking)
- [Tips & tricks  |  Firebase](https://firebase.google.com/docs/functions/tips)



# Crashlytics 

## Issues 

### Missing dSYMS 

If a crash report is created but dSYMs are not uploaded, the crash report cannot be read and the Firebase console indicates there is a problem.

One way this can happen is when the script that uploads the dSYMs is not set to run "only on install" and the app crashes while running in Debug mode (as the default in a Flutter project is to not create dSYMs in Debug mode). See #29 for more info.

If this does happen, finding the dSYMs and uploading manually is described in [Get deobfuscated crash reports with the Firebase Crashlytics SDK](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=ios&authuser=0)

There is possibly a way to not see old missing dSYMs:

[ios - Remove Fabric missing dsym warning message without uploading the dsym - Stack Overflow](https://stackoverflow.com/questions/48341092/remove-fabric-missing-dsym-warning-message-without-uploading-the-dsym)

## Questions 

- [x] do we need to upload the dSYMs each time? can they not be automatically uploaded? 
  - no, the dSYMs should be automatically uploaded, see [Get deobfuscated crash reports with the Firebase Crashlytics SDK](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=ios&authuser=0)
- [x] Can we avoid adding Firebase in AppDelegate and assume it will be available via a Flutter plugin (ie. Firebase Core as a transitive dependency of (eg) Firebase Messaging) 
  - seems to work fine after removing 
- [x] do crashes when running in Debug mode produce crash reports? 
  - yes, seems to be the case - when running with VS Code, a crash does generate a report 
  - however the default settings for a Flutter app mean no dSYMs are created so the report cannot be read 
- [x] do we want to only "run on install" - [Xcode Run script Build Phase "run script only when installing" option - Stack Overflow](https://stackoverflow.com/questions/5913199/xcode-run-script-build-phase-run-script-only-when-installing-option) 
  - seems to work fine without this 
  - but following [Get deobfuscated crash reports with the Firebase Crashlytics SDK](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=ios&authuser=0) and checking the XCode settings, we have settings that will result in needing to manually upload dSYMs when in Debug: 
  - rather than clutter Crashlytics with reports with no dSYMs it is probably better to set "run on install" 

<img width="545" alt="Screen Shot 2020-05-10 at 12 23 02 am" src="https://user-images.githubusercontent.com/1059276/81476270-6f462e80-9254-11ea-8d76-205fdb15cdd2.png">



# Messaging 

package: [firebase_messaging](https://pub.dev/packages/firebase_messaging)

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

## Issues 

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



# Storage 

[Extend Cloud Storage with Cloud Functions  |  Firebase](https://firebase.google.com/docs/storage/extend-with-functions) 

## Download URLs

There are several ways to get a download URL for a file in GCS, summarised in: 
- [Get long lived download URLs in addition to SignedURLs · Issue #697 · googleapis/nodejs-storage > Answer from frankyn](https://github.com/googleapis/nodejs-storage/issues/697#issuecomment-610603232)
- [node.js - Get Download URL from file uploaded with Cloud Functions for Firebase - Stack Overflow](https://stackoverflow.com/a/56010225/1992736)

The options include: 
- Public Download URLs using Object ACLs
- Public Bucket using IAM
- Refresh Signed URLs
- Firebase Auth
- Unguessable Names
- Firebase DownloadTokens 
  - potentially can be set during upload, see [here](https://github.com/firebase/firebase-admin-node/issues/694#issuecomment-583141427)

### Profile Pic Download URLs 

Currently we use buckets set to fine grained access control via ACLs and set each resized image to public when uploaded in our cloud function. This means the resized images can be accessed by anyone but the original image can only be accessed by the user that added it to `bucket/{userId}/{picId}`.

From [Accessing public data](https://cloud.google.com/storage/docs/access-public-data) we can use `https://storage.googleapis.com/[BUCKET_NAME]/[OBJECT_NAME]` to access public files.

### Buckets 

[Key terms > Buckets  |  Cloud Storage  |  Google Cloud](https://cloud.google.com/storage/docs/key-terms#buckets) 

### Access 

[Overview of access control  |  Cloud Storage  |  Google Cloud](https://cloud.google.com/storage/docs/access-control) 

[Accessing public data  |  Cloud Storage  |  Google Cloud](https://cloud.google.com/storage/docs/access-public-data)


