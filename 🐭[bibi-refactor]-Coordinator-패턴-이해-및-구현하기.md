원본 문서 : [노션](https://bibi6666667.notion.site/2a52face9cac490b906403e0cbe90806)



이 글은 아래의 세 문서를 참고해 작성되었습니다.

[[Coordinator Pattern](https://zeddios.medium.com/coordinator-pattern-bf4a1bc46930)](https://zeddios.medium.com/coordinator-pattern-bf4a1bc46930)

[[How to use the coordinator pattern in iOS apps](https://www.hackingwithswift.com/articles/71/how-to-use-the-coordinator-pattern-in-ios-apps)](https://www.hackingwithswift.com/articles/71/how-to-use-the-coordinator-pattern-in-ios-apps)

[[Advanced coordinators in iOS](https://www.hackingwithswift.com/articles/175/advanced-coordinator-pattern-tutorial-ios)](https://www.hackingwithswift.com/articles/175/advanced-coordinator-pattern-tutorial-ios)

아래의 두 문서는 조악하게나마 번역을 해 두었으니 혹시 필요하신 분 참고하세요.

- [[How to use the coordinator pattern in iOS apps 해석 및 정리](https://bibi6666667.tistory.com/450)](https://bibi6666667.tistory.com/450)
- [[Advanced coordinators in iOS 해석 및 정리](https://bibi6666667.tistory.com/451)](https://bibi6666667.tistory.com/451)

---

# Coordinator (코디네이터)란?

Coordinator는 coordinate(조정하다)라는 동사의 의미를 담고 있습니다.

코디네이터는 뷰 컨트롤러들을 모으고 관리하는 역할을 하는 객체입니다.

코디네이터 패턴은 앱의 flow 관리를 쉽게 해 주고, massive view controller를 가볍게 해 주는 패턴입니다.

# Coordinator를 왜 사용하는가?

iOS 개발자라면 여러 번 작성했을 코드를 먼저 살펴봅시다.

```swift
// HomeViewController.swift

func loginButtonTapped() {
		let vc = LoginViewController()
		vc.title = "Login"
    navigationController?.pushViewController(vc, animated: true)
}
```

홈 화면에서 로그인 버튼이 눌리면, 로그인 화면으로 전환하는 동작을 수행하는 간단한 코드입니다.

- 홈 뷰 컨트롤러가 로그인 뷰 컨트롤러를..
    - 생성하고(`LoginViewController()`),
    - 구성하고(`vc.title = "Login"`),
    - 표시하고(`navigationController?.pushViewController(vc, animated: true)`) 있습니다.

## 위 코드의 문제점

위와 같은 코드는 뷰 컨트롤러 간에 강한 결합을 형성한다는 문제가 있습니다.

- 뷰 컨트롤러 간의 연결을 하드코딩한다.
    - 어떤 뷰가 어떤 뷰 컨트롤러로부터 띄워진 것인지 일일이 찾아 보아야 합니다.
- 뷰 컨트롤러 재사용이 어렵다.
    - 같은 뷰 컨트롤러가 또 필요할 때 마다 위와 같은 생성, 구성, 표시 과정을 반복해야 합니다.
    - 코드 복사붙여넣기가 일어나기 쉬운 환경입니다.
- 하위 뷰 컨트롤러가 상위 뷰 컨트롤러에 접근 후 지시하고 있다.
    - 위 예시로 설명하자면, HomeViewController가 자신의 상위 뷰 컨트롤러인 navigationController에게 LoginViewController를 표시하라고(push)하고 있습니다.
    - 상위 뷰 컨트롤러가 하위 뷰 컨트롤러를 관리해야 하는데, 이와는 반대로 하위 뷰 컨트롤러가 상위 뷰 컨트롤러에 접근 및 지시해야만 하는 상황은 바람직하지 않다고 할 수 있습니다.

Coordinator 패턴은 이러한 문제를 해결하기 위해 탄생했습니다.

## Coordinator의 장점

- 뷰 컨트롤러들의 연결을 끊는다.
    - 각각의 뷰 컨트롤러가 자신의 전후 흐름을 알지 못하게 한다.
- 앱의 흐름(flow)을 제어한다.
    - flow logic을 뷰 컨트롤러로부터 분리한다.
    - 코디네이터가 flow logic을 관리하며, 뷰는 코디네이터를 통해서만 소통한다.
    - 화면 순서가 바뀌더라도 코디네이터만 확인하면 되므로 수정이 용이하다.
- 뷰 컨트롤러가 ‘뷰와 모델 바인딩’이라는 목표에만 집중할 수 있게 해 준다.
- 뷰 컨트롤러 재사용이 용이하다.
    - 어떤 뷰가 여러 번 반복적으로 필요하면 여러 번 생성하는 대신 코디네이터의 동일 메서드를 반복 호출하면 된다.
    - 뷰 컨트롤러 생성 코드가 프로젝트 여기저기에 남발되는 것을 막을 수 있다.
- 앱의 동작이 투명해진다.
    - UIViewController는 `viewDidLoad()`와 같이 UIKit으로부터 호출될 때까지 기다리거나, 정해진 흐름을 따라야 한다.
    - 반면 코디네이터는 개발자가 완전히 제어할 수 있는 객체로, 관리가 상대적으로 쉽다.

# Coordinator 의 구조와 동작

앱의 규모가 작은 경우 코디네이터 1개만으로도 뷰컨트롤러들을 관리할 수 있습니다.

앱의 규모가 커지면 부모 코디네이터와 자식 코디네이터로 역할을 분리할 수 있습니다.

✅ 이 글에서는 앱의 크기가 크다고 가정하고, 부모 코디네이터(AppCoordinator)와 자식 코디네이터를 모두 갖는 패턴을 설명합니다.

## AppCoordinator (부모 코디네이터 / 상위 코디네이터)

부모 코디네이터. 코디네이터를 관리하는 코디네이터.

- 앱의 전체 흐름을 관리하는 상위 수준의 코디네이터이다.
    - 화면을 전환하는 메서드들을 가지고 있다.
- 자식 코디네이터를 생성하고 관리한다.
- 자식 코디네이터로부터 흐름 전환에 대한 요청을 받으면, 다른 곳으로 흐름을 이어 준다.

### AppCoordinator? MainCoordinator?

- 상위 코디네이터를 MainCoordinator라고 하는 경우도 있습니다. 자식 코디네이터가 없는 경우 이렇게 이름을 붙이는 것 같습니다.
- 코디네이터 패턴을 만든 [[Khanlow의 블로그](https://khanlou.com/tag/advanced-coordinators/)](https://khanlou.com/tag/advanced-coordinators/)에서, 자식 코디네이터가 있는 경우에는 상위 코디네이터를 AppCoordinator라고 지칭하는 것 같습니다. 이 글에은 그러한 경우를 다루고 있으므로 AppCoordinator라고 표현하겠습니다.

## Child Cooridnators (자식 코디네이터 / 하위 코디네이터)

- 자식 코디네이터들은 각각 다른 기능과 책임을 맡는다.
    - 앱의 기능을 작게 나누어 재사용이  쉬워진다.
- 자신이 담당한 뷰 컨트롤러를 생성하고 흐름을 관리한다.
    - 보통 자신이 담당한 뷰 컨트롤러의 이름을 따서 코디네이터 이름을 짓는 것 같습니다.
    - ex. `HomeViewController` ← `HomeCoordinator`가 관리
- 자신의 흐름이 끝났을 때, 부모 코디네이터에게 이를 알린다.
- 

# Coordinator 사용 전후 비교

도표로 간단히 그려보자면 코디네이터 사용 전과 후는 다음과 같이 비교할 수 있습니다.

홈 화면, 로그인 화면, 마이페이지 화면이 있는 간단한 앱을 생각해 봅시다.

## 코디네이터 사용 전

![https://user-images.githubusercontent.com/67407678/203829095-99188651-09da-4957-ac65-19cf4ec9530c.png](https://user-images.githubusercontent.com/67407678/203829095-99188651-09da-4957-ac65-19cf4ec9530c.png)

여러 개의 뷰 컨트롤러들 사이에 직접적인 연결이 존재하는 모습입니다.

- 로그인 화면에서 “홈”버튼을 눌렀을 때, 홈 화면을 띄워야 한다고 가정해 봅시다.
    - LoginViewController에서 홈 버튼을 눌렀을 때 함수가 호출되고,
    - 그 함수에서 HomeViewController를 생성 후 push해야 할 것입니다.
- 이번엔 마이페이지 화면에서도 “홈”버튼을 눌렀을 때, 홈 화면을 띄워야 한다고 가정해 봅시다.
    - MyPageViewController에서도 홈 버튼을 눌렀을 때 함수가 호출되고,
    - 그 함수에서 HomeViewController를 생성 후 push해야 할 것입니다.

이처럼 화면이 3개밖에 없는 간단한 상황인데도 HomeViewController를 생성하는 코드가 두 군데나 생기게 됩니다.

만약 다른 화면이 더 추가되고, 그 화면에서 홈 화면으로 돌아가야 할 때도 중복 코드가 계속해서 생기게 됩니다.

## 코디네이터 사용 후

![https://user-images.githubusercontent.com/67407678/203829214-1e9b8301-b3d3-4839-8229-f6726af5a7bb.png](https://user-images.githubusercontent.com/67407678/203829214-1e9b8301-b3d3-4839-8229-f6726af5a7bb.png)

코디네이터 패턴을 적용한 후의 모습입니다.

- 먼저 가장 큰 차이점은 “뷰 컨트롤러들 간의 연결” 이 없어진 것입니다.
    - 코디네이터가 없을 때는 자기들끼리 무분별하게 소통하던 뷰컨트롤러들이 이제 자신의 전용 코디네이터를 통해서만 소통하고 있습니다.
- 각 객체의 소통 대상과 방식이 정해져 있습니다.
    - 최상위 코디네이터(=부모 코디네이터)는 자식 코디네이터들을, 자식 코디네이터들은 뷰컨트롤러들을 관리합니다.
    - 뷰 컨트롤러는 자신의 코디네이터(자식 코디네이터)와 소통합니다.
        - 뷰 컨트롤러를 생성하려면 담당 코디네이터를 통해 생성해야만 하며, 코디네이터 이외의 지점에서 생성되어서는 안 됩니다.
    - 자식 코디네이터들은 부모 코디네이터의 지시를 받아 담당 뷰 컨트롤러를 관리합니다.

# Coordinator 구현

이제 설명은 마치고 실제 코드를 보며 구현해 봅시다.

예제 프로젝트인 CoordinatorPractice는 다음과 같이 동작합니다.

![https://user-images.githubusercontent.com/67407678/203829373-74d4472e-2bc7-4652-afea-db372af523aa.png](https://user-images.githubusercontent.com/67407678/203829373-74d4472e-2bc7-4652-afea-db372af523aa.png)

CoordinatorPractice의 구조는 다음과 같습니다.

![https://user-images.githubusercontent.com/67407678/203829410-e5662008-04ef-424f-ad5f-354725df426c.png](https://user-images.githubusercontent.com/67407678/203829410-e5662008-04ef-424f-ad5f-354725df426c.png)

## 1. Coordinator 프로토콜 만들기

가장 먼저, 부모 코디네이터(AppCoordinator)와 자식 코디네이터가 준수할 프로토콜을 만듭니다.

### Coordinator 프로토콜

```swift
import UIKit

protocol Coordinator: AnyObject {
    var childCoordinators: [Coordinator] { get set }
    var navigationController: UINavigationController { get set }
    
    func start()
}
```

- `childCoordinators` : 자식 코디네이터를 저장
    - 모든 코디네이터는 자신의 자식 코디네이터를 관리합니다.
- `navigationController` : 뷰컨트롤러를 보여줄 때 사용될 내비게이션 컨트롤러를 저장.
    - ☑️  내비게이션 바를 표시하지 않더라도, 내비게이션 컨트롤러를 사용하는 것이 뷰 컨트롤러를 보여주는 가장 쉬운 방법이다.
- `start()`: 해당 코디네이터가 제어권을 갖도록 하는 메서드. 완전히 만들고 준비되었을 때만 코디네이터를 활성화함.
- `AnyObject` : 클래스에서만 사용 가능한 프로토콜임을 명시

## 2. AppCoordinator(부모 코디네이터) 만들기

AppCoordinator는 부모 코디네이터로,

앱 실행과 동시에 앱에 대한 제어권을 갖는 첫 번째 코디네이터이다. 

자식 코디네이터까지 있는 경우, AppCoordinator라고 이름짓기도 한다.

### AppCoordinator

```swift
import Foundation
import UIKit

class AppCoordinator: NSObject, Coordinator, UINavigationControllerDelegate {
   
    var childCoordinators: [Coordinator] = [] // child coordinator가 할당 해제되는것을 방지하기 위해 사용
    var navigationController: UINavigationController
    
    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }
    
    func start() {
        navigationController.delegate = self
        showLoginViewController()
    }
    
    private func showHomeViewController() {
        // 자식 코디네이터를 만들고 제어권을 갖게 함(start 호출)
        let child = HomeCoordinator(navigationController: navigationController)
        childCoordinators.append(child)
        child.start()
        child.parentCoordinator = self
    }
    
    private func showLoginViewController() {
        // 자식 코디네이터를 만들고 제어권을 갖게 함(start 호출)
        let child = LoginCoordinator(navigationController: navigationController)
        childCoordinators.append(child)
        child.start()
        child.parentCoordinator = self
    }
    
    func didLoggedIn() {
        navigationController.popViewController(animated: true)
        showHomeViewController()
        print("로그인 -> 홈")
    }
    
    func didLoggedOut() {
        navigationController.popViewController(animated: true)
        print("홈 -> 로그인")
    }
    
}
```

- 해당 코디네이터가 다른 뷰컨들에 의해 공유될 것이기 때문에, struct보다 class로 선언
- Coordinator 프로토콜을 준수
- `start()` : ViewController 클래스의 인스턴스를 생성하고, navigationController에 push한다.
- `didLoggedIn()`, `didLoggedOut()` : 자식 코디네이터들이 화면 전환을 위해 AppCoordinator로부터 호출하는 메서드입니다.
    - 화면 전환 요청을 받으면 전환할 화면을 담당하는 자식 코디네이터들을 먼저 생성하고, 그 자식 코디네이터를 실행시킵니다 - `showHomeViewController()`, `showLoginViewController()` 참조

❓ AppCoordinator가 왜 NSObject를 상속하고 UINavigationControllerDelegate를 준수하나요?

❗️ 이 부분은 조금 어려운데, 바로 아래 단락에 나누어 설명해 두었습니다.

## 3. AppCoordinator에 UINavigationControllerDelegate 채택 후 `didShow()` 메서드 구현하기

이 작업은 **AppCoordinator가 내비게이션 컨트롤러와의 상호작용을 직접적으로 감지하도록 하는** 작업입니다.

AppCoordinator의 위 코드에 아래 메서드들을 추가해야 합니다.

❓ 왜 이 작업을 하나요?

❗️ “내비게이션 컨트롤러로부터 뒤로 이동하는 것을 AppCoordinator가 처리해 주기 위해서입니다”

- 내비게이션 바에서 뒤로 버튼을 누르면 뷰 컨트롤러가 pop됩니다.
- **뷰 컨트롤러가 사라지면 그 뷰 컨트롤러를 관리하던 자식 코디네이터도 더 이상 필요가 없으므로, childCoordinators 에서 지워 주어야 합니다.**
- 하지만 뒤로 가는 작업은 Coordinator에 의해 발동되지 않으므로 처리가 까다롭습니다.

❗️ 다행히 UINavigationControllerDelegate 프로토콜로 이러한 이벤트를 깔끔하게 모니터링 할 수 있습니다.

- 그럼 내비게이션 컨트롤러에서 직전 화면이 뭐였는지 어떻게 알 수 있나요??
    - 그걸 알기 위해 1. UINavigationControllerDelegate 를 채택해 2. 아래의 `navigationController(_ navigationController: UINavigationController, didShow viewController: UIViewController, animated: Bool)` 메서드를 사용합니다 - [[공식문서](https://developer.apple.com/documentation/uikit/uinavigationcontrollerdelegate/1621848-navigationcontroller)](https://developer.apple.com/documentation/uikit/uinavigationcontrollerdelegate/1621848-navigationcontroller)
    - 이 메서드는 내비게이션 컨트롤러가 뷰 컨트롤러의 뷰와 내비게이션 아이템 프로퍼티를 표시한 “이후”에 대리자(delegate)에게 알리는 메서드입니다.
    - 화면전환이 있었다면, push든 pop이든 관계없이 화면 전환 이후에 이 메서드가 호출됩니다.
- `NSObject` 를 상속하는 이유는, 이를 상속해야만 `UINavigationControllerDelegate` 프로토콜을 채택할 수 있기 때문입니다.

이제 뷰 컨트롤러가 보여질 때마다 내비게이션 컨트롤러가 AppCoordinator에게 알려 줄 것입니다!

```swift
// AppCoordinator.swift

    func navigationController(_ navigationController: UINavigationController, didShow viewController: UIViewController, animated: Bool) {
        
        print("viewControllers : \(navigationController.viewControllers)")
        print("childCoordinators : \(childCoordinators)")
        
        // 어떤 뷰컨트롤러로부터 이동해 왔는지 조회
        guard let fromViewController = navigationController.transitionCoordinator?.viewController(forKey: .from) else {
            return
        }

        // 해당 뷰컨트롤러가 뷰컨트롤러 배열에 존재하는지 확인. 만약 존재한다면, pop이 아닌 push를 한 것이므로 따로 처리할 작업은 없다.
        if navigationController.viewControllers.contains(fromViewController) {
            return
        }

        // 여기까지 도달했다면 해당 뷰컨트롤러가 뷰컨트롤러 배열에 존재하지 않는다는 것이며, 이는 pop이 되었음을 의미한다.
        // 따라서 어떤 뷰 컨트롤러가 pop되었는지 확인 후, 그 뷰컨트롤러를 관리하던 자식 코디네이터를 childCoordinators로부터 지워 주어야 한다.
        if let homeViewController = fromViewController as? HomeViewController {
            print("HomeVC의 코디네이터 삭제")
            childDidFinish(homeViewController.coordinator)
        }
        if let loginViewController = fromViewController as? LoginViewController {
            print("LoginVC의 코디네이터 삭제")
            childDidFinish(loginViewController.coordinator)
        }
        print("viewControllers : \(navigationController.viewControllers)")
        print("childCoordinators : \(childCoordinators)")
    }
    
    func childDidFinish(_ child: Coordinator?) {
        for (index, coordinator) in childCoordinators.enumerated() {
            if coordinator === child {
                childCoordinators.remove(at: index)
                print("\(child) 삭제함")
                break
            }
        }
    }
```

### func navigationController - didShow()

- 이전에 어떤 뷰컨으로부터 이동하는지 읽어낸다
- 이전 뷰컨이 아직 navigationStack에 존재한다면 : pop이 아닌 push동작으로 인식된 것임
    - 아무 조치도 할 필요 없다 (return)
- 이전 뷰컨이 navigationStack에 존재하지 않는다면 : pop된 것이 맞음
    - pop된 뷰컨의 coordinator를 읽어와서 childCoordinators에서 삭제해 줘야 함
- 따라서 push였다면 자식 코디네이터를 처리할 필요가 없지만, pop이었다면 자식 코디네이터를 처리해 주어야 합니다. (아래 코드 참고)
- `if let …` 으로 시작하는 코드는 뷰 컨트롤러 하나가 추가될 때마다 반복됩니다.
    - 이를 해결하는 방법은 [[별도의 게시물](https://bibi6666667.tistory.com/456)](https://bibi6666667.tistory.com/456) 에 정리해 두었습니다.

### func childDidFinish(_ child: Coordinator?)

- AppCoordinator의 childCoordinators 목록에서 코디네이터를 찾아 삭제하는 역할을 하는 메서드입니다.

## 4. AppDelegate에 AppCoordinator 추가하기

앱이 시작할 때 AppCoordinator를 사용할 수 있도록 코드를 추가한다.

### AppDelegate

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    var window: UIWindow?
    var coordinator: AppCoordinator?

    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        // Override point for customization after application launch.
        
        // 앱에서 사용될 메인 내비게이션 컨트롤러 생성
        let navigationController = UINavigationController()
        
        // 앱 코디네이터에 네비게이션 컨트롤러를 넣음 - 뷰 컨트롤러를 보여주기 위해
        coordinator = AppCoordinator(navigationController: navigationController)
        
        // 코디네이터가 제어권을 갖도록 지시
        coordinator?.start()
        
        // 기본 UIWindow를 만들고 활성화하기
        window = UIWindow(frame: UIScreen.main.bounds)
        window?.rootViewController = navigationController
        window?.makeKeyAndVisible()
        
        return true
    }
}
```

- `var coordinator: AppCoordinator?`
    - 앱의 부모 코디네이터를 저장해 메모리에서 해제되는 것을 방지함
- `func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool`
    - MainCoordinator를 구성 및 실행
    - 앱의 기본 window를 설정
    - (원래 기본 window는 스토리보드에 의해 설정되지만, 이제는 우리의 책임이므로 우리가 설정해 주어야 한다)

## 5. 뷰 컨트롤러 만들기

첫 화면인 로그인 화면과 홈 화면을 만들어 봅니다.

### LoginViewController

```swift
import Foundation
import UIKit

class LoginViewController: UIViewController {
    
    weak var coordinator: LoginCoordinator?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        let loginItem = UIBarButtonItem(title: "로그인", style: .plain, target: self, action: #selector(loginButtonDidTap))
        self.navigationItem.rightBarButtonItem = loginItem
    }
    
    deinit {
        print("\(type(of: self)) deinit")
    }
    
    @objc
    func loginButtonDidTap() {
        coordinator?.login()
    }
}
```

### HomeViewController

```swift
import Foundation
import UIKit

class HomeViewController: UIViewController {
    
    weak var coordinator: HomeCoordinator?
    
    override func viewDidLoad() {
        super.viewDidLoad()
        let item = UIBarButtonItem(title: "로그아웃", style: .plain, target: self, action: #selector(logoutButtonDidTap))
        self.navigationItem.rightBarButtonItem = item
    }
    
    deinit {
        print("\(type(of: self)) deinit")
    }
    
    @objc
    func logoutButtonDidTap() {
        coordinator?.logout()
    }
}
```

- `weak var coordinator: LoginCoordinator?`
    - 모든 뷰 컨트롤러들은 자신의 코디네이터와 대화할 수 있어야 합니다.
    - 따라서 약한참조로 자신의 코디네이터를 소유합니다.
    - ✅ 앱의 규모가 커지면 코디네이터 대신 개별 프로토콜을 사용할 수 있습니다. - [[링크](https://www.hackingwithswift.com/articles/175/advanced-coordinator-pattern-tutorial-ios)](https://www.hackingwithswift.com/articles/175/advanced-coordinator-pattern-tutorial-ios) 참조

## 6. 뷰 컨트롤러를 관리할 자식 코디네이터 만들기

- 자식 코디네이터에서 화면을 전환하는 메서드는 `start()` 가 아니어도 됩니다

### LoginCoordiniator

```swift
import Foundation
import UIKit

class LoginCoordinator: Coordinator {
    
    var childCoordinators: [Coordinator] = []
    var navigationController: UINavigationController
    weak var parentCoordinator: AppCoordinator?
    
    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }
    
    func start() { // VC 설정을 시작하는 역할
        // loginVC 셋팅
        let viewController = LoginViewController()
        viewController.coordinator = self
        viewController.view.backgroundColor = .systemBrown
        viewController.title = "Login"
        navigationController.pushViewController(viewController, animated: true)
        print("LoginViewController를 표시합니다")
    }
    
    func login() {
        parentCoordinator?.didLoggedIn()
    }
    
}
```

### HomeCoordinator

```swift
import Foundation
import UIKit

class HomeCoordinator: Coordinator {
    
    var childCoordinators: [Coordinator] = []
    var navigationController: UINavigationController
    weak var parentCoordinator: AppCoordinator?
    
    init(navigationController: UINavigationController) {
        self.navigationController = navigationController
    }
    
    func start() {
        // homeVC 셋팅
        let viewController = HomeViewController()
        viewController.coordinator = self
        viewController.view.backgroundColor = .systemPurple
        viewController.title = "Home"
        navigationController.pushViewController(viewController, animated: true)
        print("HomeViewController를 표시합니다")
    }
    
    func logout() {
        parentCoordinator?.didLoggedOut()
    }
}
```

예제 프로젝트를 완성한 상태에서 파일별 코드를 가지고 설명하다 보니 순서나 동작 방식이 이해가 어려우실 것 같습니다(ㅠㅠ)

[[깃헙 저장소](https://github.com/bibi6666667/CoordinatorPractice/tree/main)](https://github.com/bibi6666667/CoordinatorPractice/tree/main) main 브랜치에 전체 코드가 있으니 실행해보며 설명을 읽으시는 걸 강력히 추천드립니다.

## (번외) delegate로 부모코디네이터-자식코디네이터-뷰컨트롤러 소통하기

지금까지 설명한 방식은 뷰컨트롤러가 코디네이터를 프로퍼티로 소유하는 패턴입니다.

parentCoordinator 프로퍼티를 통해 부모 코디네이터-자식 코디네이터 - 뷰컨트롤러가 대화하는 버전.

이 방식과는 달리 delegate 프로토콜을 통해 부모 코디네이터-자식 코디네이터 - 뷰컨트롤러가 대화하는 방식으로도 구현이 가능합니다. 

[[같은 깃헙 저장소의 delegate 브랜치](https://github.com/bibi6666667/CoordinatorPractice/tree/delegate)](https://github.com/bibi6666667/CoordinatorPractice/tree/delegate) 에 delegate 프로토콜로 동작하는 버전도 올려 두었습니다.

개인적으로 저는 이 방식보다 프로퍼티를 소유하는 게 흐름이 덜 복잡하고, 훨씬 직관적으로 동작해서 좋았습니다.
