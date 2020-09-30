
## Redux Dev Tools 

We are using [dart-redux-remote-devtools](https://github.com/MichaelMarner/dart-redux-remote-devtools) 

1. Install 
Use the [remotedev-server](https://github.com/zalmoxisus/remotedev-server)

```sh
npm install -g remotedev-server
``` 

Or the newer (but buggier) [redux-devtools-cli](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli)

```sh 
npm install -g redux-devtools-cli
```

If using the old reliable `remotedev` 

```sh
remotedev --port 8000 
open: http://localhost:8000 
```


<img width="424" alt="Screen Shot 2020-09-30 at 4 59 10 pm" src="https://user-images.githubusercontent.com/1059276/94653074-555dd300-033e-11eb-8057-f7fa5dfe77df.png">


firebase emulators:start --import=test/data 
open "test_driver/firebase_emulators.dart" and Run 

### Extra config for Android 
- you may have to set the manifest to allow http ? 
- [port forward with adb](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli#connect-from-android-device-or-emulator)


## VS Code 

### Launch Configurations

Add a `.vscode/launch.json` with the default contents, eg: 

```yaml
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Main",
            "request": "launch",
            "type": "dart",
            "program": "lib/main.dart"
        }
    ]
}
```