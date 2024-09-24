As an alternative to intrinsic locks related to `synchronzied` blocks, `wait` and `notify` methods,
Java provides interfaces
[`Lock`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Lock.html)
and
[`Condition`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/Condition.html)
with similar but more flexible functionality.
As an example of using these interfaces we implement our own `SingleThreadExecutorService`
as an alternative to the previous implementation based on implicit locks.

Instead of using `synchronized` blocks and methods we will use a
[`ReentrantLock`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/locks/ReentrantLock.html)
with similar semantics.
Due to re-entrant semantics, a thread can aquire a lock that it already holds.

Our previous implementation used `wait` and `notifyAll` to await and signal different conditions.
The worker thread can wait for new tasks to be submitted to the task queue and 
other threads can wait for the executor to terminate after shutdown.
Notifying threads that wait for different conditions can be wasteful 
because the threads need to be woken up and check if the condition they wait for is now satisfied.

The methods `wait` and `notify` require that the calling thread holds the intrinsic lock of the object the methods are called on.
As a consequence it is not easy to split awaited conditions.
We could define separate objects to call `wait` and `notify` on but these objects would then have their own intrinsic locks.
Instead of synchronizing using different locks, we can use one explicit `Lock` instance which supports multiple associated conditions.
Explicit conditions provide `await` and `signal` methods that correspond to `wait` and `notify`.
They also require that callers hold the associated lock.

We can use an explicit lock to implement `SingleThreadExecutorService` as follows.
We extend the predefined class `AbstractExecutorService` to implement the `ExecutorService` interface.
```java
public class SingleThreadExecutorService extends AbstractExecutorService {
    private Thread worker;
    private final LinkedList<Runnable> taskQueue = new LinkedList<>();
    private boolean isShutdown = false;

    private final Lock lock = new ReentrantLock();
    private final Condition terminated = lock.newCondition();
    private final Condition taskAvailable = lock.newCondition();

    public SingleThreadExecutorService() {
        worker = new Thread(this::runQueuedTasks);
        worker.start();
    }

    @Override
    public void execute(Runnable task) {
        lock.lock();
        try {
            if (isShutdown) {
                throw new RejectedExecutionException("Executor has been shut down");
            }
            taskQueue.addLast(task);
            taskAvailable.signal();
        } finally {
            lock.unlock();
        }
    }

    // more methods to follow
}
```
The method `execute` uses `lock.lock()` to aquire the explicit re-entrant lock.
It is advisable to place synchronized statements in a `try`-block and call `unlock` using `finally` to make sure the lock is always released.
After adding the given task to the task queue, `execute` calls `signal` on the `taskAvailable` condition.
It is enough to signal one thread because only the `worker` thread awaits this condition which is not accessible outside of our implementation.

The `shutdown` method also signals the `taskAvailable` condition.
```java
    @Override
    public void shutdown() {
        lock.lock();
        try {
            isShutdown = true;
            taskAvailable.signal();
            if (isTerminated()) {
                terminated.signalAll();
            }
        } finally {
            lock.unlock();
        }
    }
```
Although no new task is added at this point, we still want to wake up the `worker` thread if it is `waiting` on an empty task queue.
Additionally, we signal all threads waiting for termination if the task queue is empty.

The method `getQueuedTask` throws an `InterruptedException` if `isShutdown` is true while the task queue is empty.
```java
    private Runnable getQueuedTask() throws InterruptedException {
        lock.lock();
        try {
            while (taskQueue.isEmpty()) {
                if (isShutdown) {
                    throw new InterruptedException();
                }
                taskAvailable.await();
            }
            return taskQueue.removeFirst();
        } finally {
            lock.unlock();
        }
    }
```
The `await` method is used to block until another task is available (or the executor is shut down.)

The method `runQueuedTask` checks for interrupted exceptions to break the loop if the executor is terminated (shut down and task queue is empty.)
```java
    private void runQueuedTasks() {
        while (true) {
            try {
                getQueuedTask().run();
            } catch (InterruptedException e) {
                lock.lock();
                try {
                    if (isShutdown) {
                        break;
                    }
                } finally {
                    lock.unlock();
                }
            } catch (Exception exception) {
                System.err.println(exception.getMessage());
            }
        }
        lock.lock();
        try {
            terminated.signalAll();
        } finally {
            lock.unlock();
        }
    }
```
If the executor is not shut down or more tasks are available in the task queue an `InterruptedException` of `getQueuedTask` is ignored.
This is intentional because we do not want to terminate the worker thread if a task interrupts its current thread.

Before the worker thread terminates it signals waiting threads using the `terminated` condition.
This condition is also used in `awaitTermination` where we manage a given timeout as required by the `ExecutorService` interface.
```java
    @Override
    public boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException {
        lock.lock();
        try {
            long nanos = unit.toNanos(timeout);
            while (!isTerminated() && nanos > 0) {
                nanos = terminated.awaitNanos(nanos);
            }
            return isTerminated();
        } finally {
            lock.unlock();
        }
    }
```
We use `awaitNanos` instead of `await` to stop waiting after a certain time.

Explicit locks and conditions support alternative versions of the methods we discussed 
that can handle timeouts or have different behavior regarding interruptions.
For Example `Lock.lockInterruptibly` can be interrupted while waiting to aquire a lock and
`Lock.tryLock(timeout, unit)` stops waiting if the lock is not aquired within the given timeout.
These methods are useful to implement more responsive applications.


