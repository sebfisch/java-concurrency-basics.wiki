Concurrent threads of execution can access shared memory.
In order to avoid detrimental effects of
[thread interference](https://docs.oracle.com/javase/tutorial/essential/concurrency/interfere.html)
access to shared memory from multiple threads can be synchronized.
Threads can also coordinate to wait for preconditions of their continued execution to be satisfied
or interrupt each other to stop execution prematurely.

# Intrinsic locking

In Java every object has an intrinsic lock that can be used to synchronize concurrent access to it.
As an example for a shared resource we will extend our `NewThreadPerTaskExecutor` from the previous section with a collection of active worker threads.
This collection will be accessed from threads interacting with the executor and from all threads started by the executor.
We will use this collection to wait for the termination of active worker threads after the executor has been shut down.

To implement this extension we will add methods with the following signatures to our implementation.
```java
public void shutdown();
public void awaitTermination() throws InterruptedException;
```
We implement `shutdown` using a corresponding flag and store active workers in a list.
```java
public class NewThreadPerTaskExecutor implements Executor {
    private boolean isShutdown = false;
    private final List<Thread> activeWorkers = new ArrayList<>();
    
    public synchronized void shutdown() {
        isShutdown = true;
    }

    public synchronized boolean isTerminated() {
        return isShutdown && activeWorkers.isEmpty();
    }

    @Override
    public synchronized void execute(Runnable task) {
        if (isShutdown) {
            throw new RejectedExecutionException("Executor has been shut down");
        }
        Thread worker = new Thread(() -> runTask(task));
        activeWorkers.add(worker);
        worker.start();
    }

    // more methods to follow
}
```
All shown method implementations are defined using the `synchronized` keyword.
Threads calling a `synchronized` method need to aquire the intrinsic lock of the associated object before being able to execute the method body.
They release this lock when completing execution of the method body.
As a consequence, any synchronized method can be executed only by one thread at a time.
To avoid blocking the associated lock for too long, synchronized methods should not contain long running computations.

The updated `execute` method rejects new tasks once the executor has been shut down and adds the created thread to the list of active workers.
The given task is wrapped in another `Runnable` so it can remove the worker thread from the list before terminating.
```java
    private void runTask(Runnable task) {
        try {
            task.run();
        } finally {
            synchronized (this) {
                activeWorkers.remove(Thread.currentThread());
            }
        }
    }
```
The implementation of `runTask` accesses the worker thread by calling the static method `Thread.currentThread()`.
It makes sure to remove the worker even if running the given task throws an exception.
Crucially, the method is *not* synchronized to not block the intrinsic lock during the execution of `task.run()`.
Instead, the implementation uses a synchronized block, 
aquiring the intrinsic lock of the executor only while manipulating the list of active workers.

# Awaiting and signalling conditions

Every Java object provides `wait` and `notify` methods that must be called while holding the corresponding intrinsic lock.
Threads calling `wait` will block and can be unblocked by calling `notify` (to signal one arbitrary waiting thread)
or `notifyAll` (to signal all waiting threads) from a different thread.
When calling `wait` the calling thread automatically releases the associated intrinsic lock
so other threads can aquire it to call `notify` or `notifyAll`.
A call to `wait` will only return after the thread calling a corresponding `notify` method releases the intrinsic lock
and the thread calling `wait` aquired it again.

The implementation of `awaitTermination` blocks until `isTerminated` returns `true`.
```java
    public synchronized void awaitTermination() throws InterruptedException {
        while (!isTerminated()) {
            wait();
        }
    }
```
This method is synchronized because threads must hold the intrinsic lock while calling `wait`.
In order to check if the condition we wait for is satisfied after being signaled,
we check it in a loop that may call `wait` repeatedly.
This practice is customary because of so called spurious wake-ups which might wake up a thread for any reason.
A call to `wait` throws an interrupted exception if the calling thread is interrupted while waiting.
We handle interrupts again by not catching the `InterruptedException` 
so we declare it in the signature of `awaitTermination`.

To wake up threads waiting for termination, the last active thread can notify them before terminating.
We update `runTask` accordingly as follows.
```java
    private void runTask(Runnable task) {
        try {
            task.run();
        } finally {
            synchronized (this) {
                activeWorkers.remove(Thread.currentThread());
                if (isTerminated()) {
                    notifyAll();
                }
            }
        }
    }
```
After removing itself from the list of active workers,
the worker notifies all waiting threads if the executor is terminated.

# Interruptions

# Testing properties of our `Executor`
