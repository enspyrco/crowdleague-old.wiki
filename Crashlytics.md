## Issues 

### Missing dSYMS 

If a crash report is created but dSYMs are not uploaded, the crash report cannot be read and the Firebase console indicates there is a problem.

One way this can happen is when the script that uploads the dSYMs is not set to run "only on install" and the app crashes while running in Debug mode (as the default in a Flutter project is to not create dSYMs in Debug mode). See #29 for more info.

If this does happen, finding the dSYMs and uploading manually is described in [Get deobfuscated crash reports with the Firebase Crashlytics SDK](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=ios&authuser=0)

There is possibly a way to not see old missing dSYMs:

[ios - Remove Fabric missing dsym warning message without uploading the dsym - Stack Overflow](https://stackoverflow.com/questions/48341092/remove-fabric-missing-dsym-warning-message-without-uploading-the-dsym)

