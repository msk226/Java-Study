# 메모리 가시성


## `volatile`
Java는 `volatile` 라는 키워드를 제공한다. `volatile`는 휘발성의, 혹은 변하기 쉬운 이라는 의미를 가지고 있다고 한다. 

`volatile`는 Java에서 메모리 가시성 문제를 해결하기 위해 제공된다. 한 번 메모리 가시성 문제를 코드를 통해 살펴보고, `volatile`가 메모리 가시성 문제를 어떻게 해결하는지 정리 할 것 이다. 

먼저 다음 코드를 보자. 
```java
public static void main(String[] args) throws InterruptedException {
    Task task = new Task();
    Thread thread = new Thread(task);

    thread.start();
    sleep(1000);

    task.flag = false;
    System.out.println("Task flag is set to false");
}

static class Task implements Runnable {

    boolean flag = true;

    @Override
    public void run() {
        while (flag) {
        }
        System.out.println("Thread is terminated");
    }
}
```
먼저 메인 Thread가 Task를 실행한다. 이후 1초 대기한 뒤, Task의 `flag`를 비활성화 시켜 해당 Thread를 중지시키려고 한다. 코드만 봤을 때는 크게 문제가 없어 보인다. 실행해보자. 

```
> Task :stduy.thread.Main.main()
Task flag is set to false
```

**작업 스레드는 종료되지 않는다.**

즉, flag를 false로 바꿨음에도 불구하고, 작업 스레드는 여전히 `flag == true`인 상태로 무한 루프를 돌고 있는 것이다. 이 현상이 바로 **메모리 가시성 문제**다.

## 왜 이런 일이 발생할까?
Java에서 각 스레드는 **자신만의 작업 메모리**를 가진다. 그리고 성능을 위해 변수 값을 메인 메모리에서 가져오는 대신, 스레드 로컬 캐시(작업 메모리)에 저장해 두고 사용한다.

메인 스레드는 `flag = false`를 수행했지만, 작업 스레드는 여전히 자신의 작업 메모리에 있는 `flag == true` 값을 참조하고 있다.

이로 인해, 두 스레드가 **서로 다른** flag **값을 보게 되는 문제**가 발생하는 것이다.
또한, 메인 스레드에서 flag를 false로 설정했더라도, 이 값이 **즉시 메인 메모리에 반영되리라는 보장이 없다.** 

언제 반영될지는 JVM과 CPU의 최적화 방식에 따라 다르다.

## Volatile
이러한 문제를 해결하기 위해 Java는 `volatile` 키워드로 기능을 제공한다. 사용 방법은 다음과 같다. 
```java
volatile boolean runFlag = true;
```
변수 타입 앞에 해당 키워드만 추가하면 된다. 

그리고 volatile을 선언하면 다음 두 가지가 보장된다.

1.  **메모리 가시성 보장**: 한 스레드가 flag를 변경하면, 다른 스레드가 즉시 그 변경을 볼 수 있다.
2.  **재정렬 방지**: 컴파일러나 CPU가 명령어 순서를 바꾸는 것을 방지한다.

하지만, 이는 상대적으로 느린 메인 메모리에 접근해야 하기 때문에 성능이 느려지는 단점이 존재한다. 반드시 필요한 곳에만 사용하는 것이 좋다. 

위 실습 코드에 해당 키워드를 추가해보자. 
```java
public static void main(String[] args) throws InterruptedException {
    Task task = new Task();
    Thread thread = new Thread(task);

    thread.start();
    sleep(1000);

    task.flag = false;
    System.out.println("Task flag is set to false");
}

static class Task implements Runnable {

    volatile boolean flag = true;

    @Override
    public void run() {
        while (flag) {
        }
        System.out.println("Thread is terminated");
    }
}
```

실행 결과는 다음과 같다. 
```
> Task :stduy.thread.Main.main()
Thread is terminated
Task flag is set to false
```
정상적으로 작업 	Thread가 종료된 것을 볼 수 있다. 

