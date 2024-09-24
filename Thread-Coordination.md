Concurrent threads of execution can access shared memory.
In order to avoid detrimental effects of
[thread interference](https://docs.oracle.com/javase/tutorial/essential/concurrency/interfere.html)
access to shared memory from multiple threads can be synchronized.
Threads can also coordinate to wait for preconditions of their continued execution to be satisfied
or interrupt each other to stop execution prematurely.

# Intrinsic locking

In Java every object has an intrinsic lock that can be used to synchronize concurrent access to it.
The intrinsic lock of an object can only be held by a single thread at a time.

## The `synchronized` keyword

We can use the `synchronized` keyword to mark blocks that require holding the intrinsic lock during execution.
Here is an example program demonstrating synchronized access to a shared list of words.
```java
    List<String> words = new ArrayList<>();
    Thread hello = new Thread(() -> {
        synchronized (words) {
            words.add("Hello");
        }
    });
    Thread world = new Thread(() -> {
        synchronized (words) {
            words.add("World");
        }
    });
    hello.start();
    world.start();
    hello.join();
    world.join();
    System.out.println("%s, %s!".formatted(words.get(0), words.get(1)));
```
The program starts two threads that each add a word to the shared list `words`.
The `Runnable` instances executed by the threads use a synchronized block
to aquire the intrinsic lock of the `words` list before accessing the list.
The program prints `Hello, World!` or `World, Hello!` depending on which `Thread` is executed first.


## Managing active Threads in the `NewThreadPerTaskExecutor`

As another example for a shared resource,
we extend our `NewThreadPerTaskExecutor` from the previous section with a collection of active worker threads.
This collection will be accessed from threads interacting with the executor and from all threads started by the executor.
We will use this collection to wait for the termination of active worker threads after the executor has been shut down.

To implement this extension we will add methods with the following signatures to our implementation.
```java
public void shutdown();
public void awaitTermination() throws InterruptedException;
```
Using these methods we can rewrite the example above using the `NewThreadPerTaskExecutor` as follows.
```java
    NewThreadPerTaskExecutor executor = new NewThreadPerTaskExecutor();
    List<String> words = new ArrayList<>();
    executor.execute(() -> {
        synchronized (words) {
            words.add("Hello");
        }
    });
    executor.execute(() -> {
        synchronized (words) {
            words.add("World");
        }
    });
    executor.shutdown();
    executor.awaitTermination();
    System.out.println("%s, %s!".formatted(words.get(0), words.get(1)));
```
This program also prints `Hello, World!` or `World, Hello!` depending on which `Runnable` is executed first.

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
All shown method implementations are defined using the `synchronized` keyword which is shorthand for wrapping their body in `synchronized (this) { ... }`.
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

# Interruptions

Interruptions are handled cooperatively in Java.
Threads have an `interrupt` method that can be called to signal that a thread should terminate as soon as possible.
This method sets the interrupt status of the thread that can be checked using the `interrupted` method.
The `interrupted` method returns `true` if the interrupt status is set and clears it.
Subsequent calls will return `false` unless the thread is interrupted again in the meantime.

## Racing Threads with Interruptions

Threads are advised to check their interrupt status periodically and abort execution as soon as it is found to be set.
Blocking methods usually throw an `InterruptedException` when the interrupt status of the blocking thread is set.
When catching an `InterruptedException` to react to an interruption,
it is good practice to interrupt the current thread again to restore the interrupted status which is usually cleared before throwing an `InterruptedException`.

The following program demonstrates how to interrupt one thread when another one terminates.
```java
    List<Thread> threads = new ArrayList<>();
    List<String> words = new ArrayList<>();
    threads.add(new Thread(() -> {
        try {
            TimeUnit.SECONDS.sleep(2);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }
        synchronized (words) {
            words.add("Hello");
        }
        synchronized (threads) {
            threads.get(1).interrupt();
        }
    }));
    threads.add(new Thread(() -> {
        try {
            TimeUnit.SECONDS.sleep(1);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }
        synchronized (words) {
            words.add("World");
        }
        synchronized (threads) {
            threads.get(0).interrupt();
        }
    }));
    for (Thread thread : threads) {
        thread.start();
    }
    for (Thread thread : threads) {
        thread.join();
    }
    System.out.println(words.stream().collect(Collectors.joining(" ")));
```
Both threads sleep for a different number of seconds so one of them will be interrupted by the other first.
They handle interruptions by catching the `InterruptedException` thrown by `sleep`,
restoring the interrupt status and returning immediately without modifying shared resources.
When not interrupted, the threads add a word to the shared list of words and interrupt the other thread.
This program will print `World` because the first thread is interrupted by the second before it can add `"Hello"` to the shared list of words.

## Immediate Shutdown in the `NewThreadPerTaskExecutor`

We can add a method `shutdownNow` to our `NewThreadPerTaskExecutor` that shuts down the executor and interrupts all active worker threads.
```java
    public synchronized void shutdownNow() {
        shutdown();
        for (Thread worker : activeWorkers) {
            worker.interrupt();
        }
    }
```
Active tasks need to check the interrupt status of their current thread and terminate execution.
If they do, the executor will terminate more quickly than after just calling `shutdown`.

We can test that our executor interrupts submitted task on immediate shutdown as follows.
```java
    @Test
    public void testThatImmediateShutdownInterruptsExecution() throws InterruptedException {
        final int taskCount = 10;
        final Set<Integer> taskNumbers = new HashSet<>();
        final NewThreadPerTaskExecutor executor = new NewThreadPerTaskExecutor();
        IntStream.range(0, taskCount)
                .forEach(n -> executor.execute(() -> {
                    try {
                        TimeUnit.SECONDS.sleep(1);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                        return;
                    }
                    synchronized (taskNumbers) {
                        taskNumbers.add(n);
                    }
                }));
        executor.shutdownNow();
        executor.awaitTermination();
        assertTrue(taskNumbers.isEmpty());
    }
```

# Awaiting and signalling conditions

Every Java object provides `wait` and `notify` methods that must be called while holding the corresponding intrinsic lock.
Threads calling `wait` will block and can be unblocked by calling `notify` (to signal one arbitrary waiting thread)
or `notifyAll` (to signal all waiting threads) from a different thread.
When calling `wait` the calling thread automatically releases the associated intrinsic lock
so other threads can aquire it to call `notify` or `notifyAll`.
A call to `wait` will only return after the thread calling a corresponding `notify` method releases the intrinsic lock
and the thread calling `wait` aquired it again.

## Managing termination in the `NewThreadPerTaskExecutor`

We finally turn to the implementation of the last missing method of our `NewThreadPerTaskExecutor`.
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

In order to support signalling threads that called `awaitTermination` before another thread calls `shutdown`,
we update the `shutdown` method to notify all waiting threads if no active workers are present.
```java
    public synchronized void shutdown() {
        isShutdown = true;
        if (isTerminated()) {
            notifyAll();
        }
    }
```

## Managing tasks in the `SingleThreadExecutor`

As another example of awaiting and signaling conditions we implement a `SingleThreadExecutor`
(our own version of `Executors.newSingleThreadExecutor()`)
that manages a task queue and uses a single worker thread to execute submitted tasks.

```java
public class SingleThreadExecutor implements Executor {
    private final Thread worker;
    private final LinkedList<Runnable> taskQueue = new LinkedList<>();

    public SingleThreadExecutor() {
        worker = new Thread(this::runQueuedTasks);
        worker.start();
    }

    @Override
    public synchronized void execute(Runnable task) {
        taskQueue.addLast(task);
        notifyAll();
    }

    private void runQueuedTasks() {
        while (true) {
            try {
                getQueuedTask().run();
            } catch (Exception exception) {
                System.err.println(exception.getMessage());
            }
        }
    }

    private synchronized Runnable getQueuedTask() throws InterruptedException {
        while (taskQueue.isEmpty()) {
            wait();
        }
        return taskQueue.removeFirst();
    }
}
```
The method `execute` adds a task to the task queue and signals waiting threads.
If other threads could potentially call `wait`, 
it is common practice to use `notifyAll` instead of `notify` even if only one thread is expected to be waiting.

The method `runQueuedTask` runs the next task from the queue.
It catches any exception thrown while getting or running the task to ensure that the worker thread is not terminated.

The method `getQueuedTask` removes and returns the first task from the queue as soon as it is available.
It might throw an `InterruptedException` when the task queue is empty
if the interrupted status of the worker thread is set, for example in an executed task.

## Task 1: Managing Termination in the `SingleThreadExecutor`

Implement the unsupported operations in `SingleThreadExecutor` 
and enable `@Disabled` tests in `OwnSingleThreadExecutorTest` to test your implementation.

1. `shutdown` should prevent the executor from accepting any more tasks and allow submitted tasks to be executed before terminating the worker thread.
2. `isShutdown` should indicate if the executor has been shut down.
3. `isTerminated` should indicate if the executor has been shut down and all submitted tasks have been executed.
4. `awaitTermination` should block until the executor is terminated.
5. `shutdownNow` should shut down the executor, clear the task queue and return any remaining tasks. It should interrupt the worker thread to terminate it.

Make sure that the worker thread does not terminate unless the executor has been shut down and the task queue is empty.