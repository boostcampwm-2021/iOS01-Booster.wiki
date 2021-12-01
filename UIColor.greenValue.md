## greenValue<br>
### 형태
`var greenValue: CGFloat`<br>

### 내용
UIColor의 값 중 green에 해당하는 값을 CGFloat로 반환합니다.<br>

### 구현 내용
```swift
var greenValue: CGFloat {
   return CIColor(color: self).green
}
```
