# RxDelegate
```swift
tableView.rx.itemSelected
collectionView.rx.willDisplayCell
scrollView.rx.didScroll
```
- RxCocoa가 제공하는 Delegate 래퍼
- UIKit Delegate 메서드를 Observable로 바꾸어 준다

### 특징
- 사용자 이벤트 감지
- UI 이벤트 스트림화
- Delegate 메서드 대체


### 예시
```swift
// UIKit
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath)

// Rx
tableView.rx.itemSelected
    .subscribe(onNext: { indexPath in
        print(indexPath)
    })
```
- 버튼 탭
- 셀 선택
- 스크롤 감지
- 토글 값 변화
- 텍스트 입력 등