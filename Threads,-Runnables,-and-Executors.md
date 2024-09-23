# Threads and Runnables

We can define a concurrent thread of execution in Java by creating an instance of the
[`Thread`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
class.
The class implements
[`Runnable`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Runnable.html)
which is a
[functional interface](https://docs.oracle.com/javase/specs/jls/se14/html/jls-9.html#jls-9.8)
defining a `run` method with the following signature.
```java
public void run();
```
We could define a subclass of `Thread` to override `run` with a custom implementation.
Another option is to pass a `Runnable` to the `Thread` constructor, for example as a 
[lambda expression](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html).
The following program creates a thread, starts it and then waits for it to finish execution.
```java
public static void main(String[] args) throws InterruptedException {
    Thread helloWorld = new Thread(() -> System.out.println("Hello, World!"));
    helloWorld.start();
    helloWorld.join();
}
```
When we run this program it will print `Hello, World!` and then exit.
In order to kick off execution we need to call the thread's `start` method.
After calling `start` the created thread will run independently from the main program.
We can call `join` to block the main program until the thread finishes.
Threads can be interrupted and `join` throws an `InterruptedException` when that happens.
One way to handle interruptions is to not catch a corresponding `InterruptedException`.
We will discuss thread interruption in detail later.

A program can start as many threads as the system it runs on allows.
The following program starts ten threads and waits for their execution.
```java
    List<Thread> threads = IntStream
            .range(0, 10)
            .mapToObj(n -> new Thread(() -> System.out.println(n)))
            .toList();

    for (Thread thread : threads) {
        thread.start();
    }

    for (Thread thread : threads) {
        thread.join();
    }
```
When we run this program it prints ten lines with numbers from 0 to 9.
Multiple threads can be executed in parallel in Java, and the order of their execution in non-deterministic.
Consequently, the order in which the lines are printed may vary from one run of the program to another.

# Executors

The
[`Executor`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/Executor.html)
interface abstracts a threads ability to execute a `Runnable`.
It defines a single method `execute` with the following signature.
```java
public void execute(Runnable task);
```
Although Executors are not required to execute passed `Runnable` instances on a different thread, they often do.
The standard library defines a factory method `Executors.newThreadPerTaskExecutor()` returning an `Executor` 
that starts a new `Thread` for each submitted task.
We can define our own version of such an `Executor` as follows.
```java
public class NewThreadPerTaskExecutor implements Executor {
    @Override
    public void execute(Runnable task) {
        new Thread(task).start();
    }
}
```
We can rewrite the earlier program to use our `Executor` instead of using threads directly.
```java
    Executor executor = new NewThreadPerTaskExecutor();
    executor.execute(() -> System.out.println("Hello"));
    IntStream.range(0, 10)
            .forEach(n -> executor.execute(() -> System.out.println(n)));
```
In this version we have no way of explicitly waiting for the started threads to finish because the threads are hidden in the `Executor` implementation.
The JVM will wait for platform threads started from the main method (like those used in our examples) before shutdown
unless we mark them as *daemon* explicitly.

The standard library defines an interface
[`ExecutorService`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
that extends `Executor` and provides additional methods for thread management.
We will extend our implementation with similar methods in the next sections.

