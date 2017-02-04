|                 | List | Set | SortedSet |
| -------------   |:----:|:---:|:---------:|
| Duplicates      | YES  | NO  | NO        |
| Insertion Order | YES  | NO  | YES       |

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
1. Collection <- List  
2. Duplicates - Yes
3. Insertion Order - Yes

Implementation classes : ArrayList, LinkedList, Vector (1.0) <- Stack (1.0) 

### Set (I)- 

1. Collection <- Set 
2. Duplicates - No
3. Insertion Order - No

Implementation classes : Set <- HashSet <- LinkedHashSet

### SortedSet (I)- 

1. Set <- SortedSet 
2. Duplicates - No
3. Insertion Order - Preserved

### NavigableSet (I)- 

1. NavigableSet <- SortedSet

### TreeSet (I)- 

1. TreeSet <- NavigableSet

####Ref : 
[YouTube - By Durga](https://www.youtube.com/watch?v=Bqv4At5vHVQ&index=1&list=PLd3UqWTnYXOklywocjGz7Z02rqbLegX22)
