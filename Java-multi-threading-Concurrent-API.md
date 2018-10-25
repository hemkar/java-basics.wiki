The concurrency utilities are contained in the java.util.concurrent package and in its **two subpackages**: **java.util.concurrent.atomic** and **java.util.concurrent.locks.**

Key features of java.util.concurrent.
* Synchronizers
* Executors
* Concurrent collections
* The Fork/Join Framework


**Synchronizers:** The synchronizer classes defined by java.util.concurrent are
* **Semaphore**: Implements the classic semaphore.
* **CountDownLatch**: Waits until a specified number of events have occurred.
* **CyclicBarrier**: Enables a group of threads to wait at a predefined execution point.
* **Exchanger**: Exchanges data between two threads.
* **Phaser**: Synchronizes threads that advance through multiple phases of an operation.

**java.util.concurrent.atomic**:
It provides a means of efficiently updating the value of a variable without the use of locks.This is accomplished through the use of classes, such as **AtomicInteger** and **AtomicLong** and methods, such as compareAndSet( ), decrementAndGet(), and getAndSet( ). 

**java.util.concurrent.locks**:
At the core of this alternative is the Lock interface, which defines the basic mechanism used to acquire and relinquish access to an object. The key methods are lock( ), tryLock( ), and unlock( ).