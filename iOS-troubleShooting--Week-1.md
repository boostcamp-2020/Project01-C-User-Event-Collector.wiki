# iOS 문제 해결 과정 Week 1



## **2020/11/16(월)**

#### Code convention

- [Swift Lint](https://github.com/realm/SwiftLint) 를 이용합니다.

  협업에서 서로간의 코드 이해를 돕기 위해 Lint를 사용하여 Code convention을 맞췄습니다.



#### Task List 양식

- 구글 스프레드 시트를 이용

  일정에 따른 진행 속도를 맞추기 위해 한눈에 보기 쉬운  구글 스프레드 시트를 활용하였습니다.

```yml
disabled_rules:
- trailing_whitespace
- identifier_name
included:
excluded:
- Pods
- MiniVIBETests

```

불필요한 Lint는 disable 해주었습니다.

- trailing_whitespace
  - Xcode 설정과 맞지 않아 disable하였습니다.

- identifier_name
  - 변수명 3글자 이상만 허용하기 때문에 disable하였습니다.

#### SwiftUI vs Storyboard
- swift로 디자인 패턴을 구현하다 보면 테스트하기에 가장 유용한 디자인 패턴이 MVVM입니다 여기선 ViewModel과 View를 바인딩 해주어야는데 여기서 RxSwift가 사용됩니다. 하지만 apple에서 이를 대체할 framework인 Combine을 배포하였습니다. 이를 SwiftUI와 사용하게 되면 효율적인 구조와 비동기처리를 할 수 있다고 합니다.
- 지금까지 약 10년간 UIKit이 이용되어 왔고 SwiftUI는 아직 안전성이 검증이 되어있지 않습니다. 하지만 Performance, 가독성 등 장점이 뚜렷하고, 무엇보다 apple에서 밀고 있기 때문에 2~3년안에 major는 swiftUI로 바뀔것입니다. 따라서 SwiftUI를 이용하기로 했습니다.