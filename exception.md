# Java - 예외처리

# 예외 처리

Java에서는 프로그램 실행 중에 발생할 수 있는 예상치 못한 상황을 처리하기 위한 예외 처리 기능을 제공한다. 해당 기능에 대해서 한 번 정리하고자 한다.

## 필요성
프로그램을 작성하다보면 정상 흐름과 예외 흐름이 섞여 있는 경우가 많다. 이런 경우에는 코드를 이해하기가 쉽지 않다. 정상적인 흐름을 한 눈에 볼 수 있어야 가독성도 향상되고, 원활한 협업도 가능하다.

만약, Java에서 이러한 예외 처리 기능을 제공하지 않는다면 개발자들은 각 예외 상황에 맞는 반환 값을 작성해서 예외 흐름을 작성해야 할 것이다.
```java
String connectResult = client.connect();

if (isError(connectResult)) {
		System.out.println("[네트워크 오류 발생] 오류 코드: " + connectResult);
	} else {
		String sendResult = client.send(data);
	if (isError(sendResult)) {
		System.out.println("[네트워크 오류 발생] 오류 코드: " + sendResult);
	}
}
```

위 코드를 보면 어떤 코드가 정상 흐름이고, 예외 흐름인지 구분이 잘 되지 않는다. 또한 코드의 양도 상당히 많다.

Java는 이러한 문제를 해결하기 위해 예외 처리 메커니즘을 제공한다.

# Java를 살펴보자.

Java에서는 예외도 객체로 다룬다.

크게 Exception과 Error로 나뉘는데, 이 둘은 모두 최상위 예외인 `Throwable`을 상속하고 있다.
```java
public class Throwable implements Serializable
...
public class Exception extends Throwable
... 
public class Error extends Throwable
```

> 모두 `java.lang` 패키지 하위에 위치한다.

## `Exception`과 `Error`의 차이
이 둘을 해석하면 예외와 오류다. 단어의 의미에서 유추할 수 있듯이, `Error`는 애플리케이션에서 복구가 불가능한 시스템 예외다. `IOError`, `OutOfMemoryError`가 대표적인 예시다. 반면 `Exception`은 애플리케이션 내에서 처리 하거나, 밖으로 던지는 등 복구 방법이 존재한다.

## `Exception`

`Exception`은 두 가지 종류로 나뉜다. 체크 예외와 언체크 예외로 나뉜다.

체크 예외는 `Exception`을 상속하지만 `RuntimeException`을 상속하지 않은 예외들만 체크 예외로 분류된다. 반면, `RuntimeException`과 그 하위 예외는 모두 언체크 예외이다. (런타임 예외라고도 부른다.)

체크 예외는 발생한 예외를 프로그래머가 명시적으로 처리해야한다. 그렇지 않으면 컴파일 에러가 발생한다. 반면 언체크 예외는 발생한 예외를 명시적으로 처리하지 않아도 된다. 컴파일러가 이는 체크하지 않는다.

체크 예외는 컴파일러가 이를 체크하기 때문에 훌륭한 안전 장치가 될 수 있다. 하지만 모든 체크 예외를 잡거나 처리해야 하므로 프로그래머 입장에서는 굉장히 번거롭다.

### 예외 처리 방법
예외를 처리하는 방법은 두 가지다. 예외를 잡아서 처리하거나, 밖으로 던지면 된다. 예시 코드는 다음과 같다.

```java
// 예외 잡아서 처리
public void callCatch() {
    try {
        client.call();
    } catch (MyCheckedException e) {
        System.out.println("예외 처리, message=" + e.getMessage());
    }
    System.out.println("정상 흐름");
}

// 밖으로 던지기
public void callThrow() throws MyCheckedException {
    client.call();
}
```
잡아서 처리할 때는 `catch`를 사용하고, 이를 밖으로 던질때는 `throws`를 통해 예외를 던진다.

> 예외도 객체 이므로 `new` 키워드를  통해 생성한 뒤, 사용해야한다.

```java
public void call() throws MyCheckedException {
    throw new MyCheckedException("ex");
}
```
예외도 객체이므로, 상속 개념이 예외에도 적용 된다. 상위 예외를 잡거나 던질 때, 그 자식 예외까지 한 번에 처리할 수 있다. `Exception`을 상속받은 예외는 체크 예외가 된다.

```java
// 예외 잡아서 처리
public void callCatch() {
    try {
        client.call();
    } catch (Exception e) {
        System.out.println("예외 처리, message=" + e.getMessage());
    }
    System.out.println("정상 흐름");
}

```
위와 같이 `MyCheckedException`의 상위 예외인 `Exception`을 통해서도 `MyCheckedException`을 잡을 수 있다.

>  `Throwable`을 통해 예외를 잡아버리면 되지 않을까?
> -> `Throwable`의 자식인 `Error`까지 잡게 되기 때문에 문제가 된다.  (`Error`는 복구 불가능)

## 언체크 예외
`RuntimeException`과 그 하위 예외는 언체크 예외로 분류된다. 말 그대로 컴파일러가 이를 체크하지 않는다는 의미이다. 기본적으로는 체크 예외와 동일하지만, 이는 예외를 던지는 `throws`를 생략해도 된다. 생략한 경우, 자동으로 예외를 던진다.

> 체크 예외의 경우, 하나의 메서드에 여러 개의 예외를 던져야 하는 상황이라면, 모든 예외를 다 명시해야 한다.

```java
public void call() {
    throw new MyUncheckedException("ex");
}
```
위와 같이 `throws`를 생략해도 된다.

```java
public void callThrow() {
    client.call();
}

public void callCatch() {
    try {
        client.call();
    } catch (MyUncheckedException e) { // MyUncheckedException의 자식들도 여기서 잡을 수 있음.
        System.out.println("예외 처리, message=" + e.getMessage());
    }
    System.out.println("정상 흐름");
}
```

필요한 경우, 예외를 잡아서 처리하면 된다. 예외를 잡지 않으면 자연스럽게 상위로 넘어간다. 
