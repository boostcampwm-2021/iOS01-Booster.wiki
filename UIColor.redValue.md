## redValue<br>
### 형태
`var redValue: CGFloat`<br>

### 내용
UIColor의 값 중 red에 해당하는 값을 CGFloat로 반환합니다.<br>

### 구현 내용
```swift
var redValue: CGFloat {
   return CIColor(color: self).red
}
```
