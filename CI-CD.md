# Github Actions

Putting up a PR on dev
- runs unit & widget tests
- builds android 
- builds ios 

Putting up a PR on master
- same as PR on dev and...
- runs integration tests
- build and sign ios 
- get screenshots 

Committing to master 
- same as PR on master and...
- bumps version number 
- deploys to app store and play store 

# Building 

## iOS 

[Technical Note TN2339: Building from the Command Line with Xcode FAQ](https://developer.apple.com/library/archive/technotes/tn2339/_index.html)

# Deploying 

## iOS 

- incrementing the build-number is enough to allow a new upload

I'm trying altool, see: 
- [ios - How to upload to App Store from command line with Xcode 11? - Stack Overflow](https://stackoverflow.com/questions/56436345/how-to-upload-to-app-store-from-command-line-with-xcode-11)

# Distributing

## iOS 

### Internal Testing 

Go to [App Store Connect](https://appstoreconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/app/1506440961) and: 
- [Provide missing Compliance](https://docs.google.com/document/d/1z3oXBUO9mUXJDlUAiXbX0D1CZodKB-wCMd9-t-sCQ44/edit)  
- If required, add testers → Click on “App Store Connect Users” → Click ‘+’ 


### Beta Testing 

Complete Test Information: [App Store Connect > Test Information](https://appstoreconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/app/1506440961/testflight?section=testinformation)

## Android 

[App releases - CrowdLeague - Google Play Console](https://play.google.com/apps/publish/?account=6095168526928626772#ManageReleasesPlace:p=co.enspyr.crowdleague1&appid=4973683335528364155) 

### Internal Testing 

[Set up an open, closed, or internal test - Play Console Help](https://support.google.com/googleplay/android-developer/answer/3131213?hl=en) 

- we need to increment the version for a new upload 

### Beta Testing

# Fastlane Setup

## iOS 

[deliver](https://docs.fastlane.tools/actions/deliver) is an alias for the `upload_to_app_store` action.

### Deploy to App Store Connect 

- [Using Apple’s iTMS Transporter API to upload builds to TestFlight](https://medium.com/ynap-tech/using-apples-itms-transporter-api-to-upload-builds-to-testflight-60dba18b07bc)
- [upload_to_testflight - fastlane docs](https://docs.fastlane.tools/actions/upload_to_testflight/)
- [deliver > firewall-issues](https://docs.fastlane.tools/actions/deliver/#firewall-issues)

## Android 

Supply is an alias for the `upload_to_play_store` action.

For the list the parameters we can use, see [supply - fastlane docs](https://docs.fastlane.tools/actions/supply/)

## Match 

### Useful References 

- [Using fastlane match with existing certificates without revoking them](https://medium.com/@jonathancardoso/using-fastlane-match-with-existing-certificates-without-revoking-them-a325be69dac6)

### Issues 

### Provisioning Profile does not contain Certificate 

- possibly due to having 2 projects using the same Distribution Certificate (same name anyway)
- nuking and starting again with (eg.) `fastlane match development` seems to make the first project (the first one to have Profiles and Certs created) work and the second project not work 
- for the Development Profile, specifically setting the Code Signing Identity to use the missing Certificate fixes the problem 
- however this didn't seem to work for the Release Certificate, but maybe only because XCode is only recognising one of the Distribution Certificates as they have the same name

# Screenshots 

screenshots [pub](https://pub.dev/packages/screenshots) | [repo](https://github.com/mmcc007/screenshots)

The configuration file is `screenshots.yaml`

From the project dir, run: 

```sh
screeenshots
```

## Local Issues 

### Simulator doesn't start automatically 

I am still sometimes having this problem, despite the fix working for others: 
[Cannot start the IOS simulator · Issue #169 · mmcc007/screenshots](https://github.com/mmcc007/screenshots/issues/169)

For now, I am just starting the simulator before running `screenshots`, but we may need to address the problem before adding to the CD 

## CD Issues 

### Android Emulator 


Maybe try to build Android on Mac, there seems to be an Android Emulator on macOS (under Android Utils): 
[virtual-environments/macos-10.15](https://github.com/actions/virtual-environments/blob/master/images/macos/macos-10.15-Readme.md) 


There is an [Android Emulator Runner | Action](https://github.com/marketplace/actions/android-emulator-runner) but it recommends being run on Mac and threw errors when I tried it on Ubuntu 

### Runing screenshots on iOS 

```sh
Warning: Pub installs executables into $HOME/hostedtoolcache/flutter/1.18.0-dev.5.0-dev/x64/.pub-cache/bin, which is not on your path.
You can fix that by adding this to your shells config file (.bashrc, .bash_profile, etc.):
  export PATH="$PATH":"$HOME/hostedtoolcache/flutter/1.18.0-dev.5.0-dev/x64/.pub-cache/bin"
```

