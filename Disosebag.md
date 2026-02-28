# 프로필뷰
```swift
public override func prepareForReuse() {
    super.prepareForReuse()
    imageView.kf.cancelDownloadTask() // 다운로드 취소
    imageView.image = nil             // 기존 비트맵 이미지 제거
}
```
- 이 코드 적용 후 스크롤시 500MB -> 

# Reference
- https://longlivedrgn-miro.tistory.com/80
- https://velog.io/@heyksw/iOS-RxSwift-와-UI-Cell-을-함께-사용할때-생각할-것들