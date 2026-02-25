# UICollectionView
```swift
MainActor
class UICollectionView
```
- 정렬된 데이터 항목 모음을 관리하고 사용자 정의 가능한 레이아웃을 사용하여 표시하는 객체이다.
- 요약하자면 같은 형태의 커스텀 Cell을 반복해서 보여주는 뷰이다.
- 내부적으로 UIScrollView를 상속받는다.
<br/><br/>

# UICollectionView vs UITableView

| UICollectionView | UITableView |
|------------------|------------|
| 레이아웃 자유도 높음 | 기본 세로 리스트 |
| Grid 가능 | 기본은 1열 |
| 가로 스크롤 가능 | 기본은 세로 |
| 복잡한 배치 가능 | 구조가 비교적 단순 |

<br/><br/>
 
# UICollectionView 구조
- layout → 어떻게 배치할지
- DataSource → 무엇을 보여줄지
- Delegate → 어떻게 반응할지
<br/><br/>

# DataSource(데이터 공급)
```swift
extension ViewController: UICollectionViewDataSource {

    // 필수: 셀 개수
    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return 20
    }

    // 필수: 셀 내용
    func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {

        let cell = collectionView.dequeueReusableCell(
            withReuseIdentifier: "MyCell",
            for: indexPath
        ) as! MyCell

        cell.label.text = "\(indexPath.item)"

        return cell
    }
}
```
- 화면을 그리기 위해 반드시 필요(필수 메서드 존재)
- CollectionView가 화면을 그릴 때 반드시 물어보는 것
  1. 셀이 몇 개인지
  2. 각 셀에 뭐를 보여줄것인지
<br/><br/>

# Delegate(이벤트 처리)
```swift
extension ViewController: UICollectionViewDelegate, UICollectionViewDelegateFlowLayout {

    // 셀 선택 시 호출됨
    func collectionView(_ collectionView: UICollectionView, didSelectItemAt indexPath: IndexPath) {
        print("선택된 셀: \(indexPath.item)")
    }
    
    // 셀 선택 해제 시 호출됨
    func collectionView(_ collectionView: UICollectionView, didDeselectItemAt indexPath: IndexPath) {
        print("선택해제된 셀: \(indexPath.item)")
    }

    // 셀이 화면에 나타나기 직전에 호출됨(애니메이션, 마지막 셀 감지(무한스크롤))
    func collectionView(_ collectionView: UICollectionView,
                        willDisplay cell: UICollectionViewCell,
                        forItemAt indexPath: IndexPath) { }

    // UICollectionViewDelegateFlowLayout 채택 시 아래 메서드 사용 가능
    // 셀 크기를 동적으로 지정(grid)
    func collectionView(_ collectionView: UICollectionView,
                        layout collectionViewLayout: UICollectionViewLayout,
                        sizeForItemAt indexPath: IndexPath) -> CGSize {
        return CGSize(width: 100, height: 100)
    }
}
```
- 사용자와 상호작용을 처리하는 객체(필수 메서드 X)
- CollectionView가 화면에 보여준 이후 발생하는 이벤트를 담당
<br/><br/>  

# 기본 코드 구조
```swift
class ViewController: UIViewController {

    let collectionView = UICollectionView(
        frame: .zero,
        collectionViewLayout: UICollectionViewFlowLayout()
    )

    override func viewDidLoad() {
        super.viewDidLoad()

        collectionView.dataSource = self
        collectionView.delegate = self

        collectionView.register(
            MyCell.self,
            forCellWithReuseIdentifier: "MyCell"
        )

        view.addSubview(collectionView)
    }
}
```
<br/><br/>

# Reference
- https://developer.apple.com/documentation/uikit/uicollectionview