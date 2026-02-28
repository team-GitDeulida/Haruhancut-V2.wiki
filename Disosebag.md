# 문제
```swift
configure 호출
↓
(이때 bounds = 0 가능성 있음)
↓
layoutSubviews 호출

==> configure가 layout이전에 실행될 수 있다.
==> 그래서 imageView.bounds가 0이었던 것이다.
==> bounds == .zero 이면 다운샘플링 실패 -> 원본 사이즈 디코딩 -> 메모리 폭증.
==> layoutSubviews 이후에는 contentView.bounds.size가 정확해져서 다운샘플링 정상 작동
```
핵심 원인
- configure() 시점에는 AutoLayout이 끝나지 않았을 수 있음
- 그래서 imageView.bounds == .zero
- DownsamplingImageProcessor(size: .zero) → 다운샘플링 실패
- 결과: 원본 해상도로 디코딩

결과
```swift
bounds == .zero
→ 다운샘플링 실패
→ 원본 사이즈 디코딩
→ huge bitmap 생성
→ 메모리 폭증 (1GB 이상)
```

해결
```swift
layoutSubviews 이후
→ contentView.bounds.size 정확
→ 다운샘플링 정상 적용
→ 메모리 급감
```

# 이미지 메모리 공식
- 메모리 사용량 = width × height × 4 bytes

왜 4byte?
```swift
R (1 byte)
G (1 byte)
B (1 byte)
A (1 byte)
= 4 bytes per pixel
```

# 예시
```swift
// 원본 이미지 (4000 × 6000)
4000 × 6000 × 4
= 96,000,000 bytes
≈ 96MB
```
- 파일이 1MB jpeg라도 메모리에서는 96MB bitmap이 됨.

# 다운샘플링 후(120*180)
```swift
120 × 180 × 4
= 86,400 bytes
≈ 86KB

// 차이
96MB → 86KB
(1000배 차이)
```

# 비트맵이란
- 비트맵 = 화면에 그릴 수 있는 픽셀 배열
- 이미지는 두 가지 상태가 있다
  - jpeg/png: 압축된 파일 데이터
  - bitmap: 화면에 바로 렌더링 가능한 픽셀 뎅터


# 이미지 렌더링 과정
```swift
1. jpeg 다운로드
2. bitmap 디코딩 (CPU 사용)
3. GPU가 화면에 렌더링
```
- 2번에서 디코딩이 크면 메인스레드 블로킹, hitch 발생, 메모리 폭증이 발생할 수 있다.

# 다운샘플링 개념과 과정
```swift
원본 파일
→ CoreGraphics로 targetSize에 맞게 변환
→ 작은 bitmap 생성
```
- 원본 이미지를 필요한 크기로 줄여서 bitmap 생성
- bitmap을 작게 만드는 것이 핵심

# DownsamplingImageProcessor
```swift
// size가 0이면 실패
let processor = DownsamplingImageProcessor(size: targetSize)
```
- Kingfisher의 이미지 최적화 도구
- 내부적으로 CoreGraphics 사용
- targetSize 기준으로 디코딩

# 캐시 메모리 제한 설정
```swift
ImageCache.default.memoryStorage.config.totalCostLimit = 100 * 1024 * 1024 // 100MB
ImageCache.default.memoryStorage.config.countLimit = 100
```
- totalCostLimit → 메모리 최대 용량
- countLimit → 이미지 개수 제한

# 프로필뷰
```swift
public override func prepareForReuse() {
    super.prepareForReuse()
    imageView.kf.cancelDownloadTask() // 다운로드 취소
    imageView.image = nil             // 기존 비트맵 이미지 제거
}
```
- 이전 이미지 다운로드 취소
- 셀 사용 시 이전 비트맵 삭제

# UIViewController 라이프사이클
```swift
init
↓
loadView
↓
viewDidLoad
↓
viewWillAppear
↓
viewWillLayoutSubviews
↓
viewDidLayoutSubviews // frame이 정확해지는 시점
↓
viewDidAppear
```

# UIView 라이프사이클
```swift
init
↓
addSubview
↓
setNeedsLayout
↓
layoutIfNeeded
↓
layoutSubviews // frame과 bounds가 확정되는 시점
↓ 
draw(_:)
```

# UICollectionViewCell 라이프사이클
```swift
// 스크롤 시 흐름
init
↓
prepareForReuse
↓
apply layout attributes
↓
layoutSubviews
↓
configure (데이터 세팅)
↓
display

// 실제 재사용 흐름
셀 생성 (처음만 init)
↓
configure
↓
스크롤로 화면 밖
↓
prepareForReuse
↓
새 데이터 configure
↓
layoutSubviews
```

# 일부 개선코드
```swift
import UIKit
import Domain
import Kingfisher
import RxSwift

public final class ProfilePostCell: UICollectionViewCell {
    
    var disposeBag = DisposeBag()
    
    public override func layoutSubviews() {
        super.layoutSubviews()
        imageView.frame = contentView.bounds
    }
    
    public override func prepareForReuse() {
        super.prepareForReuse()
        self.disposeBag = DisposeBag()
        imageView.kf.cancelDownloadTask() // 다운로드 취소
        imageView.image = nil             // 기존 비트맵 이미지 제거
    }
    
    // 이미지 뷰: 셀의 배경 이미지를 보여준다
    private let imageView: UIImageView = {
        let imageView = UIImageView()
        imageView.contentMode = .scaleAspectFill    // 셀 채우되 비율 유지
        imageView.clipsToBounds = true              // 셀 밖 이미지 자르기
        return imageView
    }()
    
    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    private func setupUI() {
        contentView.addSubview(imageView)
        imageView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            imageView.topAnchor.constraint(equalTo: topAnchor),
            imageView.leadingAnchor.constraint(equalTo: leadingAnchor),
            imageView.trailingAnchor.constraint(equalTo: trailingAnchor),
            imageView.bottomAnchor.constraint(equalTo: bottomAnchor)
        ])
    }
    
    func configure(post: Post) {
        let url = URL(string: post.imageURL)
        
        let targetSize = contentView.bounds.size
        let processor = DownsamplingImageProcessor(size: targetSize)
        imageView.kf.setImage(
            with: url,
            options: [
                .processor(processor),
                // 다운샘플링으로 픽셀 수를 줄임
                .backgroundDecode,                 // 디코딩 백그라운드 실행
                .scaleFactor(UIScreen.main.scale), // 디스플레이 스케일에 맞게 이미지 처리
                // .cacheOriginalImage             // 원본 이미지를 디스크 캐시에 저장
            ]
        ) { result in
            switch result {
            case .failure(let error):
                print("Kingfisher error:", error)
            case .success:
                break
            }
        }
    }
}

import UIKit
import ProfileFeatureInterface
import DSKit
import Core
import RxSwift
import RxCocoa
import Domain

final class ProfileViewController: UIViewController, PopableViewController {
    var onPop: (() -> Void)?
    
    let disposeBag = DisposeBag()
    private let customView: ProfileView
    let viewModel: ProfileViewModel
    var onDisappear: (() -> Void)?
    
    private lazy var settingButton = UIBarButtonItem(
        image: UIImage(systemName: "gearshape.fill"),
        style: .plain,
        target: nil,
        action: nil
    )
    
    init(viewModel: ProfileViewModel) {
        self.customView = ProfileView()
        self.viewModel = viewModel
        super.init(nibName: nil, bundle: nil)
    }
    
    override func loadView() {
        self.view = customView
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupNavigation()
        setupDelegate()
        bindViewModel()
    }
    
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)

        if isMovingFromParent {
            onPop?()
        }
    }
    
    // MARK: - Delegate
    private func setupDelegate() {
        customView.collectionView.rx.setDelegate(self)
                .disposed(by: disposeBag)
    }
    
    // MARK: - setupNavigation
    private func setupNavigation() {
        navigationItem.rightBarButtonItem = settingButton
        navigationItem.backButtonTitle = "프로필"
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    private func bindViewModel() {
        
        // MARK: - 프로필 컬렉션 셀 터치
        let onImageTapped = customView.collectionView.rx
            .modelSelected(Post.self)
            .asObservable()
        
        let onSettingButtonTapped = settingButton.rx
            .tap
            .asObservable()
        
        let reload = NotificationCenter.default.rx
            .notification(.homeCommentDidChange)
            .do(onNext: { _ in
                Logger.d("Notification: 이벤트 받음")
            })
            .mapToVoid()
            
        
        let input = ProfileViewModel.Input(onSettingButtonTapped: onSettingButtonTapped,
                                           onImageTapped: onImageTapped,
                                           reload: reload)
        let output = viewModel.transform(input: input)
        
        // MARK: - 프로필 유저 사진
        output.user
            .map(\.profileImageURL)
            .drive(with: self, onNext: { owner, urlString in
                guard let urlString,
                      let url = URL(string: urlString) else { return }
                owner.customView.profileImageView.setImage(with: url)
            })
            .disposed(by: disposeBag)
        
        // MARK: - 프로필 닉네임
        output.user
            .map(\.nickname)
            .drive(customView.nicknameLabel.rx.text)
            .disposed(by: disposeBag)
        
        // MARK: - 프로필 컬렉션 셀
        output.myPosts
            .drive(customView.collectionView.rx
                .items(cellIdentifier: ProfilePostCell.reuseIdentifier,
                       cellType: ProfilePostCell.self)
            ) { _, post, cell in
                cell.configure(post: post)
            }
            .disposed(by: disposeBag)
    }
    
    // return itemSize(for: collectionView)
    // cell.configure(post: post, targetSize: self.itemSize(for: self.customView.collectionView))
    private func itemSize(for collectionView: UICollectionView) -> CGSize {
        let spacing: CGFloat = 1
        let columns: CGFloat = 3
        let totalSpacing = (columns - 1) * spacing
        let width = (collectionView.bounds.width - totalSpacing) / columns
        return CGSize(width: width, height: width * 1.5)
    }
}

extension ProfileViewController: UICollectionViewDelegateFlowLayout {
    func collectionView(_ collectionView: UICollectionView,
                        layout collectionViewLayout: UICollectionViewLayout,
                        sizeForItemAt indexPath: IndexPath) -> CGSize {
        
        let spacing: CGFloat = 1
        let columns: CGFloat = 3
        
        let totalSpacing = (columns - 1) * spacing
        let width = (collectionView.bounds.width - totalSpacing) / columns
        
        return CGSize(width: width, height: width * 1.5)
    }
}

```
- layoutSubViews()가 항상 Configure()보다 먼저 실행된다는 보장이 없어서 vc에서 매개변수로 받는게 더 좋아보인다.

# 개선 코드
```swift
public final class ProfilePostCell: UICollectionViewCell {

    var disposeBag = DisposeBag()

    private let imageView: UIImageView = {
        let imageView = UIImageView()
        imageView.contentMode = .scaleAspectFill
        imageView.clipsToBounds = true
        return imageView
    }()

    override init(frame: CGRect) {
        super.init(frame: frame)
        setupUI()
    }

    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }

    private func setupUI() {
        contentView.addSubview(imageView)
        imageView.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            imageView.topAnchor.constraint(equalTo: contentView.topAnchor),
            imageView.leadingAnchor.constraint(equalTo: contentView.leadingAnchor),
            imageView.trailingAnchor.constraint(equalTo: contentView.trailingAnchor),
            imageView.bottomAnchor.constraint(equalTo: contentView.bottomAnchor)
        ])
    }

    override public func prepareForReuse() {
        super.prepareForReuse()
        disposeBag = DisposeBag()
        imageView.kf.cancelDownloadTask()
        imageView.image = nil
    }

    // 🔥 layout에 의존하지 않도록 targetSize를 외부에서 받는다
    func configure(post: Post, targetSize: CGSize) {
        guard let url = URL(string: post.imageURL) else { return }

        let processor = DownsamplingImageProcessor(size: targetSize)

        imageView.kf.setImage(
            with: url,
            options: [
                .processor(processor),
                .scaleFactor(UIScreen.main.scale)
            ]
        )
    }
}

// vc에서 셀 크기 계산
private func itemSize(for collectionView: UICollectionView) -> CGSize {
    let spacing: CGFloat = 1
    let columns: CGFloat = 3
    let totalSpacing = (columns - 1) * spacing
    let width = (collectionView.bounds.width - totalSpacing) / columns
    return CGSize(width: width, height: width * 1.5)
}

// sizeForItemAt
func collectionView(_ collectionView: UICollectionView,
                    layout collectionViewLayout: UICollectionViewLayout,
                    sizeForItemAt indexPath: IndexPath) -> CGSize {
    return itemSize(for: collectionView)
}

// 셀 바인딩 시 targetSize 전달
output.myPosts
    .drive(customView.collectionView.rx
        .items(cellIdentifier: ProfilePostCell.reuseIdentifier,
               cellType: ProfilePostCell.self)
    ) { [weak self] _, post, cell in
        guard let self else { return }

        let size = self.itemSize(for: self.customView.collectionView)
        cell.configure(post: post, targetSize: size)
    }
    .disposed(by: disposeBag)
```


# Reference
- https://longlivedrgn-miro.tistory.com/80
- https://velog.io/@heyksw/iOS-RxSwift-와-UI-Cell-을-함께-사용할때-생각할-것들
- https://yanni13.tistory.com/70
- https://jife98.tistory.com/78
- https://minjae1995.tistory.com/51
- https://picelworld.tistory.com/12
- https://velog.io/@dev_jane/CollectionView-Diffable-DataSource와-Hashable에-대해서
- https://velog.io/@s_sub/새싹-iOS-16주차RxSwift-Dispose
- https://youngjoo00.tistory.com/5