# Common Ground Rule
## Contents
- [Git Branching Model](#git-branching-model)
- [Commit Convention](#commit-convention)
- [Issue Management](#issue-management)
- [CI Tool](#ci-tool)
- [Wiki](#wiki)
- [Daily Scrum](#daily-scrum)
- [Sprint Planning Meeting](#sprint-planning-meeting)
- [Weekly Review](#weekly-review)
- [What about Weekend?](#what-about-weekend)

<br>

#### Git Branching Model
![image (2)](https://user-images.githubusercontent.com/54564170/99217745-29c67780-281c-11eb-9fc9-43a3909791c0.png)

<br>

#### Commit Convention


| Folder 구분 | 설명                         |
| ----------- | ---------------------------- |
| [FE]        | Frontend                     |
| [BE]        | Backend                     |
| [iOS]       | iOS Swift |

| 타입     | 설명                                              |
| -------- | ------------------------------------------------- |
| Feat     | 새로운 기능 추가(CSS 포함)                        |
| Fix      | 버그 수정                                         |
| Docs     | 문서 수정                                         |
| Refactor | 코드 리팩토링                                     |
| Style    | 코드 포맷팅 (코드 변경이 없는 경우)(줄바꿈, 오타) |
| Test     | 테스트 코드 작성                                  |
| Chore    | 소스 코드를 건들지 않는 작업(빌드 업무 수정)      |

- e.g
```
[FE] Feat: 기능 추가

어떤 기능을 어떻게 구현(단순한 커밋시 생략 가능)

#100(이슈 번호)
```
<br>

#### Issue Management
- 주 단위로 매주 월요일에 생성합니다.
- Commit Footer에 관련 이슈 태그 (e.g. #100)를 작성합니다.
- 그 외 상세사항은 Web, iOS팀끼리 조정합니다.

<br>

#### CI Tool
- Web, iOS팀끼리 각 각 조율합니다.

<br>

#### Wiki
- API Documents를 작성합니다.
- 매주 첫날 회의록을 작성합니다.
- 매일매일 Daily Scrum History를 기록합니다.
- 매주 마지막날 회고록을 작성합니다.

<br>

#### Daily Scrum
* 했던일, 할 일, 당면한 이슈 공유
    * 스크럼 마스터🕵️‍♀️는 팀원들이 당면한 이슈를 파악하고 해결에 집중
* 마일스톤 체크 및 진행사항 파악 
* 10-15분안에 빠르게 진행하자. 코드나 질문공유는 스크럼이 끝난뒤에 
* 고생한 팀원에게 서로 박수👏

<br>

#### Sprint Planning Meeting
* 매주 월요일 오전에 진행됩니다.
* 매주 스크럼 마스터를 정합니다.
(🕵️‍♀️ : 스크럼 진행, Projects 및 Issue관리, 스크럼 기록)
* 기획서를 바탕으로 작업의 단위를 페이지별로 분리하여 BACKLOG를 작성합니다.
* BACKLOG를 기반으로 일주일동안 작업해야 할 단위와 역할을 분배합니다.
이때의 작업은 설계, 구축, 통합, 테스트 시행을 포함합니다.(이슈로 작성)
* 작업의 우선순위를 고려하여 구체적인 계획을 설정합니다.
* 이 과정에서 별도의 학습이 필요한 개념이 무엇인지 정리합니다.
* 스프린트의 골🏈을 확정합니다.

<br>

#### Weekly Review 
- 스크럼 마스터🕵️‍♀️가 진행합니다.    
- 스크럼 방법, 프로세스에 대한 개선점에 대해 논의합니다.    
- 1시간 내로 끝내는 것을 목표로 합니다.    

>진행 순서
1. 잘한 점, 아쉬웠던 점 서로 공유하고 격려합니다다. (충분한 칭찬!)
2. 아쉬웠던 부분의 문제를 구체화하고 개선점을 도출합니다.
3. 다음 스프린트에 적용할 개선점을 3개 이상 선정하여 다음 계획에 적용합니다.

<br>

#### What about Weekend
- 주말엔 반드시 개발하지 않아도 OK. 충분히 휴식을 취합시다.🛌    
- 단 버그수정, 리팩토링과 같은 작업은 권장합니다. (필수는 아님!)    
- 한주동안 알게된 기술들을 정리해서 WIKI에 작성해도 GOOD👍    
