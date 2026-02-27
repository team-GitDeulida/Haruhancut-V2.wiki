# UICollectionViewFlowLayout
- 줄 단위로 아이템을 배치하는 가장 기본 레이아웃이다.
- 세로스크롤 기본
- 가로 방향으로 아이템을 채운다.
- 줄이 다 차면 다음 줄로 내려간다.
- 레이아웃 객체가 셀의 크기를 `고정값`으로 관리한다.

### 내부 흐름
- collectionView가 layout에게 layoutAttributes 요청
- FlowLayout이 ItemSize 기반으로 계산
- 모든 셀이 동일 크기

### 예제 코드
```swift
final class GridViewController: UIViewController {

    private lazy var collectionView: UICollectionView = {
        let spacing: CGFloat = 1
        let columns: CGFloat = 3

        let layout = UICollectionViewFlowLayout()
        layout.minimumInteritemSpacing = spacing
        layout.minimumLineSpacing = spacing

        let totalSpacing = (columns - 1) * spacing
        let width = view.bounds.width
        let itemWidth = (width - totalSpacing) / columns

        layout.itemSize = CGSize(width: itemWidth,
                                 height: itemWidth * 1.5)

        return UICollectionView(frame: .zero,
                                collectionViewLayout: layout)
    }()
}
```

# UICollectionViewDelegateFlowLayout
- FlowLayout은 줄 단위 배치라는 점은 동일하지만 셀의 크기를 delegate가 계산하도록 위임하는 방식이다.
- layout이 delegate에게 이 indexPath의 셀 크기가 얼마인지 물어본다.

### 내부 흐름
- layout이 셀을 배치하려고 함
- delegate의 `sizeForItemAt` 호출
- 반환된 size로 배치

### 예제 코드
```swift
final class GridViewController: UIViewController,
                                UICollectionViewDelegateFlowLayout {

    private let spacing: CGFloat = 1
    private let columns: CGFloat = 3

    private lazy var collectionView: UICollectionView = {
        let layout = UICollectionViewFlowLayout()
        layout.minimumInteritemSpacing = spacing
        layout.minimumLineSpacing = spacing
        return UICollectionView(frame: .zero,
                                collectionViewLayout: layout)
    }()

    override func viewDidLoad() {
        super.viewDidLoad()
        collectionView.delegate = self
    }

    func collectionView(_ collectionView: UICollectionView,
                        layout collectionViewLayout: UICollectionViewLayout,
                        sizeForItemAt indexPath: IndexPath) -> CGSize {

        let totalSpacing = (columns - 1) * spacing
        let width = collectionView.bounds.width
        let itemWidth = (width - totalSpacing) / columns

        return CGSize(width: itemWidth,
                      height: itemWidth * 1.5)
    }
}
```

# CompositionalLayout
- FlowLayout이 “줄 단위”라면 CompositionalLayout은 “섹션 단위로 레이아웃을 조합하는 방식”

### 구성 요소
- item
- group
- section

### 내부 흐름
- Item = 셀
- Group = 아이템 묶음
- Section = 그룹 묶음

### 예제 코드
```swift
final class GridViewController: UIViewController {

    private lazy var collectionView: UICollectionView = {
        return UICollectionView(frame: .zero,
                                collectionViewLayout: createLayout())
    }()

    private func createLayout() -> UICollectionViewLayout {

        let itemSize = NSCollectionLayoutSize(
            widthDimension: .fractionalWidth(1.0),
            heightDimension: .fractionalHeight(1.0)
        )

        let item = NSCollectionLayoutItem(layoutSize: itemSize)

        let groupSize = NSCollectionLayoutSize(
            widthDimension: .fractionalWidth(1.0),
            heightDimension: .fractionalWidth(0.5)
        )

        let group = NSCollectionLayoutGroup.horizontal(
            layoutSize: groupSize,
            subitem: item,
            count: 3
        )

        let section = NSCollectionLayoutSection(group: group)

        return UICollectionViewCompositionalLayout(section: section)
    }
}
```

# Reference
- https://velog.io/@syong_e/TILCompositionalLayout으로-섹션마다-다른-레이아웃-구성하기
