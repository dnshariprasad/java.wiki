* There is only 4 states in thread life cycle in java But for better understanding the threads, we are explaining it in the 5 states.

* According to sun - new, runnable, non-runnable and terminated

* For better understanding - New, Runnable, Running, Non-Runnable (Blocked), Terminated

* new - The thread is in new state if you create an instance of Thread class but before the invocation of start() method.

* Runnable - The thread is in runnable state after invocation of start() method, but the thread scheduler has not selected it to be the running thread.

* Running - The thread is in running state if the thread scheduler has selected it.

* Non-Runnable (Blocked) - This is the state when the thread is still alive, but is currently not eligible to run.

* Terminated - A thread is in terminated or dead state when its run() method exits.

