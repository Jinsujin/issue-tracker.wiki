## 문제 정의

![Container를사용해ViewController만드는흐름](https://user-images.githubusercontent.com/12508578/176846670-6bfe723a-8430-40ad-8aae-9ae9c8ca1c16.png)


- ViewController 가 DIContainer 에게 화면 이동을 요청하기 위해서, DIContainer 인스턴스를 가지고 있는 AppDelegate 에게 접근할 필요가 있었다.
- AppDelegate 는 앱이 시작하고 끝날때까지 계속해서 살아있는 객체이므로, AppDelegate 에 직접 접근하는 것은 위험할 수 있다.

## 계획

ViewController 가 AppDelegate 에 직접 접근하지 않고, 다음화면을 생성하고 이동할 수 있도록 하기 위해 **Coordinator** 객체를 만든다.

- DIContainer를 사용해 화면이동을 하는 객체-**Coordinator** 를 구현한다
- **Coordinator 는** ViewController 에서 보내는 화면이동 요청을 받아서 화면 이동을 하는 객체이다

**IssueList** 화면에서 **NewIssue** 화면으로 이동하려고 한다. 이때의 화면 이동 흐름은 다음과 같다:

![Coordinator 를 사용해 화면이동을하는 흐름](https://user-images.githubusercontent.com/12508578/176846555-3f7ca4fd-ca97-477a-9637-0c99a2c5de4a.png)

1. **IssueList** 화면에서 delegate 를 통해 `다른화면이동(NewIssue)` 이벤트를 보낸다. 
    - 이때, 이벤트를 보낼 대상은 알지 못한다
2.  **Coordinator** 에서 `화면이동` 이벤트를 받는다. 
3. **Coordinator** 는 **DIContainer** 에게 이동할 화면에 대한 인스턴스 생성을 요청하고 받는다. 
4. **Coordinator** 는 현재 화면을 `NewIssue` 로 변경한다