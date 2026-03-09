# WidgetKit
```swift
// 위젯 정의
Widget 
 ↓
// 위젯 설정 방식
Configuration
 ↓
// 데이터 생성
Provider
 ↓
// 위젯 데이터
Entry
 ↓
// 업데이트 스케줄
Timeline
 ↓
// UI
View
```
> iOS 14버전부터 도입된 프레임워크로, 사용자가 홈 화면 및 잠금화면에서 손쉽게 정보를 확인할 수 있는 위젯 개발 기능이다

# Configuration
> WidgetKit에서 위젯을 설정하는 방법은 여러가지다

### Static Configuration
- 위젯의 데이터가 고정되어서 주기적으로 업데이트만 필요한 경우에 사용한다.

### Intent Congifuration
- 위젯의 데이터가 고정적이지 않고 변경할 수 있으며 사용자 개인화가 가능한 위젯을 적용하고 싶을 때에 사용한다.

### AppIntentConfiguration
- iOS 17 이후 방식

# Provider
### placeholder
- 로딩 UI
### getSnapshot
- 미리보기
### getTimeline
- 실제 데이터

# Entry
```swift
struct PhotoEntry: TimelineEntry {
    let date: Date
    let imageData: Data?
}
```
- TimelineEntry 프로토콜을 따른다
- 특정 시점의 위젯 데이터

### Policy 종류
```swift
// 마지막 entry 이후 갱신
.atEnd

// 특정 시간 이후 갱신
.after(Date)

// 갱신 없음
.never
```

# Reference
- https://ios-development.tistory.com/1131
- https://velog.io/@tygerhwang/완료Swift-WidgetKit-이란
- https://plcprogrammer-dy.tistory.com/175
- https://medium.com/@Jager-yoo/ios-위젯-갤러리에서-위젯-노출-순서와-위젯-위치-권한에-대한-실험-20559e997a29
- https://medium.com/@Jager-yoo/ios-위젯-개발의-디테일-차이는-여기에-있다-3260f58a4873
- https://peppo.tistory.com/229