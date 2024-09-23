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

## Using Simple Futures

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

## Creating Simple Futures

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

# Completable Futures

Completable futures provide a richer interface to coordinate corresponding computations.
They provide methods to create more complex futures from simpler ones.
When using them, we can react to computed results or thrown exceptions of combined computations.

The class `CompletableFuture` implements `Future` so completable futures can be used like simple ones.
They do not always behave in the same way, however.
For example, when calling `cancel(true)` to indicate that running computations may be interrupted,
the implementation ignores the passed flag because interruptions are not used to manage control flow in this implementation.

There is not predefined method to turn a simple future into a completable one.
Also, an `ExecutorService` has no method that returns a completable future.
We will later see how we can bridge this gap.
For now, we will use provided static factory methods to create completable futures.

## Using Completable Futures

The following program starts two concurrent computations that return a result immediately and represents them as completable futures.
```java
    CompletableFuture<String> hello = CompletableFuture.supplyAsync(() -> "Hello");
    CompletableFuture<String> world = CompletableFuture.supplyAsync(() -> "World");
    CompletableFuture.allOf(hello, world).join();
    System.out.println("%s, %s!".formatted(hello.join(), world.join()));
```
This program prints `Hello, World!`.
The method `supplyAsync` uses an internal `ExecutorService` to execute the given
[`Supplier`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/Supplier.html).
A `Supplier` is like a `Callable` but cannot throw checked exceptions.
There is no factory method that accepts a `Callable` instance to create a completable future.

The method `allOf` returns a new completable future that completes when all given arguments have completed normally or one has completed exceptionally.
We can use it to wait for concurrent computations to finish and then process their results.
The method `join` is like `get` but wraps checked exceptions in an unchecked `CompletionException`.

In the above example, we do not need to call `join` because none of the computations fails and we call `join` on the individual futures anyway.
In case of failure, using `join` can help to detect exceptional execution quicker, 
because the first computation that completes exceptionally will complete the future returned by `allOf`.
Note that `allOf` neither cancels nor interrupts given computations when one of them completes exceptionally.

The next example implements a race between two computations using completable futures.
```java
    CompletableFuture<String> hello = CompletableFuture.supplyAsync(() -> {
        try {
            TimeUnit.SECONDS.sleep(2);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return "Hello";
    });
    CompletableFuture<String> world = CompletableFuture.supplyAsync(() -> {
        try {
            TimeUnit.SECONDS.sleep(1);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return "World";
    });
    CompletableFuture<Object> winner = CompletableFuture.anyOf(hello, world);
    System.out.println(winner.join());
```
This program prints `World`.
We create completable futures using `supplyAsync` again and handle a possible `InterruptedException` of `sleep` by restoring the interrupt status.
The method `anyOf` returns a future that completes with the result (or exception) of the first one of the given futures that completes.
In this race, the winner does not interrupt the loser because, like `allOf`, `anyOf` also neither cancels nor interrupts given computations.

There are many more methods to create new completable futures from existing ones.
We will come back to some of them after creating completable futures in our executors.

## Creating Completable Futures

We can adjust the `submit` method of our own executors to return a completable future instead of a simple one.
```java
    public <T> CompletableFuture<T> submit(Callable<T> callable) {
        CompletableFuture<T> future = new CompletableFuture<>();
        execute(() -> {
            try {
                future.complete(callable.call());
            } catch (Exception exception) {
                future.completeExceptionally(exception);
            }
        });
        return future;
    }
```
Here we create a completable future using the default constructor.
Again, we call `execute` to run the computation given as `Callable` instance.
We pass a `Runnable` that catches potential exceptions and uses `complete` or `completeExceptionally` to complete the created future.

Executors in the standard library do not return completable futures,
but we can pass an executor as additional argument to `supplyAsync` to use it to run computations that do not throw checked exceptions.

## Transforming Completable Futures

There are many more methods that create new completable futures from existing ones.
We list some of them here.
See `OwnNewThreadPerTaskExecutorTest` for examples of how to use the shown methods.

The method `thenAccept` has the following signature (simplifying bounded type variables for clarity.)
```java
CompletableFuture<Void> thenAccept(Consumer<T> consumer);
```
It returns a new future representing a computation that passes the result of the original future to the given consumer on normal completion.
The type `Void` cannot be instantiated and is used with futures that do not return a meaningful result.

The method `thenApply` has the following signature.
```java
<U> CompletableFuture<U> thenApply(Function<T, U> function);
```
When we replace the type `CompletableFuture` with `Stream` or `Optional`,
this signature is the same as that for the `map` method of those types.
`thenApply` returns a new future that passes the result of the original future to the given function and completes with the result of the application.

The method `thenCompose` has the following signature.
```java
<U> CompletableFuture<U> thenCompose(Function<T, CompletableFuture<U>> function);
```
The signature of `thenCompose` corresponds to that of `flatMap` for streams or optionals.
`thenCompose` returns a new future that (on normal completion) passes the result of the original future to the given function and then behaves like the result of that function.

The method `whenComplete` is useful to react to the completion of a future regardless of whether it completes normally or exceptionally.
It has the following signature.
```java
CompletableFuture<T> whenComplete(BiConsumer<T, Throwable> consumer);
```
The passed consumer has two arguments and one of them will be `null` depending on whether the original future completes normally or exceptionally.
`whenComplete` returns a new future that passes the result or exception of the original future to the given consumer.
The created future returns the same result as the original one on normal completion.
If the original future completes exceptionally, the returned future also completes exceptionally with the same exception.

The method `handle` is similar to `whenComplete` but can be used to turn a future that completes exceptionally into one that completes normally.
It has the following signature.
```java
<U> CompletableFuture<U> handle(BiFunction<T, Throwable, U> function);
```
The passed function has two arguments and one of them will be `null`.
`handle` will return a future that completes normally with the result of the given function, unless this function throws an exception.

All presented methods are available in asynchronous variants where the given functions are executed using a predefined or provided executor.

