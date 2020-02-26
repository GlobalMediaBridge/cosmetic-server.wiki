플루터에서 카메라를 사용하는 또 다른 방법이 있다.

`image_picker` 플러그인을 사용하는 것이다.

이 플러그인은 앱 내부에서 카메라를 사용하는 것이 아닌 기기 자체의 카메라 앱에 연결만 해주게 된다.

[image_picker](https://pub.dev/packages/image_picker) 에서 버전을 확인하고 `pubspec.yaml` 에 추가해준다.

```yaml

dependencies:

  image_picker: ^0.6.3+4
```

`image_picker`를 사용하면 카메라, 갤러리에서 이미지를 불러올 수 있다. 불러온 이미지는 변경될 수 있는 값이기 때문에 `StatefulWidget`을 만들어준다.