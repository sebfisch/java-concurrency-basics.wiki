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

## Using Futures

The following example uses `Callable` instances that return a result immediately.
Long running tasks can be coordinated in just the same way.
```java
public static void main(String[] args) throws InterruptedException, ExecutionException {
    ExecutorService executor = Executors.newThreadPerTaskExecutor(Thread::new);

    Future<String> one = executor.submit(() -> "Hello, World!");
    Future<Boolean> two = executor.submit(() -> true);
    if (two.get()) {
        System.out.println(one.get());
    }
}
```
This program prints `Hello, World!`.
The method `get` waits until the represented computation completes and returns the computed result if successful.
If the calling thread is interrupted `get` throws an `InterruptedException`.
If the computation throws an exception `get` throws an `ExecutionException`.
In the example above, the main thread waits for the result of the second computation
before waiting for the first computation if the result of the second is `true`.

The next example shows how to cancel a task representing a long running computation.
```java
    Future<Void> three = executor.submit(() -> {
        TimeUnit.DAYS.sleep(1);
        return null;
    });
    three.cancel(true); // may interrupt
    try {
        three.get();
    } catch (CancellationException e) {
        System.out.println("cancelled");
    }
```
This program prints `cancelled`.
The type `Void` cannot be instantiated and is used for `Callable`s and `Future`s without a meaningful result.
Calling `cancel` on a future where the corresponding computation has not been started yet will prevent the computation from being started.
When passing `true` the computation may be interrupted if it is already running.
The method `get` will throw a `CancellationException` when the future has been cancelled.
Futures provide additional methods to query their status without waiting for their termination or throwing exceptions. 