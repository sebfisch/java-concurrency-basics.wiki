In the previous sections we have used lists as an example of data shared between threads and synchronization to protect access to such shared data.
The standard library provides synchronized wrapper types for collection types that can be used to create thread-safe collections.
For example, `Collections.synchronizedList` creates a list backed by the given list that  uses intrinsic locks to protect concurrent access.

Locking is not the only way to make data thread-safe and other options are often more efficient.
As a consequence, the standard library also provides thread-safe versions of many collection types that do not require locking.
For example, `ConcurrentLinkedDequeue` is similar to `LinkedList` but implements thread-safety without locking.

Additionally, there are predefined collection types that come with built-in support for coordinating access from multiple threads via blocking operations.
For example, `LinkedBlockingQueue` provides an operation `take` that blocks if the queue is empty.

## Task 2: Implement `AlternativeSingleThreadExecutorService` using `BlockingQueue`

Implement unsupported operations in `AlternativeSingleThreadExecutorService` without using implicit or explicit locks directly - 
instead using a predefined blocking queue.
Enable `@Disabled` tests in `AlternativeSingleThreadExecutorTest` to test your implementation.

1. `shutdown` should prevent the executor from accepting any more tasks and allow submitted tasks to be executed before terminating the worker thread.
3. `isTerminated` should indicate if the executor has been shut down and all submitted tasks have been executed.
4. `awaitTermination` should block until the executor is terminated.
5. `shutdownNow` should shut down the executor, clear the task queue and return any remaining tasks. It should interrupt the worker thread to terminate it.

Make sure that the worker thread does not terminate unless the executor has been shut down and the task queue is empty.
Without access to a lock, the implementation needs to await termination in a different way.
If the worker thread terminates correctly, `join` can be used to wait for it to terminate.
Think about how you can signal the worker on shutdown without access to `notify` or `signal` related to a lock.

