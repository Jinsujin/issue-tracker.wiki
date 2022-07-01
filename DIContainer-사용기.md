## DI Container 를 사용하는 이유

> 컨테이너는 뷰컨을 찍어내는 곳이기 때문에, 뷰컨 찍어내는데 필요한 요소들을 갖고 있을 수 있다! 
ex) 사용자 token
> 

### **Dependency Container 의 목적**

**1. 인스턴스를 하나만 생성해서 관리하기:** 

예를 들어 두 뷰컨이 하나의 모델을 사용할 때.

![스크린샷 2022-06-23 오후 11.55.34.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4f352e81-5f3b-4d71-a903-a134e1465d74/스크린샷_2022-06-23_오후_11.55.34.png)

예를 들어 ViewModel 하나를 2개의 ViewController 에서 사용할때, DI 컨테이너를 사용하면 유용하다.

```swift
let viewModel = ViewModel()

switch sceneType {
	case .tableList: 
		return TableViewController(viewModel)
	case .imageList:
		return ImageListViewController(viewModel)
}
```

2.**의존성 주입을 통해 객체(VC, 화면 등) 만들어내기**

- Service, Model, View를 모두 들고 있으면서 그들간의 관계를 설정해줄 수 있다.
- 각 MVVM 내부에서는 관계맺기를 할 필요가 없어진다. 바인딩도 굳이 VC안에서 할 필요가 없어진다.
- 만약 관계 설정 코드가 복잡해지면 state를 나누어서 상태값 자체를 던져버리면 된다.

```swift
 private func buildViewController(_ screen: Screen) -> UIViewController {
    // 인스턴스 1개로 여러 뷰컨에 활용할 수 있다. - 아래와 같이
    let service = IssueService()        
		let model = IssueModel(service: service, token: token)
    let vc = IssueViewController(model: model)
    switch screen {
    case .login:
        return LoginViewController(service: service)
    case .issue(let token):
        model.updatedIssues = {
                vc.collectionView.reloadData()
        }
        return UINavigationController(rootViewController: vc)
    case .newIssue:
        return NewIssueViewController()
    }
}
```