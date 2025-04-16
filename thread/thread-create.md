# Thread
Java에서의 Thread에 대해 알아보자. 

## Thread 생성
Thread를 생성하는 방법에는 크게 두가지가 있다. 다음과 같다. 
- Thread 상속
- Runnable 인터페이스 구현

  
자바는 모든 것을 객체로 다룬다. 예외도 객체로 다루듯이 Thread도 객체로 다룬다. 하나씩 살펴보자. 

### Thread 상속 
먼저 Thread 클래스를 상속하는 방법을 살펴보자. 코드는 다음과 같다. 
```java
public class CustomThread extends Thread{

    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + " Thread 실행 중...");
    }
}
```

해당 Thread를 실행하는 방법은 다음과 같다. 
```java
public class Main {
    public static void main(String[] args) {
        Thread currentThread = Thread.currentThread();
        System.out.println(currentThread.getName() + " Thread 실행 중...");
        CustomThread customThread = new CustomThread();
        customThread.start();
    }
}
```
main Thread와 생성한 Thread를 구분하기 위해서 코드를 조금 더 추가했다. 위 코드의 실행 결과는 다음과 같다. 
```
> Task :stduy.thread.Main.main()
main Thread 실행 중...
Thread-0 Thread 실행 중...
```
새로운 Thread가 생성되어 실행되는 것을 볼 수 있다. 

`main` Thread가 `CustomThread` 객체를 생성한 뒤, `start` 메서드를 호출한다. 이후, 스택 공간을 할당하고, 작업을 진행한다. Thread 생성 시 이름을 명시하지 않으면, 임의로 이름을 부여한다. 위 경우 이름을 명시하지 않았기 때문에 임의 이름을 부여받았다. 

### start() vs run()
Thread 클래스에는 `run`과 `start` 메서드가 존재한다. 재정의한 메서드는 `run`인데 왜 사용하는 메인 클래스에서는 `start` 메서드를 호출할까?

`run` 메서드는 해당 로직을 바로 실행하는 메서드이다. 즉, `main` Thread가 `customThread`의 `run` 메서드를 호출 하게 된다면, 그것은 쓰레드를 새로 생성하여 실행시키는 것이 아닌, `main` 쓰레드 본인이 `run` 메서드를 실행한다. 

우리가 원하는 결과는 새로운 Thread가 `run` 메서드를 실행하는 것일 것이다. 그러기 위해서는 `start` 메서드를 사용하면 된다. `start` 메서드의 설명을 잘 읽어보면, 현재 Thread와 별도의 Thread를 생성해서 작업을 실행한다고 나와있다. 

즉, 별도의 Thread에서 `run` 메서드를 실행시키고 싶다면,  `start`  메서드를 실행해야한다. 


## Runnable 구현
Thread를 생성하는 두번째 방법은 Runnable 인터페이스를 구현하는 것이다. Thread 클래스를 상속받아 구현하는 방법과 크게 다르지는 않다. 코드는 다음과 같다. 

```java
public class CustomRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + " Thread is running...");
    }
}
```

해당 Thread를 실행하는 방법은 다음과 같다. 
```java
public class RunnableMain {
    public static void main(String[] args) {
        Thread currentThread = Thread.currentThread();
        System.out.println(currentThread.getName() + " Thread 실행 중...");

        Thread thread = new Thread(new CustomRunnable());
        thread.start();
    }
}
```

Thread 클래스 상속과 차이점이라면 Thread 클래스 상속은 비교적 간단하지만, 이미 다른 클래스를 상속받고 있다면 Thread 클래스를 상속할 수 없다는 문제가 발생한다. 이는 유연성이 굉장히 떨어지는 방법이다. 

반면, 인터페이스를 사용하면 상속도 자유롭고, 코드 분리도 가능하고, 여러 Thread가 동일한 Runnable 객체를 공유할 수 있다. 

Runnable 인터페이스는 함수형 인터페이스이므로 람다식을 사용해서 쉽게 구현할 수 있다. 코드는 다음과 같다. 
```java
public class RunnableMain {
    public static void main(String[] args) {
        Thread currentThread = Thread.currentThread();
        System.out.println(currentThread.getName() + " Thread 실행 중...");

        Thread thread = new Thread(() -> System.out.println(Thread.currentThread().getName() + " Thread is running..."));
        thread.start();
    }
}
```


