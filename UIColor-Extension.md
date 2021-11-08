### 형태
``` swift
static let
```
형식을 기본으로 취하고 기본적으로 `UIColor Type`입니다.<br><br>
``` swift
{
        guard let colorName = UIColor(named: "ColorName") else { return UIColor.someColor }
        return colorName
}()
```
이러한 형식으로 Optional Casting을 진행하고 전역 변수로 사용가능합니다.

### 내용
Asset에서 존재하는 색상을 코드로 사용가능하게 만들었습니다.

