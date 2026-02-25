# UICollectionViewCell
- UICollectionViewCell은 CollectionView에서 각 데이터를 화면에 표시하는 단위 뷰이다.
- 하나의 Item = 하나의 Cell
- 재사용(Reuse) 기반으로 동작
- 커스텀 UI를 직접 구성해서 사용

# 기본 구조
```swift
class MyCell: UICollectionViewCell {

    static let identifier = "MyCell"

    let label = UILabel()

    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }

    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

    private func setupUI() {
        contentView.addSubview(label)
        label.frame = contentView.bounds
    }
}
```

# contentView
```swift
contentView.addSubview(label)
```
- Cell에 직접 subView를 추가하지 않는다.
- 반드시 contentView에 추가한다.
- 선택/하이라이트 애니메이션과 정상적으로 동작하기 위함.

# 재사용
```swift
let cell = collectionView.dequeueReusableCell(
    withReuseIdentifier: MyCell.identifier,
    for: indexPath
) as! MyCell
```
- CollectionView는 성능을 위해 Cell을 재사용한다.
- 새로 만드는 것이 아니라 "꺼내서 재사용"
- 스크롤 시 계속 재활용됨

# prepareForReuse()
```swift
override func prepareForReuse() {
    super.prepareForReuse()
    label.text = nil
}
```
- 재사용되기 전에 상태 초기화 필요

# cell 등록 방법
```swift
// 클래스 등록
collectionView.register(
    MyCell.self,
    forCellWithReuseIdentifier: MyCell.identifier
)

// xib 등록
collectionView.register(
    UINib(nibName: "MyCell", bundle: nil),
    forCellWithReuseIdentifier: MyCell.identifier
)
```
