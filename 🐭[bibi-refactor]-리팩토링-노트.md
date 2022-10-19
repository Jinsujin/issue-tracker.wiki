> 🗃 이 문서는 IssueTracker 프로젝트에 새로운 패턴을 적용하고 아키텍처를 변경하는 과정을 담고 있습니다.
# Environment

> Environment : 의존성을 관리하는 객체

## 왜 쓰게 되었나?
객체를 생성할 때 그 객체가 필요로 하는 의존성을 주입해 준다.
이 때 필요한 의존성이 객체 전체가 아니라 그 객체의 메서드 일부라면,
주입하는 것도 객체 전체가 아니라 메서드 일부여야 할 것이다.
의존성을 '특정 객체가 필요로 하는 환경'이라는 의미로 나름대로 해석해 Environment를 이해했다.

사용 배경은 

- AppEnvironment : appdelegate에 필요한 token 관리
- RepoEnvironment : ReposModel에 필요한 환경 (IssueService의 함수 일부) 관리
    - 클로저를 활용해 사용하는 IssueService 내의 함수만 ReposModel 생성자에 주입해 준다. (environment)

# DIContainer
# Coordinator
