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