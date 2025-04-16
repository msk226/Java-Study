Thread
Thread에 대해 알아보자. 

## Thread 정보 가져오기 
현재 실행중인 Thread의 정보를 얻고 싶다면, 다음과 같은 코드를 사용하면 된다. 
```java
public static void main(String[] args) {
    Thread currentThread = Thread.currentThread();
    System.out.println(currentThread.getName() + " Thread 실행 중...");
}
```

`Thread.currentThread()` 메서드를 통해  현재 Thread의 정보를 가져올 수 있다. 

또한, Thread 클래스도 Thread의 정보를 제공한다. 제공하는 정보는 다음과 같다. 
```java
public static void main(String[] args) {
    Thread currentThread = Thread.currentThread();
    currentThread.getName();
    currentThread.threadId();
    currentThread.getPriority();
    currentThread.getThreadGroup();
    currentThread.getState();
    ...
}
```

먼저, Thread의 이름을 가져올 수 있다. Thread를 생성 하면서 해당 Thread의 이름을 명시해줄 수 있는데, 그렇지 않으면 임의로 이름을 정해준다. 다음과 같이 명시할 수 있다. 
```java
Thread thread = new Thread(new CustomRunnable(), "CustomRunnableThread");

```

다음은 Thread의 ID다. 이는 Thread의 고유 식별자를 반환한다. 이 ID는 JVM 내에서 유일한 값이다. Thread가 생성될 때 할당 되며, 직접 지정할 순 없다. 

다음은 우선순위이다. 우선순위는 1 ~ 10 사이 값으로 설정할 수 있으며, 기본 값은 5이다. 해당 우선순위는 메서드를 통해 수정할 수 있다. 스케줄러는 해당 우선순위를 참고하여 어떤 Thread를 실행할 지 결정한다. 

다음은 Thread Group이다. 해당 Thread가 속한 그룹을 반환하는 메서드이다. Thread는 보통 부모와 같은 그룹에 속하게 된다. 여러 Thread를 하나의 그룹으로 묶어 일괄적으로 종료하는 등 다양한 작업을 수행할 수 있다.  예를 들어,  `ThreadGroup.interrupt()`를 호출하면 해당 그룹 내 모든 Thread에 interrupt가 전달된다. 

다음은 상태이다. 상태는 크게 6가지로 나뉜다. 다음과 같다. Thread 클래스 내 State에 enum으로 정의되어 있다. 
```
NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED
```


## Thread의 상태
Thread의 상태에 대해 자세히 알아보자. 

먼저 NEW는 Thread가 생성 됐지만 아직 시작하지 않은 상태이다. 즉, `start` 메서드를 아직 호출하지 않은 상태다.

다음 RUNNABLE은 말 그대로 실행 가능 상태다. `start` 메서드가 호출되면 해당 상태로 변경된다. 실행될 준비가 되어 있음을 나타내고, 실제로 CPU에서 실행될 수 있는 상태다. Java에서는 OS의 스케줄러 실행 대기열에 있든, CPU에서 실제 실행되고 있든 모두 RUNNABLE 상태다. 

BLOCKED는 다른 Thread에 의해 동기화 락을 얻기 위해 기다리는 상태다. 예를 들어 `synchronized` 블록에 들어가기 위해 락을 얻어야 하는 경우, BLOCKED 상태에 들어간다. 

WAITING은 다른 Thread의 특정 작업이 완료되기를 기다리는 제한 없이 계속 기다리는 상태다.  `wait, join`과 같은 메서드가 호출되면 해당 상태가 된다. 

TIMED_WAITING은 “특정 시간 동안” 다른 Thread의 특정 작업이 완료되기를 기다리는 상태다. 주어진 시간이 경과하거나 다른 Thread가 깨우면 벗어난다. 

TERMINATED는 실행이 완료된 상태다. 정상적으로 종료 되거나 예외가 발생하여 종료된 경우 해당 상태가 된다. 


## Join
`join` 메서드는 다른 스레드가 끝날 때 까지 대기하는 메서드이다. 

1 ~ 100까지 더하는 작업을 수행한다고 가정하자. 2개의 Thread가 작업을 진행한다. 해당 작업은 약 2초 정도 소요된다. 하나의 Thread는 1~50, 다른 Thread는 51 ~ 100까지 담당한다. 두 Thread의 작업 결과는 `main` Thread가 종합해서 사용자에게 전달하는 상황이다. 코드는 다음과 같다. 
```java
import static java.lang.Thread.sleep;

public class Main {
    public static void main(String[] args) {
        SumRunnable sumRunnable1 = new SumRunnable(1, 50);
        SumRunnable sumRunnable2 = new SumRunnable(51, 100);

        Thread thread1 = new Thread(sumRunnable1);
        Thread thread2 = new Thread(sumRunnable2);

        thread1.start();
        thread2.start();

        System.out.println(sumRunnable1.result);
        System.out.println(sumRunnable2.result);

        System.out.println(sumRunnable1.result + sumRunnable2.result);
    }

    static class SumRunnable implements Runnable {
        int start, end;
        int result = 0;

        public SumRunnable(int start, int end) {
            this.start = start;
            this.end = end;
        }

        @Override
        public void run() {
            try {
                int sum = 0;
                sleep(2000);
                for (int i = start; i <= end; i++) {
                    sum += i;
                }
                result = sum;
            } catch (InterruptedException e) {
                throw new RuntimeException(e);
            }
        }
        
    }
}

```

실행 결과는 다음과 같다. 
```
> Task :stduy.thread.Main.main()
0
0
0
```
계산이 전혀 진행되지 않았다.

 `main` Thread는 두 Thread의 작업이 끝날 때 까지 기다리지 않고 `result` 값을 참조하기 때문에 원하지 않는 결과가 나온 것 이다. 원하는 결과를 얻기 위해서 `main` Thread는 두 Thread가 작업을 마무리할 때 까지 대기한 뒤, 그 이후에 값을 참조해야한다. 그러기 위해서는 `join` 메서드를 사용하면 된다. 

```java
public static void main(String[] args) throws InterruptedException {
    SumRunnable sumRunnable1 = new SumRunnable(1, 50);
    SumRunnable sumRunnable2 = new SumRunnable(51, 100);

    Thread thread1 = new Thread(sumRunnable1);
    Thread thread2 = new Thread(sumRunnable2);

    thread1.start();
    thread2.start();

    thread1.join();
    thread2.join();

    System.out.println(sumRunnable1.result);
    System.out.println(sumRunnable2.result);

    System.out.println(sumRunnable1.result + sumRunnable2.result);
}
```

위 코드의 실행 결과는 다음과 같다. 
```java
> Task :stduy.thread.Main.main()
1275
3775
5050
```

원하는 결과를 얻었다. 해당 Sum 작업이 10초가 걸리더라도 `main` Thread는 대기하게 된다. 

하지만 무작정 끝날 때 까지 기다리는 것은 비효율적이다. 그래서 `join` 메서드에 정수 파라미터를 입력하면, 해당 ms만큼 대기 하게 된다. 


## 인터럽트 

Thread의 작업을 중간에 중단하고 싶다거나 `sleep`으로 잠들어 있는 Thread를 깨우고 싶다면 인터럽트를 사용하면 된다.  

인터럽트를 사용하면 WAITING, TIMED_WAITING 같은 대기 상태의 Thread를 깨워서 작동하는 RUNNABLE 상태로 바꿀 수 있다. 

다음 코드를 보자. 
```java
public static void main(String[] args) {
    Thread thread = new Thread(new SleepRunnable());
    thread.start();

    thread.interrupt();
}

static class SleepRunnable implements Runnable {

    @Override
    public void run() {
        try {
            sleep(10000);
        } catch (InterruptedException e) {
            System.out.println(Thread.currentThread().getName() + " Thread interrupted.");
            System.out.println(Thread.currentThread().getState());
			System.out.println(Thread.currentThread().isInterrupted());
            throw new RuntimeException(e);
        }
    }
}

```

실행 결과는 다음과 같다. 
```java
> Task :stduy.thread.Main.main()
Thread-0 Thread interrupted.
RUNNABLE
false
... 
Exception in thread "Thread-0" java.lang.RuntimeException: java.lang.InterruptedException: sleep interrupted
```
Thread-0은 sleep으로 인해 **TIMED_WAITING 상태에 있다가**, interrupt()로 인해 InterruptedException이 발생하면서 **예외 처리를 위해 다시 RUNNABLE 상태로 진입해 실행되었다.**


### interrupt()는 무조건 예외를 발생시키지 않는다
`interrupt()`를 호출했다고 해서 항상 `InterruptedException`이 발생하는 것은 아니다. 다음과 같은 메서드들만 인터럽트 발생 시 `InterruptedException`을 던진다:
* `Thread.sleep()`
* `Object.wait()`
* 1Thread.join()`

⠀반면, 일반적인 루프나 계산 작업 중인 Thread에는 `interrupt()` 호출만으로는 예외가 발생하지 않고, 개발자가 수동으로 `Thread.isInterrupted()`를 체크해서 처리해야 한다.

### **인터럽트 상태가 `false`인 이유는?**
`InterruptedException`이 발생하면, JVM은 **해당 Thread의 interrupt 상태(interrupted flag)를 자동으로 초기화(false로 리셋)** 한다.

즉, 예외가 발생하는 순간 interrupt 플래그는 이미 목적을 달성했기 때문에, 이후 반복적인 인터럽트 처리를 막기 위해 JVM이 직접 플래그를 초기화해준다.

### `Thread.interrupted()` vs `isInterrupted()`
보기에는 비슷해보이지만 다른 메서드다. `Thread.interrupted()`는 현재 Thread의 interrupt 상태를 반환하고, flag를 초기화한다. 실제 코드는 다음과 같다. 
```java
public static boolean interrupted() {
    return currentThread().getAndClearInterrupt();
}
```
내부적으로 `getAndClearInterrupt()` 메서드를 호출한다. 이를 통해 flag 상태를 초기화 시킨다. 

반면 `isInterrupted`는 해당 Thread의 interrupt 상태를 반환하지만, flag는 유지된다.
