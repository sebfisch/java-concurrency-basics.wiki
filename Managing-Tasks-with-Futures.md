The executors we have seen so far do not support managing individual tasks.
We need a different interface if we want to wait for individual tasks to complete
or cancel their execution.
For this purpose an `ExecutorService` provides an additional method with the following signature
as an alternative to `execute`.
```java
public <T> Future<T> submit(Callable<T> task);
```
Here `Callable<T>` is a functional interface that defines a method with the following signature.
```java
public T call() throws Exception;
```
Compared to `Runnable` we can see two differences.
A task defined using `Callable<T>` can
1. return an arbitrary result and
2. throw a checked exception.

The type `Future<T>` represents a concurrent computation that returns a result of type `T` when completed successfully.

# Simple Futures

## Using Futures

The following program uses `Callable` instances that return a result immediately.
Long running tasks can be coordinated in just the same way.
```java
    ExecutorService executor = Executors.newThreadPerTaskExecutor(Thread::new);
    Future<String> hello = executor.submit(() -> "Hello");
    Future<String> world = executor.submit(() -> "World");
    System.out.println("%s, %s!".formatted(hello.get(), world.get()));
```
This program prints `Hello, World!`.
The method `get` waits until the represented computation completes and returns the computed result if successful.
If the calling thread is interrupted `get` throws an `InterruptedException`.
If the computation throws an exception `get` throws an `ExecutionException`.
In the example above, the main thread waits for the result of both computations
before printing their results.

We can rewrite the race between two threads using futures as follows. 
```java
    ExecutorService executor = Executors.newThreadPerTaskExecutor(Thread::new);
    List<Future<String>> futures = new ArrayList<>();
    futures.add(executor.submit(() -> {
        TimeUnit.SECONDS.sleep(2);
        futures.get(1).cancel(true);
        return "Hello";
    }));
    futures.add(executor.submit(() -> {
        TimeUnit.SECONDS.sleep(1);
        futures.get(0).cancel(true);
        return "World";
    }));
    for (Future<String> future : futures) {
        try {
            System.out.println(future.get());
        } catch (CancellationException e) {
            // no output if interrupted
        }
    }

```
This program prints `World` because the second task wakes up quicker than the first one.
We do not need to catch the `InterruptedException` thrown by `sleep` in the passed `Callable` instances.
Immediately before returning, both computations try to interrupt the other by calling `cancel`.

Calling `cancel` on a future where the corresponding computation has not been started yet will prevent the computation from being started.
When passing `true` the computation may be interrupted if it is already running.
The method `get` will throw a `CancellationException` when the future has been cancelled.
Futures provide additional methods to query their status without waiting for their termination or throwing exceptions.

## Creating Futures

We can implement a `submit` method in our own executors as follows.
```java
    public <T> Future<T> submit(Callable<T> callable) {
        FutureTask<T> future = new FutureTask<>(callable);
        execute(future);
        return future;
    }
```
The predefined class `FutureTask` implements both `Runnable` and `Future` and can be used to create a future for executing a `Callable` instance.
The implementation of `submit` simply calls `execute` with the created `FutureTask` instance and then returns it.
