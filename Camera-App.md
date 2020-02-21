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