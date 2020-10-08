## built_value source gen 

### On Windows, build_runner sometimes misses files 

1. Delete the `.dart_tool` folder and run `flutter pub get`

2. Perhaps the background process is not giving up a lock on the files - you could try:

   -  reboot to ensure nothing has a lock on any files

   -  always use **build** rather than **watch**, ie. `flutter pub run build_runner build` (and only add `--delete-conflicting-outputs` as needed) 


## Match 

### Provisioning Profile does not contain a certain Certificate 

When switching from having XCode `Automatically manage signing` to using Match, you'll need to: 
- setup Match and use it to download Provisioning Profiles and Certificates 
- uncheck the "Automatically manage signing" box in XCode and select one of the Provisioning Profiles created by Match 
- you may get an error about the Provisioning Profile not containing a certain Certificate 
  - this can be caused by Match creating and downloading a Certificate when there is already a matching Certificate kept locally 
  - the solution is to find the offending Certificate (the name will be in the error) and delete the older one 
  - restart XCode and all should be good 

This can also be due to the provisioning profile selected in the "General tab", not containing the signing certificate selected in the "Build settings" -> "Code Signing Identity": 
[Xcode 10.1 : Provisioning profile signing certificate error > This is a classic issue](https://stackoverflow.com/a/55003148/1992736) 

We can edit a Provisioning Profile to include a particular Certificate: 
[Certificates, Identifiers & Profiles - Apple Developer](https://developer.apple.com/account/resources/profiles/list)

Some info on signing identities: [ios - Xcode - code signing identity automatic? - Stack Overflow](https://stackoverflow.com/questions/24235218/xcode-code-signing-identity-automatic)

- I think this might be specific to my local setup (Nick) due to having two apps that use Distribution certs with the same name 
- for now I am just selecting the correct Development Certificate for the Development Provisioning Profile, the Distribution Certificate for the AppStore Provisioning Profile is not working but I think that is due to the issue described above (2 certs with the same name) 
- if this is a problem for anyone else we can try some things like: 
  - figure out how to stop the certs being generated with the same name 
  - make both apps use a Distribution Profile with the same Distribution Certificate (requires manually editing the Profile, replacing in google storage bucket and will need to be done again after a `match nuke`) 

### Revoked Certificate on fastlane match development/appstore 

If you see: 

> Certificate '...' (stored in your storage) is not available on the Developer Portal
> for the user user@abc.com
> Make sure to use the same user and team every time you run 'match' for this
> Git repository. This might be caused by revoking the certificate on the Dev Portal

You can go to the relevant repo/bucket and delete the mentioned Certificate then run (eg) `fastlane match development`. More info: 
- [How to Renew Cert for Fastlane Match | @samwize](https://samwize.com/2019/05/02/how-to-renew-cert-for-fastlane-match/) 
- [What should I do with fastlane match after certificate revoked?](https://stackoverflow.com/a/37520536/1992736) 
- [Provisioning profile 'xxxxxxx' is not available on the Developer Portal · Issue #4621 · fastlane/fastlane](https://github.com/fastlane/fastlane/issues/4621) 

## Building 

### Slow builds on iOS 

[[cloud_firestore] Xcode build extremely slow · Issue #349 · FirebaseExtended/flutterfire](https://github.com/FirebaseExtended/flutterfire/issues/349)
- Incremental Installation: [CocoaPods 1.7.0 Beta! - CocoaPods Blog](http://blog.cocoapods.org/CocoaPods-1.7.0-beta/) 
- Pre-compiling dependencies: [CocoaPods Guides - Pre-compiling dependencies](https://guides.cocoapods.org/plugins/pre-compiling-dependencies.html) 

