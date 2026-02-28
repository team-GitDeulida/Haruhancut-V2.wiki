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