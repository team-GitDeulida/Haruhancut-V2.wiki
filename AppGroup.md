## App Group
> 애플이 제공하는 공용 컨테이너이다.

## 기본 앱 샌드박스 구조
```swift
App Sandbox
 └ Documents
Widget Sandbox
 └ Documents
```
- 기존 앱과 Extension의 경우 각각 서로의 컨테이너를 가지고 있으며 서로 직접 엑세스 할 수 었다.
- App Group을 활성화 시키면 데이터 공유를 할 수 있다.

## App Group을 활성화하면
```swift
Shared Container (App Group)

group.com.myapp.shared
 ├ image1.png
 ├ data.json
 └ userdefaults
```
- App, Widget, Extension 모두 접근 할 수 있다.

## App Group + Filemanager
```swift
// App에서 저장
func saveImage(_ image: UIImage) {
    /// private/var/mobile/Containers/Shared/AppGroup/XXXX/
    guard let containerURL = FileManager.default
        .containerURL(forSecurityApplicationGroupIdentifier: "group.com.myapp.shared")
    else { return }
    
    let fileURL = containerURL.appendingPathComponent("photo.png")
    
    if let data = image.pngData() {
        try? data.write(to: fileURL)
    }
}

// Widget에서 읽기
func loadImage() -> UIImage? {
    
    guard let containerURL = FileManager.default
        .containerURL(forSecurityApplicationGroupIdentifier: "group.com.myapp.shared")
    else { return nil }
    
    let fileURL = containerURL.appendingPathComponent("photo.png")
    
    let data = try? Data(contentsOf: fileURL)
    
    return data.flatMap { UIImage(data: $0) }
}
```
- 파일 기반공유
- 이미지, json, 캐시 등 큰 데이터에 유용하다.

## App Group + UserDefaults
```swift
// 기본 UserDafaults는 앱별로 분리되어 공유가 되지않는다
// AppGroup을 사용하는 shared UserDefaults를 만들 수 있다
// App에서 저장
let sharedDefaults = UserDefaults(suiteName: "group.com.myapp.shared")
sharedDefaults?.set("Hello Widget", forKey: "message")

// Widget에서 읽기
let sharedDefaults = UserDefaults(suiteName: "group.com.myapp.shared")
let message = sharedDefaults?.string(forKey: "message")

// App에서 저장2
// Data도 저장 가능하지만 작은데이터용이라 비권장
if let data = image.pngData() {
    sharedDefaults?.set(data, forKey: "image")
}

// Widget에서 읽기2
if let data = sharedDefaults?.data(forKey: "image") {
    let image = UIImage(data: data)
}
```
- 간단한 key-value 방식이다.
- Bool, Int, String, Double, Data등에 활용된다.

## Reference
- https://minjae1995.tistory.com/70
- https://zeddios.tistory.com/349
- https://velog.io/@yuiop1029/iOS-AppGroup을-켜면-어디까지-공유가-될까
- https://ho8487.tistory.com/131