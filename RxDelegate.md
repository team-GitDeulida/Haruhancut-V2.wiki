# Delegate
> 이밴트를 위임받아 처리하는 객체
- UIKit에서 Delegate는 `어떤 일이 발생했을 때 알려주는 역할`을 한다.

```swift
func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath)
func scrollViewDidScroll(_ scrollView: UIScrollView)
```
- 이벤트 중심
- 사용자의 행동을 알려준다
- 무슨 일이 일어났는가에 집중한다
- 대부분 반환값 없다

# DataSource
> 데이터를 공급하는 객체
- UIKit에서 DataSource는 `이 뷰가 무엇을 보여줄 지 제공한다`

```swift
func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int
func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell
```
- 데이터 중심
- 화면에 표시할 내용을 제공
- `무엇을 보여줄 것인가?`에 집중
- 값을 반환함

# RxDelegate
```swift
tableView.rx.itemSelected
collectionView.rx.willDisplayCell
scrollView.rx.didScroll
```
- RxCocoa가 제공하는 Delegate 래퍼
- UIKit Delegate 메서드를 Observable로 바꾸어 준다
- 방향: UIKit 이벤트 -> Observable

### 특징
- 사용자 이벤트 감지
- UI 이벤트 스트림화
- Delegate 메서드 대체


### 예시
```swift
사용자 터치
↓
Observable 이벤트
↓
ViewModel 처리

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
<br/><br/>

# RxDataSources
- Observable 데이터를 UITableView, UICollectionView에 바인딩하는 라이브러리
- 방향: Observable 상태 -> UITablView 렌더링

### 특징
- DataSource 대체(데이터 바인딩)
- 섹션 지원
- diff 애니메이션 처리
- 상태 기반 UI 구성

### 예시
ViewModel 상태 변경
↓
Observable sections
↓
UI 자동 업데이트

```swift
viewModel.sections
    .bind(to: tableView.rx.items(dataSource: dataSource))
```
- 여러 섹션
- 댓글 / 채팅 / 피드
- insert / delete / move 등

# Reference
- https://limjs-dev.tistory.com/136
- [RxUITableViewDelegate](https://ios-development.tistory.com/795)
- https://eunjin3786.tistory.com/29


 