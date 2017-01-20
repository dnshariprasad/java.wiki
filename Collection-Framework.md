### Iterable (I)- 

**Methods :**

* Iterator<T> iterator();

* forEach

* spliterator

### Collection (I)- 

**Methods :**

* int size();

* boolean add(E e);

* boolean addAll(Collection<? extends E> c);

* boolean isEmpty();

* boolean contains(Object o);

* boolean containsAll(Collection<?> c);

* void clear();

* boolean remove(Object o);

* boolean removeAll(Collection<?> c);

* Object[] toArray();

* <T> T[] toArray(T[] a);
  

### List (I)- 
1. List <- Collection 
2. Duplicates are allowed.
3. Insertion order preserved.

Implementation classes : ArrayList, LinkedList, Vector (1.0) <- Stack (1.0) 

### Set (I)- 

1. Set <- Collection
2. Duplicates are not allowed.
3. Insertion order not preserved. 

Implementation classes : Set <- HashSet <- LinkedHashSet

### SortedSet (I)- 

1. SortedSet <- Set
2. Duplicates are not allowed.
3. Insertion order preserved. 

### NavigableSet (I)- 

1. NavigableSet <- SortedSet

### TreeSet (I)- 

1. TreeSet <- NavigableSet

