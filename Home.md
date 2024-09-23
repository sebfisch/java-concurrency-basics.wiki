# Introduction to Concurrency and Parallelism in Java

Computers can do many things at the same time. Operating systems run multiple programs simultaneously, so we can listen to music while browsing the web. A text editing program might search through one file while we edit another. Computers can also do the same thing on many processors. Image manipulation software often uses multiple cores when applying costly operations to large images.

Parallelism and concurrency are related but separate concepts. Parallelism is about how a program is executed, concurrency is about how a program is written. In traditional programming languages like Java, that support statements mutating memory explicitly, how a program is written is often close to how it is executed. It is still useful to distinguish between these concepts.

Using parallelism means to execute a program using multiple processors or cores (or, with hyper-threading, using multiple logical threads.) Programs can be executed in parallel even if they are written without primitives for concurrent programming. Different sub-expressions of an expression could be evaluated on different cores if evaluation is costly. In Java, stream pipelines can be processed sequentially or in parallel with minimal changes to the underlying code. Some programs do not require doing multiple things at the same time but still benefit from parallel execution on many cores.

Other programs do require an explicit notion of doing multiple things at the same time. Such programs must be written with special support from programming languages for managing multiple so called threads of execution. Different threads of a program can be regarded as separate programs accessing the same memory and files. They can be (and usually are) coordinated, for example to wait for and consume results computed by other threads. Defining and coordinating multiple threads of execution in a program is called concurrent programming.

Concurrent programs can be executed using parallelism if the executing computer has multiple cores. They can also be executed sequentially where a scheduler switches between different threads usually in quick succession. The order in which statements in different threads are executed is generally unspecified. Executing a concurrent program can have non-deterministic effects, meaning that different runs may behave differently, regardless of whether they are executed using parallelism or not.

This tutorial introduces Java's API for programming concurrently. 
We will re-implement parts of the standard library and discuss core concepts on the way.

- [Threads, Runnables, and Executors](https://github.com/sebfisch/java-concurrency-basics/wiki/Threads,-Runnables,-and-Executors)
- [Thread Coordination](https://github.com/sebfisch/java-concurrency-basics/wiki/Thread-Coordination)
- [Managing Tasks with Futures](https://github.com/sebfisch/java-concurrency-basics/wiki/Managing-Tasks-with-Futures)
- [Explicit Locks and Conditions](https://github.com/sebfisch/java-concurrency-basics/wiki/Explicit-Locks-and-Conditions)
- [Concurrent Collections](https://github.com/sebfisch/java-concurrency-basics/wiki/Concurrent-Collections)
- [Parallel Streams](https://github.com/sebfisch/java-concurrency-basics/wiki/Parallel-Streams)

The underlying source code is available online, and this tutorial includes tasks to extend it. If you want to follow along, you can use your own Java development environment supporting Java 21 or start a code space in you own fork of this repository. 