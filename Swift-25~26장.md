# 25장 익스텐션

사용자 정의 자료형을 확장이 목적인 기능으로 이미 존재하는 클래스, 구조체, 열거형, 프로토콜 등등 수정 없이 기능을 추가하는 것을 말한다.
**직접 수정할 수 없는 경우, 구현이 복잡할 때 기능별로 분리하는 용도로 사용**


```swift
 extension 확장 형식, [ 프로토콜1], [프로토콜2] { //코드 }
```

#### 할 수 있는것
- Computed type/instance Propertie 추가
- Instance/type 메소드 정의
- 새로운 이니셜라이즈 제공
- 서브스크립트 정의
- 열거형 자료형 정의 및 사용
- 기존 유형에 프로토콜 적합성 만들기

### Computed Properties

```swift
extension Double {
    var km: Double { return self * 1_000.0 }
    var m: Double { return self }
    var cm: Double { return self / 100.0 }
    var mm: Double { return self / 1_000.0 }
    var ft: Double { return self / 3.28084 }
}
let oneInch = 25.4.mm
print("One inch is \(oneInch) meters")
// Prints "One inch is 0.0254 meters"
let threeFeet = 3.ft
print("Three feet is \(threeFeet) meters")
// Prints "Three feet is 0.914399970739201 meters"

let aMarathon = 42.km + 195.m
// 42000.0 + 195.0

print("A marathon is \(aMarathon) meters long")
// Prints "A marathon is 42195.0 meters long"
```

### 초기화

```swift
struct Size {
    var width = 0.0, height = 0.0
}
struct Point {
    var x = 0.0, y = 0.0
}
struct Rect {
    var origin = Point()
    var size = Size()
}

//아래와 같이 초기화가 가능하다.
let defaultRect = Rect()
let memberwiseRect = Rect(origin: Point(x: 2.0, y: 2.0),
                          size: Size(width: 5.0, height: 5.0))
//여기에 다른 초기화 방식을 추가하려 하면 다음과 같이 선언하고 사용한다.
extension Rect {
    init(center: Point, size: Size) {
        let originX = center.x - (size.width / 2)
        let originY = center.y - (size.height / 2)
        self.init(origin: Point(x: originX, y: originY), size: size)
    }
}                          

let centerRect = Rect(center: Point(x: 4.0, y: 4.0),
                      size: Size(width: 3.0, height: 3.0))
// centerRect's origin is (2.5, 2.5) and its size is (3.0, 3.0)
```

### 메소드
기존 메소드에 추가로 다른 메소드 추가하기

```swift
extension Int {
    func repetitions(task: () -> Void) {
        for _ in 0..<self {
            task()
        }
    }
}

3.repetitions {
    print("Hello!")
}
// Hello!
// Hello!
// Hello!

extension Int {
    mutating func square() {
        self = self * self
    }
}
var someInt = 3
someInt.square()
// someInt is now 9
```

### 열거형
```swift
extension Int {
    enum Kind {
        case negative, zero, positive
    }
    var kind: Kind {
        switch self {
        case 0:
            return .zero
        case let x where x > 0:
            return .positive
        default:
            return .negative
        }
    }
}

func printIntegerKinds(_ numbers: [Int]) {
    for number in numbers {
        switch number.kind {
        case .negative:
            print("- ", terminator: "")
        case .zero:
            print("0 ", terminator: "")
        case .positive:
            print("+ ", terminator: "")
        }
    }
    print("")
}
printIntegerKinds([3, 19, -27, 0, -6, 0, 7])
// Prints "+ + - 0 - 0 + "
```

# 26장 제네릭

자료형에 의존하지 않는 범용 코드 작성하여 **재사용성**과 **편의성** 높이는 것
특히 컬렉션 자료형이 대표적인 제네릭으로 구현 되어있다.


### 기본형
<> 사이에 T 와같은 문자를 이용해 일반화할 자료형을 지정하는 방식으로 다른 언어와 같다.

```swift
struct Color<T> {
	var red: T
	var green: T
	var blue: T
}

let intColor = Color(red: 128, green: 90, blue: 200)
// Color<Int> Call

let doubleColor = Color(red: 128.0, green: 80.0, blue: 200.0)
// Color<Double> Call
```

### 형식 제약
일반적으로  T를 사용하여 타입에 상관없는 형태를 이용하는데 특정연산시 사용할 수 없는 타입이 들어오는 경우를 막기위해서 사용하는 것을 말한다. 
제약은 클래스와 프로토콜만 가능하다.

```swift
// ==을 지원하지 않는 타입이 들어올 수 있기 때문에 Equatable로 강제한다.
func compare<T: Equatable>(lhs: T, rhs: T) -> Bool {
	print("compare generic")
	return lhs == rhs 
}

let intColor = Color(red: 128, green: 90, blue: 200)
// Color<Int> Call

let doubleColor = Color(red: 128.0, green: 80.0, blue: 200.0)
// Color<Double> Call
let result = compare(lhs: intColor, rhs: doubleColor) //Error

let black= Color(red: 0, green: 0, blue: 0)
let white = Color(red: 255, green: 255, blue: 255)
let result = compare(lhs: black, rhs: white) 
//Error Color 구조체가 Equatable 프로토콜을 이용하지 않기 때문
//따라서 아래와 같이 구조체를 수정후 진행

extension Color<T: Equatable> : Equatable {
	static func ==<T>(lhs: Color<T>, rhs: Color<T>) -> Bool {
		return lhs.red == rhs.red && lhs.green == rhs.green && lhs.blue == rhs.blue
	}
}

let black= Color(red: 0, green: 0, blue: 0)
let white = Color(red: 255, green: 255, blue: 255)
let result = compare(lhs: black, rhs: white) 
// false
```

### 특수화
제네릭 함수와 동일한 이름 가지고 있고 파라미터의 자료형이 특정된 함수를 구현하는 것

```swift
//위에 선언한 compare에 아래와 같은 함수를 하나 더 두고 함수 호출시 결과가 다르다.
func compare<Int>(lhs: Int, rhs: Int) -> Bool {
	print("compare Int")
	return lhs == rhs 
}
```

### Stack

```swift
//일반적인 스택
struct IntStack {
    var items = [Int]()
    mutating func push(_ item: Int) {
        items.append(item)
    }
    mutating func pop() -> Int {
        return items.removeLast()
    }
}

//제너릭 스택
struct IntStack<T> {
    var items = [T]()
    mutating func push(_ item: T) {
        items.append(item)
    }
    mutating func pop() -> T {
        return items.removeLast()
    }
}

extension Stack {
    var topItem: Element? {
        return items.isEmpty ? nil : items[items.count - 1]
    }
}
```

### Associated Types
프로토콜을 제네릭으로 선언하는 경우 아래 문법을 선언해야한다.
> associatedtype 연관 형식 이름

## 예제
```swift
protocol Container {
    mutating func append(_ item: ...)
    var count: Int { get }
    subscript(i: Int) -> ... { get }
}
// ...에 어떤게 넣어야하나..

protocol Container<T> {
    mutating func append(_ item: T)
    var count: Int { get }
    subscript(i: Int) -> T { get }
}
//이러면 컴파일 오류. 

protocol Container {
    associatedtype Item
    mutating func append(_ item: Item)
    var count: Int { get }
    subscript(i: Int) -> Item { get }
}
```

```swift
//제네릭 구현 전
struct IntStack: Container {
    // original IntStack implementation
    var items = [Int]()
    mutating func push(_ item: Int) {
        items.append(item)
    }
    mutating func pop() -> Int {
        return items.removeLast()
    }
    // conformance to the Container protocol
    typealias T = Int //중요
    mutating func append(_ item: Int) {
        self.push(item)
    }
    var count: Int {
        return items.count
    }
    subscript(i: Int) -> Int {
        return items[i]
    }
}
//-----------------------
struct Stack<T>: Container {
    // original Stack<T> implementation
    var items = [T]()
    mutating func push(_ item: T) {
        items.append(item)
    }
    mutating func pop() -> T{
        return items.removeLast()
    }
    // conformance to the Container protocol
    mutating func append(_ item: T) {
        self.push(item)
    }
    var count: Int {
        return items.count
    }
    subscript(i: Int) -> T{
        return items[i]
    }
}
```

### Where
연관 형식에 제약을 거는 경우 사용

```swift
//C1의 연관형식과 C2의 연관형식이 같고 C1의 연관형식이 Equatable인 경우
func allItemsMatch<C1: Container, C2: Container>
    (_ someContainer: C1, _ anotherContainer: C2) -> Bool
    where C1.T== C2.Item, C1.T: Equatable {
        
        // Check that both containers contain the same number of items.
        if someContainer.count != anotherContainer.count {
            return false
        }
        
        // Check each pair of items to see if they're equivalent.
        for i in 0..<someContainer.count {
            if someContainer[i] != anotherContainer[i] {
                return false
            }
        }
        
        // All items match, so return true.
        return true
}


//T는 Equatable 프로토콜을 채용한 경우에만 사용가능하게 하려는 경우 아래와 같이 구현
extension Stack where T: Equatable {
    func isTop(_ item: T) -> Bool {
        guard let topItem = items.last else {
            return false
        }
        return topItem == item
    }
}
```

reference : https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/Generics.html#//apple_ref/doc/uid/TP40014097-CH26-ID179
