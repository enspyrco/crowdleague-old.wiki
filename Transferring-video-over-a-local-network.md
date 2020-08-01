## gRPC 

- [Building a gRPC Server and Client in Dart - DEV](https://dev.to/caelinsutch/building-a-grpc-server-and-client-in-dart-3ahm) 
- [Core concepts, architecture and lifecycle – gRPC](https://grpc.io/docs/what-is-grpc/core-concepts/) 
- [Introduction to gRPC – gRPC](https://grpc.io/docs/what-is-grpc/introduction/) 

## Dart Sockets 

Part of [dart:io library - Dart API](https://api.dart.dev/dart-io/dart-io-library.html)
- [ServerSocket class - dart:io library - Dart API](https://api.dart.dev/dart-io/ServerSocket-class.html)
- [Socket class - dart:io library - Dart API](https://api.dart.dev/dart-io/Socket-class.html)

#### Further References 

- Old but very helpful: 
  - [Network Socket Programming with Dart 1.0](http://jamesslocum.com/post/67566023889) 
- We can set socket options to enable or disable no-delay on the socket: 
  - [SocketOption class - dart:io library - Dart API](https://api.dart.dev/dart-io/SocketOption-class.html)
- Websockets but still partly relevant: 
  - [Work with WebSockets - Flutter](https://flutter.dev/docs/cookbook/networking/web-sockets)

### Issues 

#### SocketException 

[SocketException: OS Error: Connection refused, errno = 111, address = localhost, port = 35779 · Issue #16 · hillelcoren/flutter-redux-starter](https://github.com/hillelcoren/flutter-redux-starter/issues/16) 
- "localhost" should be replaced to "10.0.2.2" 
- replaced 'localhost' with my notebook's IP and released the port used in the firewall 
- under mac you need set the ip 0.0.0.0, then mac will show the firewall dialog, press agree, then you can access the mock server in your LAN 
- If you're running the server locally and using the Android emulator, then your server endpoint should be 10.0.2.2:8000 instead of localhost:8000 as AVD uses 10.0.2.2 as an alias to your host loopback interface (i.e) localhost

[SocketException: OS Error: Connection refused, errno = 111 in flutter using django backend - Stack Overflow](https://stackoverflow.com/questions/55785581/socketexception-os-error-connection-refused-errno-111-in-flutter-using-djan) 
- If you're running the server locally and using the Android emulator, then your server endpoint should be 10.0.2.2:8000 instead of localhost:8000 as AVD uses 10.0.2.2 as an alias to your host loopback interface (i.e) localhost
- adb reverse tcp:3001 tcp:3001 

[dart - Unable to make calls to Localhost using Flutter, random port being assigned to HTTP GET call - Stack Overflow](https://stackoverflow.com/questions/49855754/unable-to-make-calls-to-localhost-using-flutter-random-port-being-assigned-to-h/60653912#60653912) 
- adb reverse tcp:5000 tcp:5000
- use adb reverse --list to see what redirects are set up. 



