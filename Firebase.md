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


