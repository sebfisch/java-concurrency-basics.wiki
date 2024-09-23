In the previous sections we have used lists as an example of data shared between threads and synchronization to protect access to such shared data.
The standard library provides synchronized wrapper types for collection types that can be used to create thread-safe collections.
For example, `Collections.synchronizedList` creates a list backed by the given list that  uses intrinsic locks to protect concurrent access.

Locking is not the only way to make data thread-safe and other options are often more efficient.
As a consequence, the standard library also provides thread-safe versions of many collection types that do not require locking.
For example, `ConcurrentLinkedDequeue` is similar to `LinkedList` but implements thread-safety without locking.

Additionally, there are predefined collection types that come with built-in support for coordinating access from multiple threads via blocking operations.
For example, `LinkedBlockingQueue` provides an operation `take` that blocks if the queue is empty.

## Task 2: Implement `AlternativeSingleThreadExecutorService` using `BlockingQueue`

Implement a new single thread executor without using implicit or explicit locks directly - instead using a predefined blocking queue.

