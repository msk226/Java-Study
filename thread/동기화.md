# 동기화 

## `synchronized`

`synchronized`는 여러 Thread가 동시에 같은 자원에 접근할 때 발생하는 동시성 문제를 해결하기 위해 Java가 제공하는 키워드이다. 

멀티스레드를 사용할 때는 이러한 공유 자원에 대한 접근을 적절하게 동기화 해야한다. 

예시를 통해 살펴보자. 아래 코드는 두 개의 Thread가 동시에 계좌에서 출금을 하는 상황이다. 출금 소요 시간은 약 1초라고 가정한다. 만약 1번 Thread가 먼저 계좌에서 인출을 했다면, 잔액은 총 0원이 되고, 2번 Thread는 출금할 수 없어야 한다. 
```java
public static void main(String[] args) throws InterruptedException {
    Account account = new Account(10000);

    Thread thread1 = new Thread(new Task(account));
    Thread thread2 = new Thread(new Task(account));

    thread1.start();
    thread2.start();

    thread1.join();
    thread2.join();

    System.out.println(account.balance);
}

static class Task implements Runnable {
    Account account;

    Task (Account account) {
        this.account = account;
    }

    @Override
    public void run() {
        try {
            account.withdraw(10000);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    }
}

static class Account {
    private int balance;

    public Account(int balance) {
        this.balance = balance;
    }

    public void withdraw(int amount) throws InterruptedException {
        if (balance >= amount) {
            sleep(1000);
            balance -= amount;
        }
    }
}

```

실행 결과는 다음과 같다. 
```
> Task :stduy.thread.Main.main()
-10000
```
0원을 기대했지만, 최종 잔액은 -10,000원이다. 이 상황이 바로 동시성 문제가 발생한 상황이다. 
> 항상 -10,000원이 나오는 것은 아니다. 스레드 스케줄링에 따라 달라질 수 있다.

만약 1번 Thread가 출금 하기 위해 1초간 작업을 처리 하고 있는 와중에 2번 Thread가 출금을 시도하면, 아직 1번 Thread가 잔액을 감소시키지 않았기 때문에 2번 Thread는 검증 로직을 통과하게 된다. 

따라서 두 Thread 모두 출금에 성공하고, 최종 잔액은 -10,000원이 되는 것이다. 

## 공유 자원 
잔액은 여러 Thread가 공유해서 사용하는 공유 자원이다. 따라서 출금 로직을 수행하는 중, 다른 Thread가 값을 얼마든지 변경할 수 있다. 이는 우리가 원하는 방향이 아니다. 

이를 해결하기 위해서는 출금 로직은 단 하나의 Thread만 수행할 수 있게 해야한다. 그래야 다른 Thread가 값을 임의로 변경하는 것을 막을 수 있다. 

이러한 여러 Thread가 동시에 접근 할 가능성이 있는 구역을 임계 영역(critical section)이라고 부른다. 바로 `withdraw` 메서드가 임계 영역이다. 

## `synchronized`
synchronized 키워드를 메서드에 붙이면 해당 메서드 전체에 **락(lock)을 걸어**, **하나의 Thread만 접근 가능**하게 만든다.

`synchronized` 키워드가 있는 메서드에 진입하려면 반드시 해당 인스턴스의 락(lock)이 있어야 한다. 하나의 Thread만 락을 획득할 수 있고, 해당 Thread의 작업이 마무리 되면 락을 반납하고, 대기하는 Thread는 락을 획득해 임계 영역으로 접근할 수 있다. 

사용법은 다음과 같다. 
```java
public synchronized void withdraw(int amount) throws InterruptedException {
    if (balance >= amount) {
        sleep(1000);
        balance -= amount;
    }
}
```

코드를 실행해보자. 
```
> Task :stduy.thread.Main.main()
0
```
의도한대로 동작하는 것을 볼 수 있다. 

