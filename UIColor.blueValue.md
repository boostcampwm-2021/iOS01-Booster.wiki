## blueValue<br>
### 형태
`var blueValue: CGFloat`<br>

### 내용
UIColor의 값 중 blue에 해당하는 값을 CGFloat로 반환합니다.<br>

### 구현 내용
```swift
var blueValue: CGFloat {
   return CIColor(color: self).blue
}
```
