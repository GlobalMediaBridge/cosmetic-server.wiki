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

## 카메라 기본 구성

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

화면을 나타내주는 `build`에서 컨트롤러의 시작을 기다린 후 위젯을 생성하기위해서 `FutureBuilder`를 사용한다. 기다릴 것을 `future`로 전달하고 기다림이 끝난 뒤 만들 위젯을 `builder`로 전달해주면된다.
```dart
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Take a picture')),
      body: FutureBuilder<void>(
        future: _initializeControllerFuture,
        builder: (context, snapshot) {
          if (snapshot.connectionState == ConnectionState.done) {
            return CameraPreview(_controller);
          } else {
            return Center(child: CircularProgressIndicator());
          }
        },
      )
    );
  }
```
위 코드는 다음과 같다.
1. `_initializeControllerFuture`를 기다려서 완료가 되면 그 값을 `builder`에 `snapshot`으로 전달한다.
2. `snapshot`의 연결상태가 done인경우 `CameraPreview`를 보여준다.
3. 연결상태가 done이 아니면 중심에 `CircularProgressIndicator`를 보여준다.
`CameraPreview`는 카메라를 찍고 있을 때 카메라가 보고 있는 화면을 사용자에게 미리 보여주기 위한 위젯이다. 해당 위젯에는 카메라 컨트롤러가 필요하다.

## 이미지 촬영
이미지 촬영을 위해 우선 촬영버튼을 만들어준다. `MaterialApp`을 사용하기 때문에 간단하게 `FloatingActionButton`을 이용하도록 한다. `Scaffold`안에 만들어주도록한다.
```dart
    Scaffold(
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.camera_alt),
        onPressed: () { },
      ),
      floatingActionButtonLocation: FloatingActionButtonLocation.centerFloat,
    );
```
`MaterialApp`에서 제공하는 카메라 아이콘을 사용하고 버튼의 위치를 중앙으로 옮겨주었다. 버튼을 눌렀을 때 실행될 `onPressed` 부분에서 이미지를 임시로 저장하도록 한다. 사진을 찍고 저장하는 일은 오래걸리는 일이기 때문에 `async`와 `await`을 이용해 기다려주도록 한다. 또한 오류가 쉽게 발생할 수 있기 때문에 `try`안에서 작성하고 오류가 생기면 `catch`하도록 한다.
```dart
        onPressed: () {
          try {
            await _initializeControllerFuture;

            final path = join(
              (await getTemporaryDirectory()).path,
              '${DateTime.now()}.png',
            );

            await _controller.takePicture(path);

          } catch (e) {
            // If an error occurs, log the error to the console.
            print(e);
          }
        },
```
위 코드는 다음과 같다.
1. 카메라 컨트롤러를 실행해준다.
2. 임시로 저장할 공간을 얻어서 현재 시간을 제목으로 png 파일을 만들어서 path에 기억시킨다.
3. 컨트롤러로 `takePicture`함수를 실행시켜 촬영하고 얻은 이미지를 path의 위치에 저장한다.
4. 오류가 발생하면 출력한다.

## 촬영된 이미지 보여주기
`path`위치에 저장된 이미지를 보여주기 위해 새로운 페이지를 만든다. 단순히 보여주기만 하면 되기 때문에 상태가 없는 위젯으로 만들어준다. visual studio code를 사용한다면 `stl` 키워드로 쉽게 작성할 수 있다.
```dart
class DisplayPictureScreen extends StatelessWidget {
  final String imagePath;

  const DisplayPictureScreen({Key key, this.imagePath}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Display the Picture')),
      body: Image.file(File(imagePath)),
    );
  }
}
```
`imagePath`라는 곳으로 파일 위치를 넘겨받아서 보여주는 화면이다. 이제 촬영해서 이미지 저장이 끝나면 새로운 페이지를 보여주기 위해 `onPressed`의 `takePicture`함수 아래에 코드를 작성해준다.
```dart
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => DisplayPictureScreen(imagePath: path),
              ),
            );
```

## 실행 화면
![실행](https://i.imgur.com/rDCIxpo.gif)       ![촬영](https://i.imgur.com/Azqqzgv.gif)
