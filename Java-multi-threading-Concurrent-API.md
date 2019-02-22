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
It provides a means of efficiently updating the value of a variable without the use of locks.This is accomplished through the use of classes, such as **AtomicInteger** and **AtomicLong** and methods, such as **compareAndSet( )**, **decrementAndGet()**, and **getAndSet( )**. 

**java.util.concurrent.locks**:
At the core of this alternative is the Lock interface, which defines the basic mechanism used to acquire and relinquish access to an object. The key methods are lock( ), tryLock( ), and unlock( ).

### Semaphore:
In general, to use a semaphore, the thread that wants access to the shared resource tries to acquire a permit. If the semaphore’s count is greater than zero, then the thread acquires a permit, which causes the semaphore’s count to be decremented. Otherwise, the thread will be blocked until a permit can be acquired.

**Semaphore has the two constructors shown here:**
* Semaphore(int **num**)
* Semaphore(int **num**, boolean **how**)

**num** specifies how many threads can access shared resource at a time and if **how** is true it means longest waiting thread will get chance to acquire the lock.

**Semaphore has the two acquire() methods to acquire the lock:**
* void acquire( ) throws InterruptedException //acquires 1 permit
* void acquire(int num) throws InterruptedException // acquires num permits

**Semaphore has the two release() methods to release the lock:**
* void release( ) //releases 1 permit
* void release(int num) // release num permits

**Example:**
```java
package com.test.threads;

import java.util.concurrent.Semaphore;

public class SemaPhoreDemo {
	public static void main(String[] args) {
		Semaphore sem = new Semaphore(1);
		Shared shared = new Shared();
		Thread1 t1= new Thread1(sem, shared);
		Thread2 t2= new Thread2(sem, shared);
		
		Thread t3= new Thread(t1);
		Thread t4= new Thread(t2);
		t3.start();
		t4.start();
		
	}
}

class Thread1 implements Runnable {

	Semaphore sem;
	Shared shared;

	public Thread1(Semaphore sem, Shared shared) {
		super();
		this.sem = sem;
		this.shared = shared;
	}

	@Override
	public void run() {
		try {
			sem.acquire();//acquires lock
			for (int i = 0; i < 5; i++) {
				System.out.println(shared.i++);
			}
			sem.release();//releases lock
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}

class Thread2 implements Runnable {

	Semaphore sem;
	Shared shared;

	public Thread2(Semaphore sem, Shared shared) {
		super();
		this.sem = sem;
		this.shared = shared;
	}

	@Override
	public void run() {
		try {
			sem.acquire();//acquires lock
			for (int i = 0; i < 5; i++) {
				System.out.println(shared.i--);
			}
			sem.release();//releases lock
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}

```
Output:
```java
0
1
2
3
4
5
4
3
2
1

```

if we define semaphore as **Semaphore sem = new Semaphore(2);**
In that case Output will be jumbled as both thread can acquire the lock, since we have 2 lock.

**Output:**
```java
0
0
-1
-2
-3
-1
-4
-3
-2
-1

``` 

### CountDownLatch
Sometimes you will want a thread to wait until one or more events have occurred. To handle such a situation, the concurrent API supplies CountDownLatch. A CountDownLatch is initially created with a count of the number of events that must occur before the latch is released. Each time an event happens, the count is decremented. When the count reaches zero, the latch opens.

**Constructor and methods**

* `CountDownLatch(int num)` **//num specifies the number of events that must occur in order for the latch to open.**
To wait on the latch, a thread calls **await( )**, which has the forms shown here:

* `void await( ) throws InterruptedException`  **//wait until latch is broken**

* `boolean await(long wait, TimeUnit tu) throws InterruptedException` **//wait for particular time.It returns false if the time limit is reached and true if the countdown reaches zero.**

* To signal an event, call the **countDown( )** method, shown next:

 **`void countDown( )`** //**decrements the count associated with the invoking object**

**Example:**
```java
package com.test.countdownlatch;

import java.util.concurrent.CountDownLatch;


public class CounDownLatchDemo {

	public static void main(String[] args) throws InterruptedException {
		CountDownLatch cl= new CountDownLatch(5);
		Thread t= new Thread(new myThread(cl));
		t.start();
		cl.await();
		System.out.println("done..");
	}
}

class myThread implements Runnable {

	CountDownLatch cl;

	public myThread(CountDownLatch cl) {
		super();
		this.cl = cl;
	}

	@Override
	public void run() {
		for (int i = 0; i < 10; i++) {
			System.out.println(i);
			cl.countDown();
		}
	}

}
```
**OutPut:**
```java
0
1
2
3
4
5
6
done..
7
8
9
```

### CyclicBarrier 
We can use CyclicBarrier in scenario when 2 or more threads has to wait at predefined execution point until all threads has reached that execution point.
**CyclicBarrier has the following two constructors:**

* `CyclicBarrier(int numThreads)`
* `CyclicBarrier(int numThreads, Runnable action)`

**Here, numThreads specifies the number of threads that must reach the barrier before execution continues. In the second form, action specifies a thread that will be executed when the barrier is reached.**

**How to use cyclicBarrier ?** 
First, create a CyclicBarrier object, specifying the number of threads that you will be waiting for. Next, when each thread reaches the barrier, have it **call await( ) on that object**. This will pause execution of the thread until all of the other threads also call await( ). Once the specified number of threads has reached the barrier, await( ) will return and execution will resume.

**The await( ) method has the following two forms:**

* `int await( ) throws InterruptedException, BrokenBarrierException`
* `int await(long wait, TimeUnit tu) throws InterruptedException, BrokenBarrierException, TimeoutException`

The first form waits until all the threads have reached the barrier point. The second form waits only for the period of time specified by wait. The units represented by wait are specified by tu. Both forms return a value that indicates the order that the threads arrive at the barrier point. The first thread returns a value equal to the number of threads waited
upon minus one. The last thread returns zero.

**Example:**
```java
package com.test.cyclicbarrier;

import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;

public class CyclciBarrierDemo {

	public static void main(String[] args) {
		CyclicBarrier cb= new CyclicBarrier(3,new myTh());
		new cyclicBarrierThread(cb,"A");
		new cyclicBarrierThread(cb,"B");
		new cyclicBarrierThread(cb,"C");
		new cyclicBarrierThread(cb,"D");
		new cyclicBarrierThread(cb,"E");
		new cyclicBarrierThread(cb,"F");
		new cyclicBarrierThread(cb,"G");
	}

}

class cyclicBarrierThread implements Runnable{

	CyclicBarrier cb;
	String s;
	
	public cyclicBarrierThread(CyclicBarrier cb,String s) {
		super();
		this.cb = cb;
		this.s=s;
		new Thread(this).start();
	}

	@Override
	public void run() {
		try {
			System.out.println("Thraead reached"+Thread.currentThread().getName());
			cb.await();
		} catch (InterruptedException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (BrokenBarrierException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
	}
	
}

class myTh implements Runnable{

	@Override
	public void run() {
		System.out.println("inside myTh");
	}
	
}

```
**A CyclicBarrier can be reused because it will release waiting threads each time the specified number of threads calls await( ).**

**OUTPUT:**
```java
Thraead reached Thread-1
Thraead reached Thread-2
Thraead reached Thread-3
inside myTh
Thraead reached Thread-0
Thraead reached Thread-5
Thraead reached Thread-4
inside myTh
Thraead reached Thread-6
```

### Exchanger
The operation of an Exchanger is astoundingly simple: it simply waits until two separate threads call its exchange( ) method.For example, one thread might prepare a buffer for receiving information over a network connection. Another thread might fill that buffer with the information from the connection. The two threads work together so that each time a new buffer is needed, an exchange is made.

Exchanger is a generic class that is declared as shown here:
Exchanger<V>

The only method defined by Exchanger is exchange( ), which has the two forms shown here:
`V exchange(V objRef) throws InterruptedException`
`V exchange(V objRef, long wait, TimeUnit tu) throws InterruptedException, TimeoutException`

Here, objRef is a reference to the data to exchange.The
key point about exchange( ) is that it won’t succeed until it has been called on the same Exchanger object by two separate threads.

```java
package com.test.exchanger.demo;

import java.util.concurrent.Exchanger;

public class ExchangerDemo {

	public static void main(String[] args) {
		Exchanger<String> exchange = new Exchanger<>();
		new MakeString(exchange);
		new UseString(exchange);

	}
}

class MakeString implements Runnable {

	Exchanger<String> exc;
	String s = new String();

	public MakeString(Exchanger<String> exc) {
		super();
		this.exc = exc;
		new Thread(this).start();
	}

	@Override
	public void run() {

		char c = 'A';
		for (int i = 0; i < 4; i++) {

			for (int j = 0; j < 3; j++) {
				s +=(c++);
			}
			try {
				s=exc.exchange(s);
			} catch (InterruptedException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}		}
	}

}

class UseString implements Runnable {

	Exchanger<String> exc;
	String s = new String();

	public UseString(Exchanger<String> exc) {
		super();
		this.exc = exc;
		new Thread(this).start();
	}

	@Override
	public void run() {

		for (int i = 0; i < 4; i++) {
			try {
				System.out.println(exc.exchange(new String()));
			} catch (InterruptedException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
	}

}

```
**OUTPUT:**
```java
ABC
DEF
GHI
JKL

```

## Callable and Future
Callable interface represents a thread that returns a value. An application can use Callable objects to compute results that are then returned to the invoking thread.

Callable is a generic interface that is defined like this:

```java interface Callable<V>```

V indicates the type of data returned by the task. Callable defines only one method,
call( ), which is shown here:

```java V call( ) throws Exception ```

A Callable task is executed by an ExecutorService, by calling its **submit( )** method. There are **three forms of submit( )**, but only one is used to execute a Callable. It is shown here:

```java <T> Future<T> submit(Callable<T> task)```
Here, task is the Callable object that will be executed in its own thread. The result is returned through an object of type **Future**.

Future is a generic interface that represents the value that will be returned by a Callable object. Because this value is obtained at some future time, the name Future is appropriate.Future is defined like this:

```java interface Future<V>``` Here, V specifies the type of the result.

To obtain the returned value, you will call Future’s get( ) method, which has these two forms:

```java 
V get( ) throws InterruptedException, ExecutionException
V get(long wait, TimeUnit tu) throws InterruptedException, ExecutionException, TimeoutException
```

The first form waits for the result indefinitely. The second form allows you to specify a timeout period in wait. The units of wait are passed in tu, which is an **object of the TimeUnit enumeration**,

following program illustrates Callable and Future by creating three tasks that perform three different computations.

```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

class CallableDemo {
	public static void main(String args[]) {
		ExecutorService es = Executors.newFixedThreadPool(3);
		Future<Integer> f;
		Future<Double> f2;
		Future<Integer> f3;
		System.out.println("Starting");
		f = es.submit(new Sum(10));
		f2 = es.submit(new Hypot(3, 4));
		f3 = es.submit(new Factorial(5));
		try {
			System.out.println(f.get());
			System.out.println(f2.get());
			System.out.println(f3.get());
		} catch (InterruptedException exc) {
			System.out.println(exc);
		} catch (ExecutionException exc) {
			System.out.println(exc);
		}
		es.shutdown();
		System.out.println("Done");
	}
}

// Following are three computational threads.
class Sum implements Callable<Integer> {
	int stop;

	Sum(int v) {
		stop = v;
	}

	public Integer call() {
		int sum = 0;
		for (int i = 1; i <= stop; i++) {
			sum += i;
		}
		return sum;
	}
}

class Hypot implements Callable<Double> {
	double side1, side2;

	Hypot(double s1, double s2) {
		side1 = s1;
		side2 = s2;
	}

	public Double call() {
		return Math.sqrt((side1 * side1) + (side2 * side2));
	}
}

class Factorial implements Callable<Integer> {
	int stop;

	Factorial(int v) {
		stop = v;
	}

	public Integer call() {
		int fact = 1;
		for (int i = 2; i <= stop; i++) {
			fact *= i;
		}
		return fact;
	}

}

```
**Output:**
```java
Starting
55
5.0
120
Done
```