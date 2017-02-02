####Thread Safety

* Code Synchronization helps in preventing multiple threads execution a code simultaneously.
* Code Synchronization is implanted with the help of Locks.
* A thread that is trying to access the code that is marked as Synchronized should acquire the lock from the object.
* Every object has a lock. only one lock per object.
* Every class has a lock. Only one lock per loaded class file.(for static methods)
* Synchronize can only be applied for methods and blocks but not to classes and fields.
* One Synchronize can run at any one point of time.
* Unnecessary code synchronization will effect the application performance. One should be really thoughtful.

---
####See also

* [Life cycle of a Thread](https://github.com/dnshariprasad/java/wiki/Life-cycle-of-a-Thread)
* [Synchronization](https://github.com/dnshariprasad/java/wiki/Synchronization)