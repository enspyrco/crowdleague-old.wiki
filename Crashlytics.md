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
