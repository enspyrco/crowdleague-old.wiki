# General Principals 

All tests should follow the principal of black box testing, see: [What is BLACK Box Testing? Techniques, Example & Types](https://www.guru99.com/black-box-testing.html)



# Writing Widget Tests 

- what can happen in terms of input, ie. what should we change? 
  1. redux state can change 
  2. user can interact with widgets 

- what can happen in terms of output, ie. what should we expect? 
  1. that UI updates to a certain state 
  2. expected actions are dispatched 

- run tests in different contexts to ensure nothing goes wrong
  - eg. layout errors (overflowing) 
     - manual test on small devices
     - default flutter tester uses a small phone so should also pick up any overflow errors

- consider testing for: 
  - expected behaviour on correct user input 
  - expected behaviour incorrect user input (e.g input invalid credentials into text field) 
  - expected behaviour on different state values that the widget uses 
  - expected behaviour on different kinds of valid output from services 
  - navigation:
    - when errors occurs in the user flow, check appropriate action is dispatched to display Problem 



# Writing Unit Tests 

## Writing Middleware Tests  

1. Consider using the `DispatchVerifyingStore`, which:
   - has no middleware or reducers 
   - can be used to verify the actions that were dispatched
2. If the middleware uses services, find or create mock versions that can be used to verify function calls and/or provide stubbed responses 
3. Create the Middleware Under Test object
```Dart
final mut = ObserveAuthStateMiddleware(mockAuthService);
```
4. Invoke the Middleware Under Test with the dispatch verifying store, the relevant action and an empty NextDispatcher (the last parameter) 
```Dart
await mut(dispatchVerifyingStore, ObserveAuthState(), (_) => null);
```
5. Verify that the middleware dispatched any expected actions and the expected service functions were called



# Writing Integration Tests 

See: [An introduction to integration testing - Flutter](https://flutter.dev/docs/cookbook/testing/integration/introduction) 

#### Integration Tests are either `mocked` out or end to end (`e2e`) tests  

One aim is to be testing parts of the app that we cannot test without being on a real device (eg. tests that access services that wrap plugins) 
- but wherever possible, avoid flakiness by mocking out services (which is a contradiction, but the firebase emulators help a lot) 

#### Write minimal integration tests 

Consider whether the integration test could be done with a widget test and if the answer is yes (and if the integration test is a lot of work) the widget test might be enough. 

#### Debugging 

There is a way to debug the integration tests but the method that has previously worked for me stopped working so 
- let's look into how to debug integration tests 
- in the meantime just use the cli to run the tests 



# Prototyping with Firebase Emulators 

There is no emulator for `Storage` (and the FlutterFire plugin hasn't caught up to adding the new Auth emulator) 

The app will still continue to communicate with production Firebase services when emulators are not available or configured.

[Firebase Guides](https://firebase.google.com/docs/guides) > Prototype and test with Emulator Suite 
- [Introduction to Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite) 
- [Connect your app and start prototyping  |  Firebase](https://firebase.google.com/docs/emulator-suite/connect_and_prototype?database=Firestore) 
- [Install, configure and integrate Local Emulator Suite  |  Firebase](https://firebase.google.com/docs/emulator-suite/install_and_configure) 

## Cloud Functions 

In order to test the authorization process with emulated cloud functions, update the file `functions/src/project_credentials.json` so the "redirect_url" directs back to the emulator:
> "redirect_url": "http://localhost:5001/the-process-tool/us-central1/exchangeWithGoogle"


# Testing Firestore Security Rules 

[Firebase Guides](https://firebase.google.com/docs/guides) > Security Rules > Test Security Rules
- [Set up the Firebase Emulators](https://firebase.google.com/docs/rules/emulator-setup) 
- [Build unit tests  |  Firebase](https://firebase.google.com/docs/rules/unit-tests) 
- [Generate test reports  |  Firebase](https://firebase.google.com/docs/rules/emulator-reports) 
- [Quickly validate Firebase Security Rules](https://firebase.google.com/docs/rules/simulator) 


# Testing Cloud Functions 

[Cloud Functions for Firebase](https://firebase.google.com/docs/functions) > Test functions
- [Run functions locally  |  Firebase](https://firebase.google.com/docs/functions/local-emulator)
- [Unit testing of Cloud Functions  |  Firebase](https://firebase.google.com/docs/functions/unit-testing) 
- [Test functions interactively  |  Firebase](https://firebase.google.com/docs/functions/local-shell) 

## With Emulators 

From [Introduction to Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite): 
> Cloud Functions emulator does not support background functions triggered by Auth or Cloud Storage for Firebase 

We can, however, setup the cloud functions emulator to be able to call other Firebase APIs, see: [Setup admin credentials for emulated functions](#setup-admin-credentials-for-emulated-functions)

### Firebase Docs

- [Introduction to Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite)
- [Run functions locally  |  Firebase](https://firebase.google.com/docs/functions/local-emulator) 

### Testing Libraries 

- [Mocha - the fun, simple, flexible JavaScript test framework](https://mochajs.org/#command-line-usage) 
- [Chai](https://www.chaijs.com/) 

### Example code 

- [quickstart-nodejs/firestore-emulator/typescript-quickstart at master · firebase/quickstart-nodejs](https://github.com/firebase/quickstart-nodejs/tree/master/firestore-emulator/typescript-quickstart) 
- [Jest testing firebase functions with emulator-suite](https://medium.com/@timo.santi/jest-testing-firebase-functions-with-emulator-suite-409907f31f39)
- [How to setup a firebase firestore and cloud function test suit with firebase Emulator for JS development - Stack Overflow](https://stackoverflow.com/questions/56236348/how-to-setup-a-firebase-firestore-and-cloud-function-test-suit-with-firebase-emu) 
- [Prototype Locally With Flutter and Firebase - Better Programming - Medium](https://medium.com/better-programming/prototype-locally-with-flutter-and-firebase-db8907222bea)
- [Offline Firebase Cloud Functions Unit Testing in TypeScript](https://medium.com/@jacksonz666/offline-firebase-cloud-functions-unit-tests-in-typescript-5d3f596fa096) 

### How tos 

#### Using Typescript 

- [Offline Firebase Cloud Functions Unit Testing in TypeScript](https://medium.com/@jacksonz666/offline-firebase-cloud-functions-unit-tests-in-typescript-5d3f596fa096) 
  - install mocha, chai and their types with `npm install --save-dev @types/mocha @types/chai mocha chai`
  - add `-r ts-node/register` and `test/**/*.ts` to the default "test" script in `package.json`
  - see: 
    - [Mocha - the fun, simple, flexible JavaScript test framework > command line usage](https://mochajs.org/#command-line-usage)
    - [ts-node - npm](https://www.npmjs.com/package/ts-node) 

#### Setup admin credentials for emulated functions 

[Run functions locally  |  Firebase > Setup Admin Credentials](https://firebase.google.com/docs/functions/local-emulator#set_up_admin_credentials_optional)

Firebase APIs such as Authentication and FCM or Google APIs such as Cloud Translation or Cloud Speech, require setup steps: 
1. Open the [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts) pane of the Google Cloud Console.
2. Make sure that App Engine default service account is selected, and use the options menu at right to select Create key.
3. When prompted, select JSON for the key type, and click Create.

Set your Google default credentials to point to the downloaded key:

```sh
$ export GOOGLE_APPLICATION_CREDENTIALS="path/to/key.json"
$ firebase emulators:start
```

This allows emulated functions to do things like call: `admin.auth().getUserByEmail(email)`