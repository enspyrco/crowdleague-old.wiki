
## Redux Dev Tools 

We are using [dart-redux-remote-devtools](https://github.com/MichaelMarner/dart-redux-remote-devtools) which needs a local server.  You can use either: 
- the older but stable [remotedev-server](https://github.com/zalmoxisus/remotedev-server) 
- the newer but (currently) buggier [redux-devtools-cli](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli) 

### [remotedev-server](https://github.com/zalmoxisus/remotedev-server) 

1. Install 

```sh
npm install -g remotedev-server
``` 

2. Use 

```sh
remotedev
```

then open: http://localhost:8000 

### [redux-devtools-cli](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli) 

1. Install 

```sh 
npm install -g redux-devtools-cli
```

2. Use 

```sh
redux-devtools --open
```

3. Configure 

Under Settings (should only need to do this once) 

<img width="424" alt="Screen Shot 2020-09-30 at 4 59 10 pm" src="https://user-images.githubusercontent.com/1059276/94653074-555dd300-033e-11eb-8057-f7fa5dfe77df.png">

### Extra config for Android 
- you may have to set the manifest to allow insecure traffic, ie. over http (?) 
- you may need to [port forward with adb](https://github.com/reduxjs/redux-devtools/tree/master/packages/redux-devtools-cli#connect-from-android-device-or-emulator)

### Run an integration test that uses the redux dev tools middleware 

Run the firebase emulators 

```sh
firebase emulators:start --import=test/data 
```

open: "test_driver/firebase_emulators.dart" and Run 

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