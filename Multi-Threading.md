## Parallel Fork/Join Framework
The Fork-Join Framework provides a highly specialized ExecutorService.It is used in case we have very big task. EX: Filling up a 100,000,000-element array with randomly generated values.
When using the Fork-Join Framework, your tasks will be coded to decide how many levels of recursion (how many times to subdivide) are appropriate. You'll want to split things up into enough subtasks that you have enough tasks to keep all of your CPUs utilized.
Just because you can use Fork-Join to solve a problem doesn't always mean you should.The effort involved in subdividing the problem and assigning those tasks to workers (threads) can sometimes be more than the actual work you want to perform.

* **ForkJoinPool:**
The Fork-Join ExecutorService implementation is java.util.concurrent.ForkJoinPool. You will typically submit a single task to a ForkJoinPool and await its completion. The ForkJoinPool and the task itself work together to divide and conquer the problem. Any problem that can be recursively divided can be solved using Fork-Join.

You can create ForkJoinPool by :
```java
ForkJoinPool fjPool = new ForkJoinPool();
```
The **no-arg ForkJoinPool constructor** creates an instance that will use the **Runtime.availableProcessors() method** to determine the level of parallelism. The level of parallelism determines the number of threads that will be used by the ForkJoinPool.There is also a ForkJoinPool(int parallelism) constructor that allows you to override the number of threads that will be used.

* **ForkJoinTask**
With the Fork-Join Framework, a java.util.concurrent.ForkJoinTask instance is created to represent the task that should be accomplished. This is different from other executor services that primarily used either Runnable or Callable. Important methods of ForkJoinTask: **compute(), fork(), and join()**
A ForkJoinTask subclass is where you will perform most of the work involved in completing a Fork-Join task. ForkJoinTask is an abstract base class,it has two subclasses, **RecursiveTask and RecursiveAction**.

* **Fork method**:
With the Fork-Join Framework,** each thread** in the ForkJoinPool **has a queue** of the tasks it is working on; this is unlike most ExecutorService implementations that have a single shared task queue.The fork() method places a ForkJoinTask
in the current thread's task queue.
The fork() method places a ForkJoinTask in the current thread's task queue. A normal thread does not have a queue of tasks—only the specialized threads in a ForkJoinPool do. This means that you can't call fork() unless you are within a ForkJoinTask that is being executed by a ForkJoinPool.
Initially, only a single thread in a ForkJoinPool will be busy when you submit a task. That thread will begin to **subdivide the tasks into smaller tasks**. Each time a task is **subdivided into two subtasks, you fork (or queue) the first task and compute the second task**. In the event you need to subdivide a task into more than two subtasks, **each time you split a task, you would fork every new subtask except one (which would be computed)**.

```java
class ForkJoinPaintTask {
	compute() {
		if (isFenceSectionSmall()) { // is it a manageable amount of work?
			paintFenceSection(); // do the task
		} else { // task too big, split it
			ForkJoinPaintTask leftHalf = getLeftHalfOfFence();
			leftHalf.fork(); // queue left half of task
			ForkJoinPaintTask rightHalf = getRightHalfOfFence();
			rightHalf.compute(); // work on right half of task
			leftHalf.join(); // wait for queued task to be complete
		}
	}
}
```
* **Work Stealing**:
The call to fork() is placed before the call to compute() or join().A key feature of the Fork-Join Framework is work stealing. Work stealing is how the other threads in a ForkJoinPool will obtain tasks.The nonbusy threads in a ForkJoinPool will attempt to steal the oldest (and therefore largest) task from any Fork-Join thread with queued tasks.In order to finish executing the Fork-Join task as soon as possible, the threads that finish their portions of the work first will start to steal work from the slower threads—this way, you will be able to keep all of the CPU involved.Subdividing the tasks is extra work—if you do it too much, you might hurt performance. Subdivide your tasks enough to keep all CPUs busy, but not more than is needed.

* **Join Method:**
After calling join() below things can happen.
  * The task you call join() on might already be done. Remember you are calling join() on a task that already had fork() called. The task might have been stolen and completed by another thread. In this case, calling join() just verifies the task is complete and you can continue on.
  * The task you call join() on might be in the middle of being processed. Another thread could have stolen the task, and you'll have to wait until the joined task is done before continuing.
  * The task you call join() on might still be in the queue (not stolen). In this case, the thread calling join() will execute the joined task.
* **RecursiveAction class:**
If you need to create a ForkJoinTask that **does not return a result**, then you should **subclass RecursiveAction**. **RecursiveAction extends ForkJoinTask** and has a **single abstract compute method** that you must implement:
```java
protected abstract void compute();
```
Example: 
```java
import java.util.concurrent.RecursiveAction;
import java.util.concurrent.ThreadLocalRandom;

public class RandomInitRecursiveAction extends RecursiveAction {
	private static final int THRESHOLD = 10000;
	private int[] data;
	private int start;
	private int end;

	public RandomInitRecursiveAction(int[] data, int start, int end) {
		this.data = data;
		this.start = start; // where does our section begin at?
		this.end = end; // how large is this section?
	}

	@Override
	protected void compute() {
		if (end - start <= THRESHOLD) { // is it a manageable amount of work?
		// do the task
			for (int i = start; i < end; i++) {
				data[i] = ThreadLocalRandom.current().nextInt();
			}
		} else { // task too big, split it
			int halfWay = ((end - start) / 2) + start;
			RandomInitRecursiveAction a1 = new RandomInitRecursiveAction(data,
					start, halfWay);
			a1.fork(); // queue left half of task
			RandomInitRecursiveAction a2 = new RandomInitRecursiveAction(data,
					halfWay, end);
			a2.compute(); // work on right half of task
			a1.join(); // wait for queued task to be complete
		}
	}
}
```
* **invokeAll method:**
Sometimes, you will see one of the **invokeAll methods from the ForkJoinTask class used in place of the fork/compute/join method combination**. The invokeAll methods are convenience methods that can save some typing. Using them will also help you avoid bugs! The **first task passed to invokeAll will be executed (compute is called), and all additional tasks will be forked and joined**.
