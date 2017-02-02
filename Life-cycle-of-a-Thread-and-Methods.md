* There is only 4 states in thread life cycle in java But for better understanding the threads, we are explaining it in the 5 states.

* According to sun - new, runnable, non-runnable and terminated

* For better understanding - New, Runnable, Running, Non-Runnable (Blocked), Terminated

* new - The thread is in new state if you create an instance of Thread class but before the invocation of start() method.

Thread t=new Thread();

* Runnable - The thread is in runnable state after invocation of start() method, but the thread scheduler has not selected it to be the running thread.

t.start();

* Running - The thread is in running state if the thread scheduler has selected it.

* Non-Runnable (Blocked) - This is the state when the thread is still alive, but is currently not eligible to run.

t.sleep(long l)

* Terminated - A thread is in terminated or dead state when its run() method exits.

* We can not start the terminated thread again.

####sleep()

* Used to tell current thread to sleep for certain time.
* Sleep method accepts time milliseconds.
* Can throw InterruptedException.
* Cannot guarantee that a thread goes to sleep for specific time.
* Once the sleep state complete, the thread can move to the Runnable or Running state.

####Thread - Priorities
* All the threads created in java carry normal priority unless specified.
* Priority can be specified from 1 to 10.
* Thread with highest priority will be given preference in execution. But no guarantee.
* Thread Scheduler decides on which threads have to be given chance.
* t,setPriority() can be used to set set priorities on a thread object.
* Thread.MIN_PRIORITY, Thread.NORM-PRIORITY, Thread.MAX-PRIORITY can be used in with t,setPriority().

####yield()

* yield() method tells the currently running thread to give chance to other threads with eaual priority in the thread pool.

####join()
The join() method indicates that the currently running thread should run after the thread (on which join is invoked) completes. **Guaranteed**

####Deprecated Methods

* stop() 
* suspend() 
* resume() 
* destroy() 

instead..

* sleep() 
* interrupt() - used to interrupt a thread which is in sleep state.



 