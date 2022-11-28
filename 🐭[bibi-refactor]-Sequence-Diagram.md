# 🐭[bibi refactor] Sequence Diagram

## 1. GitHub OAuth 로그인

### i) 첫 로그인인 경우

![https://user-images.githubusercontent.com/67407678/196613357-d78d2bca-1da0-4871-b140-3cf7729523e1.png](https://user-images.githubusercontent.com/67407678/196613357-d78d2bca-1da0-4871-b140-3cf7729523e1.png)

1. 앱 첫 실행 시 토큰 확인 - 없다면 로그인 화면이 나타남
2. 사용자가 로그인 버튼 눌러 로그인 요청
3. 스토리지에서 필요한 client id와 scope를 가져와 요청 url 생성
4. (모델) 해당 url을 통해 oauth 로그인 웹 페이지로 이동시킨 후, delegate를 통해 AppCoordinator로 돌아감. 현재 화면은 pop처리.
5. 사용자는 웹 페이지에서 oauth login 권한을 승인함
6. 권한을 승인했다면 앱으로 돌아올 때 url에 code를 포함함
7. AppDelegate에서 code를 가지고 액세스토큰을 요청함 (OauthService)
8. 앱에 액세스토큰이 있는지 확인하고, 있다면 ReposViewController를 새로 만들어 띄움

### ii) 첫 로그인이 아닌 경우

1. 앱 첫 실행 시 토큰 확인 - 있다면 저장소 목록을 첫 화면으로 띄움
2. 이후 절차는 2. Repository 조회 와 같다.

## 2. Repository 조회

![https://user-images.githubusercontent.com/67407678/196613388-71e8c63a-7ed6-45a3-a6d7-99bc6173282b.png](https://user-images.githubusercontent.com/67407678/196613388-71e8c63a-7ed6-45a3-a6d7-99bc6173282b.png)

1. ReposCoordinator가 AppCoordinator로부터 ReposView를 띄우라는 호출을 받음
2. ReposCoordinator는 필요한 재료들을 넣어 ReposViewController를 만듦
3. ReposViewController는 viewDidLoad 시점에 모델을 통헤 저장소 데이터를 요청함
4. ReposModel은 가진 environment의 메서드로 저장소 목록 데이터 API요청을 보내고, 성공 시 저장소 목록 반환
5. 모델은 자신이 가진 저장소 데이터 목록이 변경되었을 때 미리 바인딩된 클로저를 실행
(바인딩된 클로저 = ReposViewController의 테이블뷰 리로드)

## 3. Repository별 Issue 조회

![https://user-images.githubusercontent.com/67407678/196613435-5445f238-426e-4286-9301-cc5f1378cac5.png](https://user-images.githubusercontent.com/67407678/196613435-5445f238-426e-4286-9301-cc5f1378cac5.png)

1. ReposView에서 저장소 하나를 선택한다
ReposModel에서 선택한 repo의 indexPath를 통해 Repos객체를 찾아온다
2. Repos cell의 delegate를 통해 선택한 Repos를 가지고 AppCoordinator로 돌아간다
3. AppCoordinator를 통해 IssueCoordinator를 생성, start
4. IssueCoordinator에서 필요한 재료를 넣어 IssueViewController를 생성
5. IssueViewController의 viewDidLoad에서 필요한 issue 데이터를 모델에 요청
6. IssueModel에서 선택한 Repo에 대한 issue API요청을 보냄
7. (응답 성공 시) 받아온 이슈 목록을 가지고 IssueView 테이블뷰에 뿌리기

## 4. 새 Issue 생성

![https://user-images.githubusercontent.com/67407678/196613473-5592a517-a3fe-4f59-b1f0-e488655a83c7.png](https://user-images.githubusercontent.com/67407678/196613473-5592a517-a3fe-4f59-b1f0-e488655a83c7.png)

1. IssueView에서 +버튼을 눌러 새 이슈를 생성할 수 있다.
2. 새 이슈 생성 버튼 클릭 시 delegate를 통해 IssueCoordinator를 거쳐 AppCoordinator로 돌아간다.
3. AppCoordinator에서 NewIssueCoordinator를 생성한다.
4. NewIssueCoordinator에서 필요한 재료를 넣어 NewIssueViewController를 생성하고 push한다.
5. NewIssueView를 띄워 새 이슈에 필요한 제목과 내용을 작성한다.
6. 새 이슈에 등록할 label, milestone, assignee를 선택하면 OptionSelectView를 보여준다. (4-1)
7. 저장 버튼을 누르면 작성된 제목/내용, label, milestone, assignee와 선택된 repo를 가지고 이슈 생성 API요청을 보낸다.
8. 이슈 생성 요청을 보낸 후 이슈 조회 요청을 보낸다. 조회된 이슈 목록에 새 이슈가 생성되었는지 확인한다.
제목을 기준으로 판별한다. 새 이슈가 생성되었다면 이전 화면인 IssueView로 돌아가 새 이슈를 포함한 이슈목록을 보여준다.
새 이슈가 아직 생성되지 않았다면, 현재 화면의 저장 버튼 위에 indicator를 띄우며
일정 시간 간격을 두고 새 이슈가 생성될 때까지 이슈 조회 요청을 반복해 보낸다.

## 4-1. 새 이슈 생성 - label, milestone, assignee 선택

![https://user-images.githubusercontent.com/67407678/196613500-255b23c8-8948-44d6-b60e-8263c9eb8e5d.png](https://user-images.githubusercontent.com/67407678/196613500-255b23c8-8948-44d6-b60e-8263c9eb8e5d.png)

repo에 생성되어 있는 label, milestone, assignee에서 선택해야 하므로,
먼저 존재하는 옵션들을 조회해 보여준 후 선택할 수 있게 한다.

1. OptionSelectView에서 추가옵션 항목의 label / milestone / assignee 를 선택한다
2. delegate를 통해 AppCoordinator로 돌아간다.
3. AppCoordinator에서 OptionSelectCoordinator를 만들고 start한다
4. OptionSelectCoordinator에서 OptionSelectViewController를 만들고 push한다
5. viewDidLoad에서 선택된 repos를 가지고 repos에 존재하는 label / milestone / assignee 목록 조회 API 요청을 보낸다.
6. (응답 성공 시) 받아온 label / milestone / assignee 목록을 가지고 OptionSelectView의 테이블뷰에 뿌려준다.