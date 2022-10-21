> 🗃 이 문서는 IssueTracker 프로젝트에 새로운 패턴을 적용하고 아키텍처를 변경하는 과정을 담고 있습니다.

# Environment

> Environment : 의존성을 관리하는 객체

## Environment란?
객체를 생성할 때, 그 객체가 필요로 하는 의존성을 주입해 준다.
이 때 필요한 의존성이 객체 전체가 아니라 그 객체의 메서드 일부라면,
주입하는 것도 객체 전체가 아니라 메서드 일부여야 할 것이다.
그래서 '특정 객체가 필요로 하는 환경'이라는 의미로 나름대로 해석하여 Environment를 이해했다.



## 사용 배경
> [관련 PR](https://github.com/codesquad-members-2022/issue-tracker/pull/243)
Environment 사용 전에는 의존성 주입에 필요한 요소들이 모두 분리되어 있거나, 다른 객체 내의 요소로 존재해 객체 생성 과정이 매우 복잡했다.
예를 들어,
1. 이슈 목록들을 보여주는 IssueViewController에서 필요한 메서드가 IssueService의 메서드 중 1개뿐인데, 그 메서드를 사용하기 위해 IssueModel에게 IssueService객체 전체를 넘기는 상황 발생
2. 객체 생성 및 관리를 담당하는 Container가 AppDelegate에만 존재해, Container사용을 위해 AppDelegate를 오브젝트화하여 접근하는 상황 발생
...와 같은 혼란스러운 상황이 생겼다.

1차적으로 생각한 해결방안은 "IssueService에 너무 많은 메서드가 있어서 그러니, 각 뷰 컨트롤러에 필요한 메서드들로 서비스 객체를 또 나눠야겠다" 고 생각했다.
하지만 서비스를 나누는 것 만으로는 두 번째 상황이 해결되지 않을 것이고, "모델이라는 객체가 필요로 하는 것은 IssueService가 아니라 IssueService에 있는 메서드 일부이다. 그러니 객체 전체가 아니라 객체에 필요한 행동만을 전달해 주면 되지 않겠나?" 라는 리뷰어님의 조언을 듣고 Environment를 사용하기로 도전해 보았다.

## 적용 과정
![Environment](https://user-images.githubusercontent.com/67407678/197100314-5ea903e8-53b9-453d-84e3-650fa3903a3d.png)
Environment는 특정 객체에 필요한 의존성을 관리한다.
- ContainerEnvironment : Container에 필요한 환경 관리 - UserDefaults, OAuthService, IssueService ... 
- ReposModelEnvironment : ReposModel에 필요한 환경 (IssueService의 함수 일부) 관리
  - 사용하는 IssueService 내의 함수만 클로저로 받고, 이 Environment를 ReposModel의 생성자에 주입해 준다.






# DIContainer
# Coordinator
