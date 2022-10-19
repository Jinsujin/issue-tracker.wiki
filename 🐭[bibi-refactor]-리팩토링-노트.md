🗃 이 문서는 IssueTracker 프로젝트에 새로운 패턴을 적용하고 아키텍처를 변경하는 과정을 담고 있습니다.
# Environment 사용

> Environment : 의존성을 관리하는 객체

어떤 객체의 생성자에서 필요한 의존성을 주입해준다

- AppEnvironment : appdelegate에 필요한 token 관리
- RepoEnvironment : ReposModel에 필요한 환경 (IssueService의 함수 일부) 관리
    - 클로저를 활용해 사용하는 IssueService 내의 함수만 ReposModel 생성자에 주입해 준다. (environment)

# DIContainer
# Coordinator
