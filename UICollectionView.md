# UICollectionView
```swift
MainActor
class UICollectionView
```
- 정렬된 데이터 항목 모음을 관리하고 사용자 정의 가능한 레이아웃을 사용하여 표시하는 객체이다.
- 요약하자면 같은 모양의 커스텀 Cell을 반복해서 보여주는 뷰이다.
<br/><br/>

# UIColletionView(vs UITableView)
- 레이아웃 자유
- 그리드 / 가로스크롤 / 복잡한 배치 가능
<br/><br/>
 
# UICollectionView 구조
- layout
- DataSource 
- Delegate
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

# DataSource(데이터 공급자)
```swift
extension ViewController: UICollectionViewDataSource {

    // 셀 개수
    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return 20
    }

    // 셀 내용
    func collectionView(
        _ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {

        let cell = collectionView.dequeueReusableCell(
            withReuseIdentifier: "MyCell",
            for: indexPath
        ) as! MyCell

        cell.label.text = "\(indexPath.item)"

        return cell
    }
}
```
- CollectionView가 화면에 그릴 때 반드시 물어보는 것
  1. 셀이 몇 개인지
  2. 각 셀에 뭐를 보여줄것인지

# Reference
- https://developer.apple.com/documentation/uikit/uicollectionview