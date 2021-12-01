### 형태
```swift
alert(title: String,
      message: String,
      success: ((UIAlertAction) -> Void)? = nil,
      failure: ((UIAlertAction) -> Void)? = nil) -> UIAlertController
```

### 내용
UIAlertController를 두개의 선택지(확인, 취소)로 만들 수 있는 Alert이며 `.alert` 형식입니다.<br>
성공 이후 action과 취소 이후 action은 default로 아무것도 하지 않는 nil을 가지지만 원하는 경우 클로저를 삽입하여도 괜찮을 것 같습니다!

### 스크린샷
[simpleAlert](https://github.com/boostcampwm-2021/iOS01-Booster/wiki/UIAlertController.simpleAlert)과 동일