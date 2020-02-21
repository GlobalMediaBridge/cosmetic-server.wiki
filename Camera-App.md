Flutter를 이용해 카메라 앱 만들기
---

카메라 앱을 만들기 위해서 flutter가 제공하는 여러 플러그인을 사용해야한다.

- 카메라 장치를 사용하기 위한 [camera](https://pub.dev/packages/camera)
- 이미지를 저장할 경로를 찾기위한 [path_provider](https://pub.dev/packages/path_provider)
- 어느 플랫폼에서든 올바를 경로를 찾기위한 [path](https://pub.dev/packages/path)

각 플러그인 설치 페이지에서 알맞은 버전을 `pubspec.yaml`파일에 작성해준다. (2020-02-21 기준)
```yaml
dependencies:

  camera: ^0.5.7+3
  path_provider: ^1.6.1
  path: ^1.6.4
```
visual studio code에서 작성중이라면 저장시 바로 플러그인이 설치될 것이다.

이 후 카메라를 사용하기 위해서 몇가지 설정을 더 해주어야 한다.

## ios
`ios/Runner/Info.plist` 파일에 `<dict>` 안쪽에 아래 내용을 추가해준다.

```plist
<dict>
    <key>NSCameraUsageDescription</key>
    <string>Can I use the camera please?</string>
    <key>NSMicrophoneUsageDescription</key>
    <string>Can I use the mic please?</string>

</dict>
```

## android
`android/app/build.gradle` 파일에서 `minSdkVersion`을 21로 수정해준다.
```gradle
android {
    defaultConfig {
        minSdkVersion 21
    }
}
```

## flutter 기본 구성

`MaterialApp`을 이용하고 사진촬영을 위한 `TakePictureScreen`을 상태를 갖는 위젯으로 생성한다. 카메라를 조작할 수 있는 컨트롤러가 필요하기 때문에 상태 변경이 가능한 위젯이 필요하다. visual studio code에서는 `stf`를 입력하면 상태 변경 가능한 위젯을 쉽게 작성할 수 있다.
```dart
import 'package:flutter/material.dart';

void main() {
  runApp(
    MaterialApp(
      theme: ThemeData.dark(),
      home: TakePictureScreen(),
    ),
  );
}

class TakePictureScreen extends StatefulWidget {
  @override
  _TakePictureScreenState createState() => _TakePictureScreenState();
}


class _TakePictureScreenState extends State<TakePictureScreen> {

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Take a picture')),
      body: Center(child:Text('camera'))
    );
  }
}

```

카메라를 사용하기 위해서는 사용가능한 카메라 목록을 불러와야한다. `runApp()`함수를 실행하기 전에 불러오는 것이 있다면 `WidgetsFlutterBinding.ensureInitialized()` 함수를 실행해주어야한다. 카메라 목록을 불러오는 함수는 시간이 오래걸린다. 시간이 오래걸리는 작업은 `Future` 라는 것으로 감싸주어야하고 이를 기다리기 위해서는 해당 함수가 실행되는 함수에 `async`를 쓰고 해당 함수 앞에 `await`을 써주면 된다. `availableCameras()`함수를 통해 사용가능한 카메라 목록을 받아서 그중 첫번째 카메라를 `TakePictureScreen`에 전달해 주겠다.

```dart

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  final cameras = await availableCameras();

  final firstCamera = cameras.first;

  runApp(
    MaterialApp(
      theme: ThemeData.dark(),
      home: TakePictureScreen(
        camera: firstCamera,
      ),
    ),
  );
}
```
기존의 main함수를 위와 같이 변경해주면 된다. `Future`를 사용하거나 카메라를 쓰기위해서 플러그인들을 불러와야하는데 작업에서 쓰일 플러그인들을 미리 불러와주도록 한다.
```dart
import 'dart:async';
import 'dart:io';

import 'package:flutter/material.dart';
import 'package:camera/camera.dart';
import 'package:path/path.dart' show join;
import 'package:path_provider/path_provider.dart';
```
카메라가 `TakePictureScreen`로 전달되었기 때문에 그걸 받아오는 코드가 필요하다. `TakePictureScreen` 클래스 안에 작성해준다.
```dart
  final CameraDescription camera;

  const TakePictureScreen({
    Key key,
    @required this.camera,
  }) : super(key: key);
```
이제 상태를 가질 수 있는`_TakePictureScreenState` 클래스에서 카메라 컨트롤러를 생성해서 설정해주면 된다. `initState`에서 카메라 컨트롤러를 만들어주는데 아까 받아온 카메라를 `widget.camera`로 전달해주면된다. 추가적으로 해상도를 medium으로 설정해주었다. 그리고 컨트롤러를 시작해서 `Future`안에 담아두었다. 이 역시 시간이 오래걸리기 때문에 일단 `_initializeControllerFutre`안에 담아두겠다. `async`, `await`키워드를 사용하지 않았기 때문에 아직 기다리지 않는다. 그리고 화면이 사라지는 경우 컨트롤러를 지워주기 위해 `dispose`도 작성해준다.
```dart
  CameraController _controller;
  Future<void> _initializeControllerFuture;

  @override
  void initState() {
    super.initState();
    _controller = CameraController(
      widget.camera,
      ResolutionPreset.medium,
    );

    _initializeControllerFuture = _controller.initialize();
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
```