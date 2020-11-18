ToDo
- 사용하는 이유는 무엇인가
- AutoLayout을 무엇으로 대체할 수 있는가
  - 내부는 AutoLayout으로 구성되어있지만 개발자가 이를 다룰 필요는 없다 -> 조금 더 알아보자
- StoryBoard와 비교하여 전체적인 구조는 어떻게 바뀌어야하는가
  - ContentView가가 VC를 대체하여, MVC -> MV패턴으로 변화, 테스트코드 어떻게 할지 생각
- 한 스크롤뷰안에 여러유형의 레이아웃이 있을 때 UIKit의 CompositionalLayout을 대체할 수 있는가
  - [해킹스위프트](https://www.hackingwithswift.com/articles/221/whats-new-in-swiftui-for-ios-14)를 참고하면 SwiftUI 2.0부터는 CollectionView를 대체할 Grid 등 여러가지가 나왔지만 아직  CompositionalLayout를 대체할 수 없다 -> Grid를 조합 vs UIKit을 같이 쓰는거도 고려
- 뷰에서 일어나는 이벤트를 어떤식으로 처리해야 하는가
- 배포할때는 preview 코드를 지워야 하는가