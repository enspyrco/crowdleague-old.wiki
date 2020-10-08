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



# Choosing a Location 

## Introduction 

Google Cloud's services and resources can be [zonal](https://cloud.google.com/docs/geography-and-regions#zonal_resources), [regional](https://cloud.google.com/docs/geography-and-regions#regional_resources), or [managed by Google across multiple regions](https://cloud.google.com/docs/geography-and-regions#multiregional_resources). For more information about what these options mean for your data, see [geographic management of data](https://cloud.google.com/docs/geography-and-regions#geographic_management_of_data). [1]

## Questions (and partial answers) 
- What are the options? 
  - Multi-region (US) | Sydney / Tokyo | Tokyo | Multiple Firebase projects (yes, [an app can use more than one Firebase project](https://firebase.google.com/docs/projects/multiprojects#use_multiple_projects_in_your_application))
- What are the advantages / disadvantages of each? 
  - Multi-region (US) 👍
    - Reliability 
    - Complexity 
    - Functions Networking cost 
    - Functions latency 
  - Multi-region (US) 👎
    - Firestore cost 
    - Firestore write latency 
  - Sydney / Tokyo 👍
    - Firestore cost 
    - Firestore write latency 
  - Sydney / Tokyo 👎
    - Reliability 
    - Functions Networking cost 
    - Functions latency 
  - Tokyo 👍
    - Functions Networking cost 
    - Functions latency 
  - Tokyo 👎
    - Reliability 
    - Firestore cost 
    - Firestore write latency 
  - Multiple Firebase projects 👍
    - Functions Networking cost 
    - Functions latency 
    - Firestore cost 
    - Firestore write latency 
  - Multiple Firebase projects 👎
    - Complexity 

## Cost 

[Firebase Pricing](https://firebase.google.com/pricing) (note: seems to only show multi-region prices)

### Firestore 

Multi-region is almost twice as expensive: [US multi region](https://firebase.google.com/docs/firestore/pricing#us) / [Sydney](https://firebase.google.com/docs/firestore/pricing#sydney)

From [Cloud Firestore locations  |  Firebase](https://firebase.google.com/docs/firestore/locations)
- "Select a multi-region location to maximize the availability and durability of your database"
- "Select a regional location for lower costs, for lower write latency"

### Storage 

The storage cost is similar.

[Cloud Storage  |  Firebase](https://firebase.google.com/docs/storage)

#### Multi-region 

| [Standard Storage](https://cloud.google.com/storage/docs/storage-classes#standard) \ (per GB per Month) | [Nearline Storage](https://cloud.google.com/storage/docs/storage-classes#nearline) \ (per GB per Month) | [Coldline Storage](https://cloud.google.com/storage/docs/storage-classes#coldline) \ (per GB per Month) | [Archive Storage](https://cloud.google.com/storage/docs/storage-classes#archive) \ (per GB per Month) |
| --- | --- | --- | --- |
| $0.026 | $0.010 | $0.007 | $0.004 |

#### Sydney 

| [Standard Storage](https://cloud.google.com/storage/docs/storage-classes#standard) \ (per GB per Month) | [Nearline Storage](https://cloud.google.com/storage/docs/storage-classes#nearline) \ (per GB per Month) | [Coldline Storage](https://cloud.google.com/storage/docs/storage-classes#coldline) \ (per GB per Month) | [Archive Storage](https://cloud.google.com/storage/docs/storage-classes#archive) \ (per GB per Month) |
| --- | --- | --- | --- |
| $0.023 | $0.016 | $0.006 | $0.0025 |

### Functions 

[Pricing  |  Cloud Functions Documentation  |  Google Cloud](https://cloud.google.com/functions/pricing)

## Notes 

To consider: 
- The Sydney region supports Storage & Firestore but not Functions [2] 
- The Melbourne region is coming soon! [2]
- Functions region can be changed [3] 
- the closest location to `australia-southeast1 (Sydney)` that supports Functions is `asia-northeast1` (Tokyo) [3] 
- Having Functions and Storage/Firestore in different locations can increase latency and cost [3]
- Functions connected to Firebase Hosting must be located in `us-central1` [3]
- Setting of the Firestore location cannot be changed later. Also, this location setting will be the location for your default Cloud Storage bucket 
- It seems it may be possible to effectively change locations though, as we can migrate users to a new project [4] and presumably copy the data in the firestore, etc. [5] and then update the app with the new firebase credentials 
- It seems quite difficult to figure out what the difference in latency and cost might be [6] 

1. [Geography and regions  |  Documentation  |  Google Cloud](https://cloud.google.com/docs/geography-and-regions)
2. [Global Locations - Regions & Zones  |  Google Cloud](https://cloud.google.com/about/locations#asia-pacific) 
3. [Cloud Functions locations  |  Firebase](https://firebase.google.com/docs/functions/locations)
4. [auth:import and auth:export  |  Firebase](https://firebase.google.com/docs/cli/auth#authexport) 
5. [Can I move app from current project to another project with current data in Firebase Console of the same account - Stack Overflow](https://stackoverflow.com/questions/48547485/can-i-move-app-from-current-project-to-another-project-with-current-data-in-fire/51245277#51245277)
6. [Pricing  |  Cloud Functions Documentation  |  Google Cloud](https://cloud.google.com/functions/pricing#networking) 