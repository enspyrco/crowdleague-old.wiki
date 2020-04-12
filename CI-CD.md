# Fastlane 

## iOS 

[deliver](https://docs.fastlane.tools/actions/deliver) is an alias for the `upload_to_app_store` action.

See also: 
- [upload_to_testflight - fastlane docs](https://docs.fastlane.tools/actions/upload_to_testflight/)
- [deliver > firewall-issues](https://docs.fastlane.tools/actions/deliver/#firewall-issues)

[App Store Connect](https://appstoreconnect.apple.com/WebObjects/iTunesConnect.woa/ra/ng/app/1506440961)


## Android 

Supply is an alias for the `upload_to_play_store` action.

For the list the parameters we can use, see [supply - fastlane docs](https://docs.fastlane.tools/actions/supply/)

[Set up an open, closed, or internal test - Play Console Help](https://support.google.com/googleplay/android-developer/answer/3131213?hl=en) 

[App releases - CrowdLeague - Google Play Console](https://play.google.com/apps/publish/?account=6095168526928626772#ManageReleasesPlace:p=co.enspyr.crowdleague1&appid=4973683335528364155) 


# Match 

## Useful References 

- [Using fastlane match with existing certificates without revoking them](https://medium.com/@jonathancardoso/using-fastlane-match-with-existing-certificates-without-revoking-them-a325be69dac6)


## Issues 

### Revoked Certificate on fastlane match development/appstore 

If you see: 

> Certificate '...' (stored in your storage) is not available on the Developer Portal
> for the user user@abc.com
> Make sure to use the same user and team every time you run 'match' for this
> Git repository. This might be caused by revoking the certificate on the Dev Portal

You can go to the relevant repo/bucket and delete the mentioned Certificate then run (eg) `fastlane match development`
- more info: 
  - [How to Renew Cert for Fastlane Match | @samwize](https://samwize.com/2019/05/02/how-to-renew-cert-for-fastlane-match/) 
  - [What should I do with fastlane match after certificate revoked?](https://stackoverflow.com/a/37520536/1992736) 
  - [Provisioning profile 'xxxxxxx' is not available on the Developer Portal · Issue #4621 · fastlane/fastlane](https://github.com/fastlane/fastlane/issues/4621) 

# Screenshots 

screenshots [pub](https://pub.dev/packages/screenshots) | [repo](https://github.com/mmcc007/screenshots)

The configuration file is `screenshots.yaml`

From the project dir, run: 

```sh
screeenshots
```

## Issues 

### Simulator doesn't start automatically 

I am still sometimes having this problem, despite the fix working for others: 
[Cannot start the IOS simulator · Issue #169 · mmcc007/screenshots](https://github.com/mmcc007/screenshots/issues/169)

For now, I am just starting the simulator before running `screenshots`, but we may need to address the problem before adding to the CD 
