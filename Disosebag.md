# 캐시 메모리 제한 설정
```swift
ImageCache.default.memoryStorage.config.totalCostLimit = 100 * 1024 * 1024 // 100MB
ImageCache.default.memoryStorage.config.countLimit = 100
```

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
- https://yanni13.tistory.com/70
- https://jife98.tistory.com/78
- https://minjae1995.tistory.com/51
- https://picelworld.tistory.com/12
- https://velog.io/@dev_jane/CollectionView-Diffable-DataSource와-Hashable에-대해서
- https://velog.io/@s_sub/새싹-iOS-16주차RxSwift-Dispose
- https://youngjoo00.tistory.com/5