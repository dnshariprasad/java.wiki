####Process
A process can have multiple threads in it.

####Multiprocessing
Processor - Single 

User - Multiple  
   
Tasks - Multiple

####Multitasking
Processor - Single 

User - Single     

Tasks - Multiple

####Multithreading
Processor - Single 

User - Single     

Threads - Multiple

####Thread
* Thread is a light weight processes because it shares existing resources.
* A thread of execution.
* At least one single thread should be there to run an application.
* There will be a JVM Thread Scheduler to schedule Threads and it negotiate with operating system scheduler to run threads. i.e, it is two lever process.
* Nothing can be guaranteed about threads execution.

* create thread object Thread t new Thread();

* to start thread t.start();

* Thread starts execution from run() method and it will have it own stack. 

* But if we start() Thread class object nothing will happen because nothing in run().

* We have to ways to create thread.
 1. extend Tread
 2. implements Runnable

* "implements Runnable" is better than "extend Tread".
````

class Downloader extends Thread{
public void run(){
....
....
}

Downloader d=new Downloader(); //create thread object
d.start(); // start thread

```
1. Generally we inheritance to produce a subclass which is more advanced or better equipped or latest code than super class.
2. In this case are we really doing anything better than a Thread class ? - not really, we are just overriding run().
3. So to just override run() we don't need to inherit the entire Thread class so it is bad practice.
4. So Java API gives a Runnable interface but "implements Runnable" doesn't make your class as thread.

````

class Downloader implements Runnable{
public void run(){
....
....
}

Downloader d=new Downloader(); //create thread object
Thread t=new Thread(d); // link runnable target to thread 
t.start(); // start thread

```

* **Constructors** offered by Thread
 - Runnable target - Object in with run() implementation exist.
 - String threadName - name that can be given to a thread.
 - ThreadGroup group - A group into which the current thread should be part of.

   Constructors with all combinations of these three allowed along with empty constrictor.

---
####See also

* [Life cycle of a Thread](https://github.com/dnshariprasad/java/wiki/Life-cycle-of-a-Thread)
* [Synchronization](https://github.com/dnshariprasad/java/wiki/Synchronization)


####References : 
* [YouTube - Java9s](https://www.youtube.com/watch?v=O_Ojfq-OIpM)
* [JAVAVIDS](https://www.youtube.com/watch?v=kDoTQKZoOy8)