# 예외 처리 적용


# 예제 코드
예외 처리를 적용해보자. 먼저, 체크 예외를 하나 정의 했다.
```java
public class CustomCheckException extends Exception{

    private String code;

    public CustomCheckException(String message, String code) 		
        this.code = code;
        super(message);
    }
    
    public String getCode() {
        return code;
    }
}
```
예외도 객체이므로 필요한 필드와 메서드를 가질 수 있다.

다음은 클라이언트 코드다.
```java
public class Client {

    private final String address;
    public boolean connectError;
    public boolean sendError;

    public Client(String address) {
        this.address = address;
    }

    public String connect() throws CustomCheckException {
        if (connectError) {
            throw new CustomCheckException("connectError", address + " 서버 연결 실패")
        }
        System.out.println(address + "연결 성공");
        return "success";
    }

    public String send(String data) throws CustomCheckException {
        if (sendError) {
            throw new CustomCheckException("sendError", address + " 서버에 데이터 전송 실패: " + data);
        }
        System.out.println(address + " 서버에 데이터 전송" + data);
        return "success";
    }
    
    public void disconnect() {
        System.out.println(address + "서버 연결 해제");
    }

    public void initError(String data) {
        if (data.contains("error1"))
            connectError = true;
        if (data.contains("error2"))
            sendError = true;
    }
}
```

다음은 서비스다.
```java
public class Service {

    public void sendMessage(String data) throws CustomCheckException {
        String address = "http://example.com";
        Client client = new Client(address);
        
        client.initError(data);
        
        client.connect();
        client.send(data);
        client.disconnect();
    }
}
```

마지막으로 메인이다.
```java
public class Main {

    public static void main(String[] args) throws CustomCheckException {
        Service service = new Service();
        Scanner scanner = new Scanner(System.in);
        while (true) {
            System.out.print("전송할 문자 : ");
            String input = scanner.nextLine();

            if (input.equals("exit")) break;

            service.sendMessage(input);
            System.out.println();
        }

        System.out.println("정상 종료");
    }
}
```

# 실행
먼저 Main을 실행시켜보자.

## 문제점
현재 `CustomCheckException`은 따로 잡지 않고, 바깥으로 계속 던지고 있다. 만약 `error1` 이나 `error2`를 콘솔에 입력한다면, 프로그램은 스택 트레이스를 출력하고 종료한다.
```java
전송할 문자 : Exception in thread "main" stduy.exception.example.CustomCheckException: connectError
	at stduy.exception.example.Client.connect(Client.java:15)
	at stduy.exception.example.Service.sendMessage(Service.java:12)
	at stduy.exception.example.Main.main(Main.java:16)
```
또한, 예외 발생 시 현재 획득 했던 모든 연결을 해제하지 않은 상태로 종료됐다. 이러한 연결은 프로그램이 종료된다고 해서 자동으로 해제되지 않는다. 직접 명시적으로 해제해야한다.

> 연결을 해제하지 않으면, 네트워크 연결 자원이 고갈 될 수 있다.

최종적으로 내가 원하는 목표는 다음과 같다.
- 예외 발생 시, 이를 정상 흐름으로 복구
- 어떤 경우에도 최종적으로는 연결 해제

하나 씩 적용해보자.

### 정상 흐름 복구
예외 발생 시, 이를 정상 흐름으로 복구 시키기 위해서는 `try-catch`를 사용하면 된다. `try` 블럭에는 정상 흐름을, `catch` 블럭에는 예외 흐름을 작성하면 된다.

이렇게 예외가 발생 하더라도, 해결 후 정상 흐름으로 복귀할 수 있도록 코드를 작성할 수 있다.
```java
public class Service {

    public void sendMessage(String data) throws CustomCheckException {
        String address = "http://example.com";
        Client client = new Client(address);

        client.initError(data);

        try {
            client.connect();
        } catch (CustomCheckException e) {
            // 예외 관련 처리
        }

        try {
            client.send(data);
        } catch (CustomCheckException e) {
            // 예외 관련 처리	 
        }
        client.disconnect();	
    }
}
```

하지만 아직은 해당 코드의 정상 흐름과 예외 흐름을 쉽게 구분할 수 없어 코드의 가독성이 크게 떨어진다. 이런 경우에는 하나의 `try` 블록에 정상 흐름을 모두 담으면 된다.
```java
public class Service {

    public void sendMessage(String data) throws CustomCheckException {
        String address = "http://example.com";
        Client client = new Client(address);

        client.initError(data);
        try {
            client.connect();
            client.send(data);
            client.disconnect();
        } catch (CustomCheckException e) {
            // 예외 관련 처리
        } 
    }
}
```
> `catch`는 해당 예외 뿐 만 아니라 그 하위 예외까지 잡을 수 있다.

하지만, 중간에 예상치 못한 다른 에러가 발생한다면 `disconnect`의 호출 유무를 보장할 수 없다. 결국 `catch` 하지 못한 에러는 바깥으로 던져지고, 이로 인해 결국 프로그램은 자원을 반납하지 않은 채 종료 될 것이다.

### 자원 반환 문제
자원을 반드시 반환하려면 `finally` 기능을 사용하면 된다. 사용 방법은 다음과 같다.
```java
try {
	//정상 흐름
} catch {
	//예외 흐름
} finally {
	//반드시 호출해야 하는 마무리 흐름
}
```
`try` 블럭을 시작하기만 하면, `finally` 블럭은 어떤 경우라도 반드시 호출된다. 심지어 `try-catch`에서 잡을 수 없는 예외라도 `finally`는 반드시 호출된다.

한 번 위 코드를 수정해보자. 다음과 같다.
```java
public class Service {

    public void sendMessage(String data) throws CustomCheckException {
        String address = "http://example.com";
        Client client = new Client(address);

        client.initError(data);
        try {
            client.connect();
            client.send(data);
        } catch (CustomCheckException exception)  {
            // 예외 관련 처리
        } finally {
            client.disconnect();
        }
    }
}
```

`finally` 키워드를 통해 사용한 자원을 반드시 반환할 수 있도록 명시할 수 있다. 


