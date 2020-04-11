

## Match 

When switching from having XCode `Automatically manage signing` to using Match, you'll need to: 
- setup Match and use it to download Provisioning Profiles and Certificates 
- uncheck the "Automatically manage signing" box in XCode and select one of the Provisioning Profiles created by Match 
- you may get an error about the Provisioning Profile not containing a certain Certificate 
  - this can be caused by Match creating and downloading a Certificate when there is already a matching Certificate kept locally 
  - the solution is to find the offending Certificate (the name will be in the error) and delete the older one 
  - restart XCode and all should be good 

## Building 

### Slow builds on iOS 

[[cloud_firestore] Xcode build extremely slow · Issue #349 · FirebaseExtended/flutterfire](https://github.com/FirebaseExtended/flutterfire/issues/349)
- Incremental Installation: [CocoaPods 1.7.0 Beta! - CocoaPods Blog](http://blog.cocoapods.org/CocoaPods-1.7.0-beta/) 
- Pre-compiling dependencies: [CocoaPods Guides - Pre-compiling dependencies](https://guides.cocoapods.org/plugins/pre-compiling-dependencies.html) 

