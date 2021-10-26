## 커밋 컨벤션

**커밋 메세지 룰 (대괄호 없고, 소문자)**
> `prefix: ~~~`
KEYWORD 목록
- `add:` 기능 및 코드의 추가가 있을 때 사용합니다. add:
- `fix:` 올바르지 않은 동작을 고친 경우에 사용합니다.
- `delete:` 코드의 삭제가 있을 때 사용합니다.
- `refac:` 코드의 '재건축'이 있을 때 사용합니다. (결과는 같게, 코드는 다시 짜기)
- `setting:` 프로젝트의 설정에 관련된 사항이 있을 때 사용합니다. → 리더 전용 👑
- `docs:` readme와 관련된 문서 작성 및 수정이 있을 때 사용합니다.

## 코드 컨벤션(Swift Lint)

[GitHub - StyleShare/swift-style-guide: StyleShare에서 작성한 Swift 한국어 스타일 가이드](https://github.com/StyleShare/swift-style-guide#%EB%B3%80%EC%88%98)

축약어 지양(btn, img 금지!)
한줄 길이 제한: Swift Lint Default 설정을 따름

```swift
/* 컨벤션 템플릿 */
(열려있는 순서) 사이사이 띄어쓰기
static
internal
private
let 
var
computed property

// MARK: - Enum

// MARK: - @IBOutlet

// MARK: - Variables

// MARK: - Subscript

// MARK: - viewDidLoad or init

// MARK: - @IBActions

// MARK: - @objc

// MARK: - functions

```

## 타깃 버젼 (비동기 부분)

***맞춰서 정하자~!***

1. 원론의 달인의 되겠다(클로저, @escaping,  노티피케이션 센터, operation queue)
2. iOS12 이지만 rx
3. Combine(모두는 아니지만 일부라도) + compositional, diffable + (클로저, @escaping,  노티피케이션 센터, operation queue))

## 라이브러리

## 아키텍쳐

![](https://i.imgur.com/jjvuLwV.png)


## 화면(UI)

Storyboard + Storyboard Reference를 활용 + Xib