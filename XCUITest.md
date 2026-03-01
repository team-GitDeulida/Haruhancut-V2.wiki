# XCUITest
- Xcode에 내장된 UI 테스트 프레임워크로 실제 사용자처럼 앱을 조작하여 테스트를 수행할 수 있다.

### 예시
```swift
import XCTest

class MyAppUITests: XCTestCase {
    
    let app = XCUIApplication()
    
    override func setUpWithError() throws {
        continueAfterFailure = false
        app.launch()
    }
    
    override func tearDownWithError() throws {
        app.terminate()
    }
    
    func testExample() throws {
        // 여기에 테스트 코드를 작성합니다
    }
}
```

### XCTestCase
- UI 테스트 클래스는 반드시 XCTestCase를 상속해야 한다.
- 테스트의 기본 단위
- 각 test 메서드는 독립적으로 실행된다.
- 하나의 test함수는 하나의 시나리오다.

### XCUIApplication
```swift
let app = XCUIApplication()
app.buttons["loginButton"].tap()
``` 
- 실제 앱을 실행하고 제어하는 객체다.
- UI테스트 앱을 외부 프로세스에서 조종한다.
- 모든 UI 접근은 app을 통해 시작된다.
<br/><br/>

# LifeCycle
```swift
// 각 테스트 실행 전에 호출된다
// 테스트 환경 초기화
override func setUpWithError() throws {
    // 실패 시 즉시 중단(연쇄 오류 방지)
    continueAfterFailure = false

    // 앱을 새로 실행
    // 각 테스트는 깨끗한 상태에서 시작
    app.launch()
}

// 반드시 test로 시작해야 함
// 각각 독립적으로 실행됨
// 순서 보장되지 않음
func testExample() throws {

}

// 테스트 종료 후 호출(앱종료)
// 다음 테스트와 상태 분리
override func tearDownWithError() throws {
    app.terminate()
}
```
<br/><br/>

# 테스트 기본 흐름
```swift
setUp → app.launch
↓
test 코드 실행
↓
tearDown → app.terminate
```
<br/><br/>

# Launch Arguments 활용
```swift
// 테스트 코드
// - 지금 UI테스트 중이다
app.launchArguments = [
    "-UITesting",
    "-MockUser",
    "testUser1"
]
app.launch()

// 앱 코드
// ex1)
if CommandLine.arguments.contains("-UITesting") {
    setupTestEnvironment()
}

// ex2)
let arguments = ProcessInfo.processInfo.arguments
if arguments.contains("-MockUser") {
    // 가짜 로그인 세팅
}

// ex3)
let isLoggedIn: Bool = ProcessInfo.processInfo.arguments.contains("-UITesting")

// ex4)
enum AppLaunchArgument {
    static let uiTesting = "-UITesting"
    static let mockUser = "-MockUser"
}

struct AppEnvironment {
    static let arguments = ProcessInfo.processInfo.arguments
    
    static var isUITesting: Bool {
        arguments.contains(AppLaunchArgument.uiTesting)
    }
    
    static var isMockUser: Bool {
        arguments.contains(AppLaunchArgument.mockUser)
    }
}
```
<br/><br/>

# 요소 찾는 방법

### 예제1
```swift
// 앱코드
loginButton.accessibilityIdentifier = "loginButton"

// 테스트 코드
app.buttons["loginButton"].tap()
```

### 에제2
```swift
// Label 기반 접근
// ❌ 다국어 대응 시 깨질 수 있음
app.buttons["로그인"]
```

### 예제3
```swift
// 계층 탐색
app.collectionViews.cells.element(boundBy: 0)
```

### 자주 쓰는 액션
```swift
// 탭
element.tap()

// 텍스트 입력
textField.tap()
textField.typeText("hello")

// 스와이프
app.swipeUp()
app.swipeDown()

// 대기
XCTAssertTrue(element.waitForExistence(timeout: 3))

// Assertion(검증)
XCTAssertTrue(element.exists)

// 텍스트 비교
XCTAssertEqual(element.label, "완료")

// UI테스트에서 앱 상태 제어가능
/// 테스트
app.launchArguments = ["-UITest", "-MockUID", "test"]
app.launch()

/// 앱 내부
ProcessInfo.processInfo.arguments
```
<br/><br/>

# 동기화 문제
```swift
// 안좋은 예
app.buttons["완료"].tap()
XCTAssertTrue(app.staticTexts["성공"].exists)

// 좋은 예
let success = app.staticTexts["성공"]
XCTAssertTrue(success.waitForExistence(timeout: 5))
```
- UI는 비동기 동작 많음

# launchArguments
```swift
// 앱
ProcessInfo.processInfo.arguments

// 테스트 코드
app.launchArguments = ["-UITest", "-ResetDB"]
```
- 앱 실행 시 전달되는 커맨드라인 인자
- 순서가 존재하는 배열이다.
- 테스트모드, 디버그모드 활성화, 특정기능 켜기 등

# launchEnvironment
```swift
// 앱
ProcessInfo.processInfo.environment

// 테스트 코드
app.launchEnvironment["E2E_USER_UID"] = "abc123"
```
- 앱 실행 시 전달되는 환경 변수 (Environment Variables)
- 딕셔너리
- UID전달, 토큰 전달, 설정값 전달 등


# Reference
- [요기요](https://techblog.yogiyo.co.kr/일하고-있습니다-ios-ui-test-61830646d091)
- [재능넷](https://www.jaenung.net/tree/open/18685)
- [블로그](https://pilgwon.github.io/blog/2018/04/04/Architecting-iOS-XCUITests-for-iPhones-and-iPad.html)
- [블로그](https://github.com/sujinnaljin/TIL/blob/master/Swift/UITest.md)
- [블로그](https://velog.io/@j_aion/SwiftUI-UI-Testing)