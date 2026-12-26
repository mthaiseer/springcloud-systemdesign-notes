# Java 21 · Threads and locks

## Table of contents

1. [Concurrency and parallelism](#1-concurrency-and-parallelism)
2. [Creating threads and running tasks](#2-creating-threads-and-running-tasks)
3. [Intrinsic and explicit locks](#3-intrinsic-and-explicit-locks)
4. [The critical section](#4-the-critical-section)
5. [Synchronized methods and blocks](#5-synchronized-methods-and-blocks)
6. [Lock and ReentrantLock](#6-lock-and-reentrantlock)
7. [Fair and unfair locks](#7-fair-and-unfair-locks)
8. [Read and write locks with a HashMap](#8-read-and-write-locks-with-a-hashmap)
9. [Quick revision](#9-quick-revision)

**Running the examples** · Use JDK 21. Each numbered demo is a separate file with its own main method. Save the code under the filename shown and run it directly from Windows Command Prompt. No build tool is needed.

```cmd
java -version
java ThreadDemo.java
```

## 1 Concurrency and parallelism

### A coffee shop with two orders

**Concurrency** means two tasks are in progress during overlapping periods. One barista starts Anu’s coffee, prepares Ravi’s tea while the machine runs, then finishes Anu’s coffee.

**Parallelism** means work happens at the same instant. Two baristas prepare the two orders side by side.

| Setup | Time 1 | Time 2 | Time 3 | Time 4 |
|---|---|---|---|---|
| One barista | Start coffee | Start tea | Finish tea | Finish coffee |
| Two baristas · A | Start coffee | Prepare milk | Finish coffee | Free |
| Two baristas · B | Start tea | Steep tea | Finish tea | Free |

Read each **column** vertically. At time 2, the two baristas perform two actions simultaneously. With one barista, the coffee order is still open while the barista starts tea.

| Question | Concurrency | Parallelism |
|---|---|---|
| Main idea | Manage overlapping work | Execute work simultaneously |
| Can one CPU core do it? | Yes, by switching between tasks | Two CPU tasks need simultaneous execution resources |
| Backend example | Handle request B while A waits for SQL | Two cores resize different product images |
| Always faster? | No. Switching and coordination cost time. | No. Splitting and merging work cost time. |

A concurrent program can run in parallel when resources permit. Starting two threads alone guarantees neither simultaneous execution nor a particular order.

### What do threads share?

```mermaid
flowchart TD
    P[One Java process] --> A[Thread A]
    P --> B[Thread B]
    A --> SA[Own stack and local variables]
    B --> SB[Own stack and local variables]
    A --> H[Shared Inventory object]
    B --> H
    H --> M[HashMap of product quantities]
```

- **Process** · A running application, such as a Java e-commerce service.
- **Thread** · One path of execution inside that process.
- **Task** · The work to perform, such as reserving one phone.
- **Shared mutable state** · Data multiple threads can reach and at least one can change. Two local references can point to the very same object.

## 2 Creating threads and running tasks

### 2.1 Extend Thread

Put the work in `run()`. Call `start()` to schedule a new thread. Call `join()` when the caller must wait for it to finish.

**Demo 1 · ThreadDemo.java**

```java
public class ThreadDemo extends Thread {
    @Override
    public void run() {
        System.out.println("Working on " + Thread.currentThread().getName());
    }

    public static void main(String[] args) throws InterruptedException {
        ThreadDemo worker = new ThreadDemo();
        worker.setName("Order-1");
        worker.start();
        worker.join();
        System.out.println("Done");
    }
}
```

```text
Working on Order-1
Done
```

### 2.2 Implement Runnable

A Runnable describes work without returning a result. Two workers can execute the same task object. Here the task has no mutable fields.

**Demo 2 · RunnableDemo.java**

```java
public class RunnableDemo implements Runnable {
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + " processing");
    }

    public static void main(String[] args) throws InterruptedException {
        RunnableDemo task = new RunnableDemo();
        Thread first = new Thread(task, "Worker-A");
        Thread second = new Thread(task, "Worker-B");

        first.start();
        second.start();

        first.join();
        second.join();
        System.out.println("Both finished");
    }
}
```

**Predict the output** · Either worker may print first. Both must finish before the final line. Moving `first.join()` before `second.start()` would force the workers to run one after the other.

```mermaid
sequenceDiagram
    participant M as main
    participant A as Worker A
    participant B as Worker B
    M->>A: start
    M->>B: start
    M->>M: join A
    A-->>M: A finished
    M->>M: join B
    B-->>M: B finished or already done
    M->>M: Print Both finished
```

### 2.3 Callable and FutureTask

Use `Callable<T>` when the task should return a value or throw a checked exception. FutureTask wraps it so a Thread can execute it.

**Demo 3 · PriceDemo.java**

```java
import java.util.concurrent.Callable;
import java.util.concurrent.FutureTask;

public class PriceDemo implements Callable<Integer> {
    @Override
    public Integer call() {
        int price = 500;
        int quantity = 3;
        return price * quantity;
    }

    public static void main(String[] args) throws Exception {
        FutureTask<Integer> result = new FutureTask<>(new PriceDemo());
        Thread worker = new Thread(result);
        worker.start();

        System.out.println("Total = " + result.get());
    }
}
```

**Output** · `Total = 1500`. The caller waits in `get()` if the result is still pending. If the task fails, `get()` reports the failure through ExecutionException.

### 2.4 ExecutorService and a thread pool

Four orders arrive. Two workers process at most two tasks at a time. The executor manages the threads and queues the remaining work.

```mermaid
flowchart LR
    A[Orders 1 to 4] --> Q[Work queue]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
```

**Demo 4 · PoolDemo.java**

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class PoolDemo implements Runnable {
    private final int orderId;

    public PoolDemo(int orderId) {
        this.orderId = orderId;
    }

    @Override
    public void run() {
        String worker = Thread.currentThread().getName();
        System.out.println(worker + " handled order " + orderId);
    }

    public static void main(String[] args) {
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            for (int id = 1; id <= 4; id++) {
                pool.execute(new PoolDemo(id));
            }
        }
        System.out.println("Pool closed");
    }
}
```

Java 21 closes the executor at the end of the try block and waits for submitted tasks to finish. A fixed pool limits worker count. Its default queue is unbounded, so a production service also needs an overload policy.

### 2.5 Virtual threads in Java 21

A virtual thread is a Java thread scheduled by the JVM. It suits workloads with many independent tasks that spend much of their time waiting for I/O.

**Demo 5 · VirtualDemo.java**

```java
public class VirtualDemo implements Runnable {
    @Override
    public void run() {
        System.out.println("Virtual = " + Thread.currentThread().isVirtual());
    }

    public static void main(String[] args) throws InterruptedException {
        Thread worker = Thread.startVirtualThread(new VirtualDemo());
        worker.join();
    }
}
```

**Output** · `Virtual = true`. More virtual threads do not create more CPU cores, database connections or available stock.

### Which one should I choose?

| Need | Use |
|---|---|
| Learn the thread lifecycle | Extend Thread |
| Supply a task without a result | Runnable |
| Return an order total | Callable with FutureTask or executor.submit |
| Reuse a limited number of workers | ExecutorService |
| Many independent blocking calls | Virtual threads with limits on scarce resources |

**Important distinction** · Runnable and Callable describe tasks. A Thread or executor runs them. Creating a task object by itself starts no work.

### Thread methods and states

| Method | What happens |
|---|---|
| `worker.start()` | Schedules a new thread. Calling start twice on the same thread throws IllegalThreadStateException. |
| `worker.run()` | In Demo 1, an ordinary method call on the current thread. No new thread starts. |
| `worker.join()` | The caller waits for worker to terminate. |
| `Thread.sleep(100)` | The current thread pauses for roughly 100 ms or until interrupted. It keeps any locks it owns. |
| `worker.interrupt()` | Requests interruption. The worker must handle it. It does not forcibly kill the worker. |

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNABLE : start
    RUNNABLE --> BLOCKED : busy monitor
    BLOCKED --> RUNNABLE : monitor acquired
    RUNNABLE --> WAITING : join a live thread
    WAITING --> RUNNABLE : target finishes
    RUNNABLE --> TIMED_WAITING : sleep
    TIMED_WAITING --> RUNNABLE : time elapses
    RUNNABLE --> TERMINATED : run ends
```

Java's RUNNABLE includes running and ready to run. BLOCKED specifically describes waiting for a monitor. A thread parked waiting for a ReentrantLock may appear as WAITING instead.

## 3 Intrinsic and explicit locks

People sometimes use **extrinsic lock** to mean an **explicit lock**. In Java, the usual contrast is an object's built-in monitor versus a Lock object that you acquire and release through methods.

```mermaid
flowchart TD
    A[Protect shared data] --> B[Intrinsic lock]
    A --> C[Explicit lock]
    B --> D[synchronized on one monitor]
    C --> E[ReentrantLock]
    C --> F[Read and write locks]
```

| Feature | Intrinsic lock | Explicit lock |
|---|---|---|
| Real-world picture | A room with a built-in door lock | A key you check out and return |
| Java syntax | `synchronized (door) { ... }` | `lock.lock()` and `lock.unlock()` |
| Release | Automatic on exiting the block, even on exception | Your code calls unlock in finally |
| Reentrant? | Yes | Yes for ReentrantLock. Depends on the implementation for other Lock types. |
| Timed acquisition | No timed monitor entry | Timed tryLock on ReentrantLock |
| Fairness choice | No configurable policy | Optional on ReentrantLock |

**Common confusion** · `private final Object door = new Object();` followed by `synchronized (door)` still uses an intrinsic lock. The monitor belongs to the separate door object. Also, `synchronized (lock)` and `lock.lock()` use different locking mechanisms. Do not mix them to guard one resource.

### What a shared lock gives you

1. **Mutual exclusion** · Only one thread can own the same exclusive lock at a time.
2. **Visibility** · Writes before release become visible to a thread that subsequently acquires the same lock.

The lock protects code **only when all relevant paths follow the same locking rule**. It does not stop another method from directly touching an unguarded field.

## 4 The critical section

### Imagine a room with one key

Two staff members need to update the same paper stock register. The room holds the register. A person takes the key, checks stock, writes the new quantity, then returns the key.

```mermaid
flowchart TD
    A[Anu has the key] --> R[Stock room]
    B[Ravi arrives] --> W[Wait outside]
    R --> C[Read stock → check → update]
    C --> U[Return the key]
    U --> W
    W -->|Ravi acquires key| D[Read the updated stock]
```

| Room analogy | Java |
|---|---|
| Anu and Ravi | Two threads |
| Stock register | Shared field or HashMap |
| One key | Same exclusive lock |
| Checking and updating inside the room | Critical section |
| Returning the key | Releasing the lock |

### Race condition · two customers buy the last phone

A **critical section** is the part of the code that must preserve a shared rule while other threads are running. Here the rule is simple. If stock starts at one, **at most one purchase may succeed**.

**Unsafe fragment** · Assume stock is a shared integer field.

```java
public boolean buyOne() {
    if (stock <= 0) return false;
    stock--;
    return true;
}
```

One possible execution, separating the read and write inside `stock--`, is shown below.

| Step | Anu | Ravi | Shared stock |
|---|---|---|---:|
| 1 | Checks stock > 0 | | 1 |
| 2 | | Checks stock > 0 | 1 |
| 3 | Reads 1 for decrement | | 1 |
| 4 | | Reads 1 for decrement | 1 |
| 5 | Writes 0, returns true | | 0 |
| 6 | | Writes 0, returns true | 0 |

**The final stock looks correct, but two customers got a success response.** This is why a good test checks both remaining stock and successful purchase count. Other interleavings can also produce a negative quantity.

Protecting only `stock--` still leaves a gap after the check. Declaring stock `volatile` makes individual reads and writes visible but does not make the entire check-and-update operation atomic.

## 5 Synchronized methods and blocks

### 5.1 First solution · synchronized method

Both threads receive the same Stock object. One thread completes the check and decrement before the other can inspect the remaining quantity.

**Demo 6 · SynchronizedDemo.java**

```java
public class SynchronizedDemo {
    static class Stock {
        private int quantity = 1;

        public synchronized boolean buyOne() {
            if (quantity == 0) return false;
            quantity--;
            return true;
        }

        public synchronized int remaining() {
            return quantity;
        }
    }

    static class Buyer extends Thread {
        private final Stock stock;
        private boolean success;

        Buyer(Stock stock) {
            this.stock = stock;
        }

        @Override
        public void run() {
            success = stock.buyOne();
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Stock stock = new Stock();
        Buyer anu = new Buyer(stock);
        Buyer ravi = new Buyer(stock);

        anu.start();
        ravi.start();
        anu.join();
        ravi.join();

        System.out.println("Anu = " + anu.success);
        System.out.println("Ravi = " + ravi.success);
        System.out.println("Remaining = " + stock.remaining());
    }
}
```

**One valid output** · The winner can change.

```text
Anu = true
Ravi = false
Remaining = 0
```

The main thread reads both success fields after joining the workers. Completion followed by a successful join makes the completed thread's writes visible to the caller.

```mermaid
sequenceDiagram
    participant A as Anu
    participant S as Shared Stock
    participant R as Ravi
    A->>S: Acquire monitor
    R->>S: Try same monitor
    Note over R: Wait if Anu still owns it
    A->>S: Check 1 and store 0
    S-->>A: true and release
    R->>S: Acquire and check 0
    S-->>R: false and release
```

### 5.2 Narrow the critical section · synchronized block

**Replacement for the Stock class in Demo 6** · The private lock object is shared by all methods that touch quantity. The remaining code in Demo 6 stays the same.

```java
static class Stock {
    private final Object door = new Object();
    private int quantity = 1;

    public boolean buyOne() {
        synchronized (door) {
            if (quantity == 0) return false;
            quantity--;
            return true;
        }
    }

    public int remaining() {
        synchronized (door) {
            return quantity;
        }
    }
}
```

### 5.3 Which object is locked?

| Form | Lock identity | Who competes? |
|---|---|---|
| `synchronized void buy()` | `this` | Callers using the same instance monitor |
| `synchronized (this)` | `this` | Same as the instance method |
| `static synchronized void buy()` in Stock | `Stock.class` | Callers using that class monitor |
| `synchronized (door)` | The referenced door object | Everyone using that exact object |
| `synchronized (new Object())` | A new monitor each time | Other invocations cannot coordinate through it |

**Interview question** · Can two synchronized methods run simultaneously? Yes, if they use different monitors. Two different threads calling synchronized instance methods on the same object must take turns.

## 6 Lock and ReentrantLock

### 6.1 Interface and implementation

```mermaid
classDiagram
    class Lock {
        <<interface>>
        +lock()
        +tryLock() boolean
        +lockInterruptibly()
        +unlock()
    }
    class ReentrantLock {
        +getHoldCount() int
        +isFair() boolean
    }
    Lock <|.. ReentrantLock
    Stock --> "1" Lock : protects quantity
```

**Lock** defines the operations. **ReentrantLock** implements them with an exclusive lock that the owner can acquire again.

### 6.2 Replace synchronized with an explicit lock

**Replacement for the Stock class in Demo 6** · Add the two imports above SynchronizedDemo and replace its nested Stock class. Keep Buyer and main unchanged.

```java
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantLock;
```

```java
static class Stock {
    private final Lock lock = new ReentrantLock();
    private int quantity = 1;

    public boolean buyOne() {
        lock.lock();
        try {
            if (quantity == 0) return false;
            quantity--;
            return true;
        } finally {
            lock.unlock();
        }
    }

    public int remaining() {
        lock.lock();
        try {
            return quantity;
        } finally {
            lock.unlock();
        }
    }
}
```

**Read the order carefully** · Acquire first. Put the protected work inside try. Release in finally. Both the early return and the successful return pass through finally.

### 6.3 What does reentrant mean?

Imagine Anu enters the stock room holding the key. While inside, she calls another operation that also requires the same key. Java recognizes that **the same thread already owns the same lock**. It increases the hold count instead of making Anu wait for herself.

**Demo 7 · ReentrantDemo.java**

```java
import java.util.concurrent.locks.ReentrantLock;

public class ReentrantDemo {
    private final ReentrantLock lock = new ReentrantLock();
    private int stock = 1;

    public void buy() {
        lock.lock();
        try {
            System.out.println("Inside buy = " + lock.getHoldCount());
            if (hasStock()) {
                stock--;
            }
            System.out.println("Back in buy = " + lock.getHoldCount());
        } finally {
            lock.unlock();
        }
    }

    public boolean hasStock() {
        lock.lock();
        try {
            System.out.println("Inside hasStock = " + lock.getHoldCount());
            return stock > 0;
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) {
        ReentrantDemo shop = new ReentrantDemo();
        shop.buy();
        System.out.println("After buy = " + shop.lock.getHoldCount());
    }
}
```

| Step | Current thread's hold count | Can another thread enter? |
|---|---:|---|
| Before buy | 0 | Yes, the lock starts free |
| buy acquires | 1 | No |
| hasStock acquires again | 2 | No |
| hasStock releases | 1 | No |
| buy releases | 0 | Yes |

**Two successful acquisitions require two releases.** The outer lock keeps the check and decrement together. Java's synchronized monitors are reentrant too. ReentrantLock is useful when you also need a timeout, interruptible acquisition or a fairness policy.

### 6.4 When waiting forever is unacceptable

| Operation | Behaviour when another thread holds the lock |
|---|---|
| `lock()` | Wait until acquired |
| `tryLock()` | Return false immediately if unavailable |
| `tryLock(200, TimeUnit.MILLISECONDS)` | Wait up to the timeout, unless interrupted |
| `lockInterruptibly()` | Wait for acquisition, allowing interruption |

**Optional Stock method** · Add inside the explicit-lock Stock above. Add `import java.util.concurrent.TimeUnit;` at the top. Only call unlock after a successful acquisition.

```java
public String tryBuy() throws InterruptedException {
    if (!lock.tryLock(200, TimeUnit.MILLISECONDS)) {
        return "BUSY";
    }

    try {
        if (quantity == 0) return "SOLD OUT";
        quantity--;
        return "BOUGHT";
    } finally {
        lock.unlock();
    }
}
```

BUSY means the caller could not inspect the stock in time. SOLD OUT means it acquired the lock and verified the quantity. These outcomes can lead to different retry decisions.

## 7 Fair and unfair locks

### Real-world example · a checkout queue

A cashier is serving Anu. Ravi and Sara are already waiting. Dev arrives just as the cashier becomes free.

| Policy | What can happen next? |
|---|---|
| Fair | Under contention, the lock favours Ravi, the longest-waiting thread. |
| Unfair, the default | Dev may acquire the lock before Ravi. Ravi may still win. |

```mermaid
flowchart TD
    Q[Waiting in order · Ravi then Sara] --> F[Fair lock]
    Q --> U[Unfair lock]
    D[Dev arrives] --> F
    D --> U
    F --> R[Ravi favoured]
    U --> X[Ravi or another contender may win]
```

**Demo 8 · FairnessDemo.java**

```java
import java.util.concurrent.locks.ReentrantLock;

public class FairnessDemo {
    public static void main(String[] args) {
        ReentrantLock normal = new ReentrantLock();
        ReentrantLock fair = new ReentrantLock(true);

        System.out.println("Default is fair = " + normal.isFair());
        System.out.println("Second is fair = " + fair.isFair());
    }
}
```

```text
Default is fair = false
Second is fair = true
```

This demo checks the configured policy. Printing thread names in one run cannot prove fairness.

| Property | Fair | Unfair |
|---|---|---|
| Constructor | `new ReentrantLock(true)` | `new ReentrantLock()` |
| Waiting time | Usually less variation under contention | A thread can be repeatedly overtaken |
| Throughput | May be lower | Often higher under contention |
| Mutual exclusion | Yes | Yes |
| Reentrant | Yes | Yes |

**Three details worth remembering**

- Fairness concerns contenders waiting for a particular lock. It does not control the CPU scheduler or guarantee thread start order.
- Untimed `tryLock()` can acquire a free lock ahead of queued threads even on a fair ReentrantLock. The timed overload respects the fairness policy.
- A fair JVM lock cannot enforce the order of tickets sold by several application servers. A business queue needs its own ordering rules.

## 8 Read and write locks with a HashMap

### 8.1 Inventory requirements

An online shop stores product quantities in `HashMap<String, Integer>`. Hundreds of shoppers may view the same product. Two customers may also try to buy the last unit.

| Operation | Looks at stock? | Changes stock? | Lock |
|---|---|---|---|
| Show quantity | Yes | No | Read |
| Restock | Yes | Yes | Write |
| Check and reserve | Yes | Yes | Write for the whole operation |

### 8.2 A reading room with one whiteboard

Many people can read the same whiteboard. To change it, the writer needs the room to be empty. During the update, new readers and other writers must wait.

```mermaid
flowchart TD
    A[Reader A] --> R[Shared read lock]
    B[Reader B] --> R
    R --> M[Inventory HashMap]
    C[Writer C] --> W[Exclusive write lock]
    W --> M
```

**Both lock handles come from one ReentrantReadWriteLock.** Two independently created ReentrantLock objects would allow a reader and writer to enter at the same time.

| Current owner | Another reader | Another writer |
|---|---|---|
| Nobody and no queue | Can enter | Can enter |
| One or more readers | Compatible, subject to queue policy | Must wait |
| Writer | Must wait | Must wait |

The table describes **different threads**. A thread already holding the write lock may also acquire the read lock.

### 8.3 Build the inventory from the bottom up

```mermaid
classDiagram
    Inventory "1" *-- "1" HashMap : quantities
    Inventory "1" *-- "1" ReentrantReadWriteLock : guard
    ReentrantReadWriteLock --> "1" ReadLock
    ReentrantReadWriteLock --> "1" WriteLock
    Buyer "0..*" --> "1" Inventory : reserve
    Reader "0..*" --> "1" Inventory : getStock
```

Read this complete file in five steps.

1. **Inventory** owns the map and creates both lock handles.
2. **getStock** reads without changing the map.
3. **restock** and **reserve** update it exclusively.
4. **Reader** and **Buyer** are two kinds of worker.
5. **main** gives every worker the same Inventory instance.

**Demo 9 · InventoryDemo.java**

```java
import java.util.HashMap;
import java.util.concurrent.locks.Lock;
import java.util.concurrent.locks.ReentrantReadWriteLock;

public class InventoryDemo {
    static class Inventory {
        private final HashMap<String, Integer> stock = new HashMap<>();

        private final ReentrantReadWriteLock guard = new ReentrantReadWriteLock();
        private final Lock read = guard.readLock();
        private final Lock write = guard.writeLock();

        public int getStock(String product) {
            read.lock();
            try {
                return stock.getOrDefault(product, 0);
            } finally {
                read.unlock();
            }
        }

        public void restock(String product, int quantity) {
            if (quantity <= 0) {
                throw new IllegalArgumentException("Quantity must be positive");
            }

            write.lock();
            try {
                int current = stock.getOrDefault(product, 0);
                stock.put(product, Math.addExact(current, quantity));
            } finally {
                write.unlock();
            }
        }

        public boolean reserve(String product, int quantity) {
            if (quantity <= 0) {
                throw new IllegalArgumentException("Quantity must be positive");
            }

            write.lock();
            try {
                int current = stock.getOrDefault(product, 0);
                if (current < quantity) return false;

                stock.put(product, current - quantity);
                return true;
            } finally {
                write.unlock();
            }
        }
    }

    static class Reader extends Thread {
        private final Inventory inventory;
        int seen;

        Reader(Inventory inventory) {
            this.inventory = inventory;
        }

        @Override
        public void run() {
            seen = inventory.getStock("Phone");
        }
    }

    static class Buyer extends Thread {
        private final Inventory inventory;
        boolean success;

        Buyer(Inventory inventory) {
            this.inventory = inventory;
        }

        @Override
        public void run() {
            success = inventory.reserve("Phone", 1);
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Inventory inventory = new Inventory();
        inventory.restock("Phone", 1);

        Reader first = new Reader(inventory);
        Reader second = new Reader(inventory);
        Buyer anu = new Buyer(inventory);
        Buyer ravi = new Buyer(inventory);

        first.start();
        second.start();
        anu.start();
        ravi.start();

        first.join();
        second.join();
        anu.join();
        ravi.join();

        System.out.println("Reader 1 saw " + first.seen);
        System.out.println("Reader 2 saw " + second.seen);
        System.out.println("Anu reserved = " + anu.success);
        System.out.println("Ravi reserved = " + ravi.success);
        System.out.println("Remaining = " + inventory.getStock("Phone"));
    }
}
```

### 8.4 Dry run · one possible schedule

| Step | Reader 1 | Reader 2 | Anu | Ravi | Phone stock |
|---|---|---|---|---|---:|
| 1 | Takes read lock | Takes read lock | | | 1 |
| 2 | Reads 1 | Reads 1 | Waits for write | Waits for write | 1 |
| 3 | Releases | Releases | Acquires write | Waits | 1 |
| 4 | | | Reserves 1 and releases | Waits | 0 |
| 5 | | | | Acquires, sees 0, returns false | 0 |

**Possible output**

```text
Reader 1 saw 1
Reader 2 saw 1
Anu reserved = true
Ravi reserved = false
Remaining = 0
```

The readers may each see 0 or 1. Either buyer can win. The guarantees are **exactly one successful reservation** and **zero remaining units**. A quantity displayed on a product page is only a snapshot.

### 8.5 Three mistakes to catch in a code review

| Mistake | Consequence | Correction |
|---|---|---|
| Call getStock and later subtract in a separate locked method | Another buyer can reserve between the calls | Check and subtract inside reserve under one write lock |
| Hold the read lock, then request the write lock | ReentrantReadWriteLock does not support this upgrade. The thread can wait indefinitely. | Take the write lock first, or release read, acquire write and recheck |
| Return the internal HashMap | Callers can bypass the lock | Return a value or a snapshot copied while holding the read lock |

**Performance trade-off** · This example uses one lock for the entire inventory. A phone update also blocks laptop readers. Read/write locks can help when reads are frequent and substantial. For a tiny lookup the coordination overhead may dominate. Measure before adding complexity.

**What about ConcurrentHashMap?** It makes individual operations thread-safe. A separate get followed by put still has a gap. A per-key atomic operation or a shared lock is needed for a compound reservation.

**What about multiple Spring Boot instances?** An in-memory lock only coordinates threads sharing that object. If a database owns the stock, perform a conditional update there. With a unique product ID and validated positive quantity, one affected row means the reservation succeeded when the transaction commits.

```sql
UPDATE inventory
SET quantity = quantity - :requested
WHERE product_id = :productId
  AND quantity >= :requested;
```

## 9 Quick revision

### Choose the simplest tool that meets the requirement

```mermaid
flowchart TD
    A{Shared mutable data?} -->|No| N[No data lock needed]
    A -->|Yes| B{Single shared JVM object?}
    B -->|No| D[Coordinate in shared storage]
    B -->|Yes| C{Concurrent readers useful?}
    C -->|Yes| R[Consider a read and write lock]
    C -->|No| E{Timeout or fairness needed?}
    E -->|Yes| L[ReentrantLock]
    E -->|No| S[synchronized]
```

### Four failures that look similar

| Problem | Real-world signal | First fix to consider |
|---|---|---|
| Race condition | Two buyers obtain the last phone | Protect the whole business operation |
| Deadlock | Anu owns key A and needs B. Ravi owns B and needs A. | Acquire multiple locks in one consistent order |
| Starvation | The same shopper is repeatedly overtaken | Reduce contention and consider fair acquisition |
| Livelock | Two people keep stepping aside in the same direction | Break the symmetry with a retry policy or backoff |

### Interview questions

| Question | Short answer |
|---|---|
| Does synchronized lock a method or an object? | It uses a specific object's monitor to guard execution. |
| Can a thread acquire its own lock twice? | Yes for synchronized and ReentrantLock. Match every explicit acquisition with a release. |
| Does sleep release a lock? | No. Object.wait releases the particular monitor it waits on and reacquires it before returning. |
| Does finally execute after return? | Yes under normal Java control flow, including early returns and exceptions. |
| Why does a writer need exclusive access? | Another thread must never observe or create an inconsistent update. |
| Can fair locking guarantee exact print order? | No. Lock admission and thread scheduling are different. |
| Can two readers enter together? | Yes under a read lock, subject to admission policy. |
| Does a read/write lock always outperform synchronized? | No. Workload and contention determine the result. |

### Five-minute practice

1. **Demo 2** · Move the first join before the second start. Predict the order.
2. **Demo 6** · Give each buyer a new Stock object. Both can now succeed because they are looking at separate inventories.
3. **Demo 7** · Predict the hold counts before you run. Check for 1, 2, 1, 0.
4. **Demo 9** · Restock two phones. Both buyers should succeed. Restock one again and verify only one succeeds.

**Bug squash reminder** · Run a failing interleaving on paper before changing the code. A hundred passing runs cannot prove that a race is impossible. Identify the shared state, the rule that must hold, and exactly which lock guards that rule.

### Java references

- [Thread and virtual threads · Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
- [ExecutorService · Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
- [Java Language Specification · Threads and locks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html)
- [Lock · Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Lock.html)
- [ReentrantLock · Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
- [ReentrantReadWriteLock · Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantReadWriteLock.html)
