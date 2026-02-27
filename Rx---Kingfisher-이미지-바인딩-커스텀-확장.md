# Rx + Kingfisher extension 구현
- kingfisher를 사용하는 프로젝트에서 `String URL`을 `UIImageView`에 Rx로 직접 바인딩 하기위해 커스텀 확장이 필요하였다.

# 문제 상황
```swift
imageView.rx.image // UIImage? 만 가능
```
- viewModel에서 보통 String 값으로 이미지 url을 방출한다.
- 하지만 RxCocoa는 UIImage만 제공한다.
- URL -> 이미지 다운로드 -> 표시를 자동으로 해주는 Rx 연산자를 직접 만들어보기로 했다.(RxKingFisher 가 존재하는것 같긴 하다.)

# UIImageView+
```swift

public extension UIImageView {
    /// Kingfisher 기반 네트워크 이미지 로딩을 프로젝트 표준 방식으로 감싼 메서드
    func setImage(
        with url: URL?,
        placeholder: UIImage? = nil,
        forceRefresh: Bool = false
    ) {
        guard let url else {
            self.image = placeholder
            return
        }

        let options: KingfisherOptionsInfo =
            forceRefresh ? [.forceRefresh] : []

        self.kf.setImage(
            with: url,
            placeholder: placeholder,
            options: options
        )
    }
}

//
public extension Reactive where Base: UIImageView {
    /// UIImageView에 String URL을 Rx로 바로 바인딩하기 위한 커스텀 Binder
    var imageURL: Binder<String?> {
        Binder(base) { imageView, urlString in
            let url = urlString.flatMap { URL(string: $0) }
            imageView.setImage(with: url)
        }
    }
}

// 기존 방식: URL 변환 + setImage 직접 호출
output.user
    .map(\.profileImageURL)
    .drive(onNext: { [weak self] urlString in
        guard let self = self else { return }
        guard let urlString, let url = URL(string: urlString) else { return }
        self.customView.profileImageView.setImage(with: url)
    })
    .disposed(by: disposeBag)

// 개선 방식: 커스텀 Rx Binder로 한 줄 바인딩
output.user
    .map(\.profileImageURL)
    .drive(imageView.rx.imageURL)
```

# 동작 흐름
```swift
ViewModel (String URL)
        ↓
.drive(imageView.rx.imageURL)
        ↓
Binder
        ↓
setImage()
        ↓
Kingfisher
        ↓
UIImageView.image 설정
```