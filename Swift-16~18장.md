# 16장 구조체와 클래스

Swift에서는 클래스와 구조체가 거의 같은 기능을 가지고있다. 하나의 새로운 사용자정의 데이터 타입을 만드는 것.

Swift에서 구조체와 클래스의 차이점은 구조체는 값이 전달될 때 복사본이 생성되며
클래스는 주소값이 전달된다. 또한 구조체는 초기화를 하지 않고 선언하며 클래스는 초기화를 하고 선언해야한다.

### 공통점
* 프로퍼티, 메서드, 서브스크립트 정의 
* 이니셜라이저 정의 
* 익스텐션을 통해 확장 가능 
* 특정 프로토콜 준수 가능

### 차이점
* 구조체는 상속 불가 
* 구조체는 타입캐스팅 안됨 
* 구조체는 값 타입, 클래스는 참조 타입

구조체
---
여러가지 타입의 변수를 가지고있는 것

> 구조체 형태:
> struct 구조체명 { 속성, 메소드, 생성자, 서브스크립트 }
 
 Swift는 구조체 멤버의 값을 읽거나 할당하기 전에는 반드시 유효한 값으로 초기화 되어야 한다.

### 구조체 예제
```swift
struct Point {
 var x: Int
 var y: Int
}

let startPoint = Point(x: 10, y: 20)
var endPoint = startPoint

endPoint.x = 100
endPoint.y = 100

// start Point : 10, 20
// end Point : 100, 100

startPoint.x = 100  //Error

```
#### 응용
* 함수에서 반환값이 여러개로 전달해야하는 경우, 적은 수의 데이터를 저장하는 용도로 사용
* 연관된 간단한 값의 집합을 캡슐화하는 것이 목적일 때
* 캡슐화된 값이 참조되는 것보다 복사되는 것이 합당할 때
* 구조체에 저장된 프로퍼티가 복사되는 것이 합당할 때
* 상속될 필요가 없을때
 

클래스
---

여러가지 타입의 변수 및 메소드를 가지고 있는 것
> 클래스 형태:
> class 클래스명: [상위클래스명] { 속성, 메소드, 생성자, 서브스크립트, 소멸자 } 

### 클래스 예제
``` swift
class Point {
 var x = 0
 var y = 0

 func showValue() {
   print( "x : \(x) y: \(y)" )
 }
 deinit {
     print( "Point 클래스의 인스턴스 소멸" )
 }
}

class AddPoint: Point {
 var z = 0

 override func showValue() {
	 print( "x : \(x) y: \(y)" )
 }
}

let startPoint = Point()
var endPoint = startPoint

endPoint.x = 100
endPoint.y = 100

// start Point : 100, 100
// end Point : 100, 100

let endPoint2 = startPoint
endPoint2.x = 200
endPoint2.y = 200

// start Point : 200, 200
// end Point : 200, 200

let startPoint2 = AddPoint()
startPoint2.x = 100
startPoint2.y = 100
startPoint2.z = 100

//startPoint2 : 100, 100, 100

var startPoint3: Point? = Point()
startPoint3 = nil  // deinit Call

```

# 17장 속성

(1) Stored Property 
일반적인 클래스 또는 구조체에 선언하는 멤버 변수
(2) Lazy Stored Property  
클래스나 구조체가 인스턴스를 생성하더라도 초기화 되지 않고 나중에 초기화되는 변수. 여러 쓰레드에서 동시 접근시 중복 초기화 가능하므로 주의 요망

```swift
 struct Contact {
     var number: Int
     
     init() {
		print("New Contact")
     }	 
 }
 
 class Person {
	 var name = ""
	 var age = 0
	 lazy var contacts = Contact()
	 
	 init() {
		print("New Person")
     }	 	
 }
let jame = Person()  // New Person Call

james.contacts.number = 123 // New Contact Call
```

(3) Computed Property : 
	C#의 프로퍼티와 같은 기능, 자바의 get,set 함수
	
(4) Type Property: 
	static 변수, 모든 객체가 같은 값을 공유

(5)**Property Observer** :  
	값 변경 전후에 특정 코드 실행하는 수단. 
	다른언어의 옵저버 패턴, 통지 패턴, 대리자 패턴 등과 유사
	**willSet, didSet** 으로 구현
 
# 18장 메소드

**셀렉터**
특정 이벤트 발생할 때 실행하거나, 지연시간을 두고 실행해야하는 메소드를 파라미터로 전달할 때 주로 사용합니다.

```swift

let attackSelector = #selector(SuperHero.attack(weapon:target:))
let button = UIButton()
button.addTarget(ironMan, action: attackSelector, forControlEvents: .TouchUpInside)

@objc func attack(weapon: String, target: String?) -> Bool {
	// 값 변경
}
```

