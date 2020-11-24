# Table of Contents 

- [Flutter](#flutter)
- [IDEs](#ides)
- [Common Commands](#common-commands)
- [Get Missing Files](#get-missing-files)
- [Cloud Functions](#cloud-functions)
- [Firebase Storage](#firebase-storage)
- [Firestore Rules](#firestore-rules)
- [Screenshots](#screenshots)
- [App Icons](#app-icons)
- [Redux Dev Tools](#redux-dev-tools)
- [Code gen with built_value](#code-gen-with-built-value)
- [Local Firebase Emulators](#local-firebase-emulators)
- [VS Code](#vs-code)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Flutter

Project contributions happen on the Flutter dev channel

To switch channels run `flutter channel dev` then `flutter upgrade`

## IDEs 

### VS Code 

To setup, follow: [Flutter > VS Code](https://flutter.dev/docs/get-started/editor?tab=vscode) 

The extension is: [Dart-Code/Dart-Code: Dart and Flutter support for VS Code](https://github.com/Dart-Code/Dart-Code)
- add the [recommended settings](https://dartcode.org/docs/recommended-settings/)

#### Automatically format code with dartfmt 

See [Code formatting - Flutter > Automatically Formatting Code in VS Code](https://flutter.dev/docs/development/tools/formatting#automatically-formatting-code-in-vs-code)

> To automatically format code whenever you save a file, set the `editor.formatOnSave` setting to true.

#### Automatically organise imports

```yaml
"editor.codeActionsOnSave": { 
  "source.organizeImports": true 
}
```


## Common Commands 

```sh
flutter pub run build_runner watch --delete-conflicting-outputs
remotedev --port 8000
firebase emulators:start --import=test/data
```


## Get Missing Files

If you are a contributor with access to our Firebase project you can just run: 
```sh
./.scripts/get-credentials.sh
```

Otherwise you will need to create your own Firebase project and add config files:

- `android/app/google-services.json`
- `ios/Runner/GoogleService-Info.plist`

as specified in:

- [Add Firebase to your Android project](https://firebase.google.com/docs/android/setup) 
- [Add Firebase to your iOS project](https://firebase.google.com/docs/ios/setup)



## Cloud Functions

We use Cloud Functions for Firebase to automatically run backend code in response to events triggered by Firebase features, such as:

- Initial Sign In
- Changes to Firestore that should send an FCM

The relevant code is all in `functions/`

Setup

```sh
npm install
```

After making changes to `functions/src/index.ts`

```sh
firebase deploy --only functions
```

## Firebase Storage 

```sh
firebase deploy --only storage
```

## Firestore Rules 

```sh
firebase deploy --only firestore:rules
```



## Screenshots 

To setup, follow the instructions in [screenshots | Dart Package](https://pub.dev/packages/screenshots) 

The configuration file is `screenshots.yaml`

You will need appropriately named emulators and the emulators may (shouldn't but may) need to be open.

From the project dir, run: 

```sh
screeenshots
```



## App Icons 

We use [flutter_launcher_icons](https://github.com/fluttercommunity/flutter_launcher_icons). To change the app icons, replace `assets/images/app-icon-large-white.png` and run: 

```sh
flutter pub run flutter_launcher_icons:main
```



## Redux Dev Tools 

We are using [dart-redux-remote-devtools](https://github.com/MichaelMarner/dart-redux-remote-devtools) which needs a local server.  You can use either: 
- the older but stable [remotedev-server](https://github.com/zalmoxisus/remotedev-server) 
- the newer but (currently) buggier [redux-devtools-cli](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli) 

There is also a [Redux DevTools VS Code extension](https://marketplace.visualstudio.com/items?itemName=jingkaizhao.vscode-redux-devtools) that looks really cool, but the [repo](https://github.com/jkzing/vscode-redux-devtools) looks like it hasn't been updated in a LONG time.

### [remotedev-server](https://github.com/zalmoxisus/remotedev-server) 

1. Install 

```sh
npm install -g remotedev-server
``` 

2. Use 

```sh
remotedev
```

then open: http://localhost:8000 

### [redux-devtools-cli](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli) 

1. Install 

```sh 
npm install -g redux-devtools-cli
```

2. Use 

```sh
redux-devtools --open
```

3. Configure 

Under Settings (should only need to do this once) 

<img width="424" alt="Screen Shot 2020-09-30 at 4 59 10 pm" src="https://user-images.githubusercontent.com/1059276/94653074-555dd300-033e-11eb-8057-f7fa5dfe77df.png">

### Extra config for Android 
- you may have to set the manifest to allow insecure traffic, ie. over http (?) 
- you may need to [port forward with adb](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli#connect-from-android-device-or-emulator)

### Run an integration test that uses the redux dev tools middleware 

Run the firebase emulators 

```sh
firebase emulators:start --import=test/data 
```

open: "test_driver/firebase_emulators.dart" and Run 

### Using the new redux devtools cli 

The latest version of the rdt server is working but still problematic, see [MichaelMarner/dart-redux-remote-devtools#30](https://github.com/MichaelMarner/dart-redux-remote-devtools/pull/30)
  - for now we are using the older version but continue to experiment 



## Code gen with built_value 

After making changes to built_value classes run the builder to generate the new code:

```sh
flutter pub run build_runner build
```
or 
```sh
flutter pub run build_runner watch
```



## Local Firebase Emulators 

Run the emulator suite: 
```
firebase emulators:start --import=test/data
```



## VS Code 

### Snippets 

We use snippets for creating built_value and redux classes.  

The snippets file is is located at: `.vscode/redux.code-snippets`
