# `synchronized`의 한계, 그리고 `ReentrantLock`


`synchronizied`는 크게 두 가지 한계점이 존재한다. 먼저 락을 기다리는 동안 **인터럽트를 받을 수 없고**, 락이 해제될 때까지 **무기한(blocking)** 으로 대기하게 된다. 그리고 락이 돌아왔을 때 여러 Thread 중 어떤 Thread가 락을 획득할지 알 수 없다는 한계가 존재한다. 

이를 극복하기 위해서 Java는 Java 1.5부터 `Lock` 인터페이스와 `ReentrantLock` 구현체를 제공한다. 

## `Lock` 인터페이스 
```java
package java.util.concurrent.locks;

public interface Lock {
	void lock();
	void lockInterruptibly() throws InterruptedException;
	boolean tryLock();
	boolean tryLock(long time, TimeUnit unit) throws InterruptedException;
	void unlock();
	Condition newCondition();
}
```

하나씩 살펴보자. 

### lock()
말 그대로 락을 획득하는 메서드다. 만약 다른 쓰레드가 락을 이미 획득한 경우, 락이 해제될 때 까지 현재 쓰레드는 대기한다. (WAITING) 다른 쓰레드가 인터럽트를 걸더라도, 잠시 RUNNABLE 상태로 바뀐 뒤 다시 WAITING 상태로 돌아온다. 

### lockInterruptibly()
락 획득은 시도하지만, 다른 쓰레드가 인터럽트 할 수 있게 한다. 마찬가지로 락을 획득할 때 까지 대기하지만, 대기 중 인터럽트가 발생하면 `InterruptedException`이 발생하며 락 획득을 포기한다. 

### tryLock()
락 획득을 시도하고, 즉시 성공 여부를 반환한다. 만약 다른 쓰레드가 이미 락을 획득 했다면 `false`를 반환하고, 그렇지 않으면 락을 획득하고 `true`를 반환한다.

### tryLock(long time, TimeUnit unit)
`tryLock()`과 비슷하지만, 주어진 시간 동안만 락 획득을 시도한다. 이 메서드는 대기 중 인터럽트가 발생하면 
`InterruptedException`이 발생하며 락 획득을 포기한다. 

### unlock()
락을 해제한다. 대기중인 쓰레드 하나가 락을 획득할 수 있다. 

### newCondition()
`condition` 객체를 생성하여 반환한다. 이는 락과 함께 사용되며, 쓰레드가 특정 조건을 기다리거나 신호를 받을 수 있도록 한다. 

해당 인터페이스를 사용하면 `synchronizied`의 한계점 중 하나인 무한 대기를 해결할 수 있다. 보다 더 정교한 락 컨트롤이 가능하다. 

# `ReentrantLock`
하지만, 아직 공정성에 대한 한계점은 극복하지 못했다. 어떤 쓰레드가 락을 획득할 것인지에 대해서는 아직 알 수 없다. 

`Lock` 인터페이스의 대표적인 구현체인 `ReentrantLock`은 사용하면 공정하게 락을 얻을 수 있는 모드를 제공하는데, 이를 사용하면 공정성도 해결할 수 있다. 

`ReentrantLock`는 생성자에 `boolean` 타입의 변수를 하나 입력 받는다. 이는 Fair 모드와 Non-fair 모드를 설정하기 위해 입력 받는다. 해당 변수의 기본 값은 `false`이다. 

```java
Lock lock1 = new ReentrantLock(true);
Lock lock2 = new ReentrantLock();
```

`true`를 입력한 경우에는 공정 모드로 실행되어 락을 요청한 순서대로 쓰레드가 락을 획득할 수 있게 한다. 하지만 이로 인해 성능이 저하될 수 있다. 

다음과 같이 락을 설정하면, `lock()` 과 `unlock()` 사이는 임계 구역이 되어 하나의 쓰레드만 접근할 수 있음이 보장된다. 
```java
    static class Account {
        private int balance;
        private final Lock lock = new ReentrantLock(true);

        public Account(int balance) {
            this.balance = balance;
        }

        public void withdraw(int amount) throws InterruptedException {
            lock.lock();
            try {
                if (balance >= amount) {
                    sleep(1000);
                    balance -= amount;
                }
            } finally {
                lock.unlock();
            }

        }

        public int getBalance() {
            lock.lock();
            try {
                return balance;
            } finally {
                lock.unlock();
            }
        }
    }
}


```
