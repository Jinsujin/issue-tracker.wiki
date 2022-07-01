## Convention

### PR

```
## 🙋🏻‍♀️ 리뷰어님께 🙋🏻
안녕하세

## 📚 작업 사항
- [ ] 

## 🚀 실행 화면

## 🌤 고민과 해결
### 고민1
```

### issue

```swift
### description
설명적기

### Tasks
- [ ] task1
- [ ] task2
```

### git branch & flow

```swift
main
 └── develop // PR 보내는 브랜치, rebase 할 대상
        |── feat#9 // issue 의 번호
        |── feat:내용-#9 // 내용을 넣는 경우
```

- main 에서 team11 파고 dev_iOS 파서 작업

### commit

`Jinsujin/issue-tracker#이슈번호`

```
[Jinsujin/issue-tracker#issue14] Feat: 어떤기능을 개발했다

설명1
설명2
```

### folder structure

```swift
root
  - iOS
```

### milestones

- 마일스톤은 수,금요일에 보내야 할 PR 을 묶는 용도로 사용
- 마일스톤에 들어가는 작업은 `PR` 만 연결
- issue 는 연결하지 않음