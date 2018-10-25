The concurrency utilities are contained in the java.util.concurrent package and in its **two subpackages**: **java.util.concurrent.atomic** and **java.util.concurrent.locks.**

Key features of java.util.concurrent.
* Synchronizers
* Executors
* Concurrent collections
* The Fork/Join Framework


## Synchronizers:
 The synchronizer classes defined by java.util.concurrent are
* **Semaphore**: Implements the classic semaphore.
* **CountDownLatch**: Waits until a specified number of events have occurred.
* **CyclicBarrier**: Enables a group of threads to wait at a predefined execution point.
* **Exchanger**: Exchanges data between two threads.
* **Phaser**: Synchronizes threads that advance through multiple phases of an operation.

**java.util.concurrent.atomic**:
It provides a means of efficiently updating the value of a variable without the use of locks.This is accomplished through the use of classes, such as **AtomicInteger** and **AtomicLong** and methods, such as compareAndSet( ), decrementAndGet(), and getAndSet( ). 

**java.util.concurrent.locks**:
At the core of this alternative is the Lock interface, which defines the basic mechanism used to acquire and relinquish access to an object. The key methods are lock( ), tryLock( ), and unlock( ).

### Semaphore:
In general, to use a semaphore, the thread that wants access to the shared resource tries to acquire a permit. If the semaphore’s count is greater than zero, then the thread acquires a permit, which causes the semaphore’s count to be decremented. Otherwise, the thread will be blocked until a permit can be acquired.

**Semaphore has the two constructors shown here:**
* Semaphore(int **num**)
* Semaphore(int **num**, boolean **how**)

**num** specifies how many threads can access shared resource at a time and if **how **is true it means longest waiting thread will get chance to acquire the lock.

**Semaphore has the two acquire() methods to acquire the lock:**
* void acquire( ) throws InterruptedException //acquires 1 permit
* void acquire(int num) throws InterruptedException // acquires num permits

**Semaphore has the two release() methods to release the lock:**
* void release( ) //releases 1 permit
* void release(int num) // release num permits