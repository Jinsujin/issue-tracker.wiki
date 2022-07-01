## 의문

네트워크 요청은 백그라운드 쓰레드에서 실행될텐데, 

왜 받아온 데이터를 이용해 화면을 업데이트 할때는 main 쓰레드로 바꾸지 않아도 될까?

```swift
model.updatedIssues = { [weak self] issues in
	self?.collectionView.reloeadData()
}
```

### Alamofire에서 메인큐가 아닌 다른큐에서 돌아갈 수 있게끔 바꾸기

**Alamofire** 를 사용하면 기본적으로 `메인 큐`에서 작업을 돌리기 때문에, API를 통해 받아온 데이터를 화면에 업데이트 할때 메인큐로 바꿀 필요가 없다. 

```swift
@discardableResult
public func responseData(queue: DispatchQueue = .main,
                         dataPreprocessor: DataPreprocessor = DataResponseSerializer.defaultDataPreprocessor,
                         emptyResponseCodes: Set<Int> = DataResponseSerializer.defaultEmptyResponseCodes,
                         emptyRequestMethods: Set<HTTPMethod> = DataResponseSerializer.defaultEmptyRequestMethods,
                         completionHandler: @escaping (AFDataResponse<Data>) -> Void) -> Self
```

`response()` 의 `queue` 파라미터로 큐를 만들어 넣어주면, 해당 큐에서 작업을 실행하도록 할 수 있다.

```swift
let globalThread = DispatchQueue.global(qos: .default)
  AF.request(urlString, method: .get, headers: headers)
      .responseDecodable(of: [Issue].self, queue: globalThread, decoder: decoder) {
	...
}
```

- API 를 글로벌 스레드로 돌렸는데, 응답받은 값을 화면 업데이트에 사용하면 아래 이미지와 같은 에러가 발생한다
    
    ![스크린샷 2022-06-23 오후 11.01.24.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9f45dbaf-03a2-4b61-acc6-25d323861646/스크린샷_2022-06-23_오후_11.01.24.png)

## 결론

Alamofire 에서 자체적으로 메인 큐에서 돌리고 있다 ⇒ 뷰에 데이터를 넣을떄 메인큐로 처리할 필요없다.

- 실제로 네트워크요청은 백그라운드에서 실행된다
- 클로저를 실행할떄만 메인큐로 바꿔준다 ⇒ alamofire 에서는 completion handler 는 메인에서 실행해도 괜찮다고 여기기때문