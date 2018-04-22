=PriorityQueue=
==经典问题==
* Top k, k smallest
* find median
* BFS2

* heapify: O(n) convert an arbitary array to its PriorityQueue representation.  (percolateUp, percolateDown)
* The prerequisite of O(logn) for update() is the position(index) must be known
== Possible solutions to make update(value) / remove(value) more efficient ==
* **Lazy deletion**: mark the value as delete but not really remove it. remove it only when it is at the top of the heap.
* **Maintail the mapping of the value with its position(index). HashMap**  (This will be powerful, but hard to implement (need to implement all internal operaitons of the PriorityQueue))
* **Use "TreeSet/TreeMap"**

==Difference between PriorityQueue and Balanced BST (TreeMap, TreeSet)==
```
                       PriorityQueue             TreeMap, TreeSet
getMax/Min                O(1)                        O(logn)
Search                    O(n)                        O(logn)
Conducting the sorted seq O(nlogn)                    O(n)
floor(largest smaller)    O(n)                        O(logn)
ceiling(smallest larger)  O(n)                        O(logn)
Range View                O(n)                        O(logn + k) - k is the number of elements in the range.
```

TreeMap API
```
ceilingEntry(K key)
ceilingKey(K key)
floorEntry(K key)
floorKey(K key)
firstEntry()
firstKey()
lastEntry()
lastKey()
pollFirstEntry()
pollLastEntry()
subMap(K fromeKey, boolean fromInclusive, K toKey, boolean toInclusive)
headMap(K toKey)
headMap(K toKey, boolean inclusive)
tailMap(K fromKey)
tailMap(K fromKey, boolean inclusive)
```

TreeSet API
```
first()
floor(E e)
ceiling(E e)
last()
pollFirst()
pollLast()
subSet(K fromeKey, boolean fromInclusive, K toKey, boolean toInclusive)
headSet(E toElement)
headSet(E toElement, boolean inclusive)
SortedSet<E> tailSet(E fromElement)
SortedSet<E> tailSet(E fromElement, boolean inclusive)
```

The benefit of PriorityQueue
* getMax in maxHeap or getMin in minHeap is O(1)
The benefits of TreeMap/TreeSet(BBST):
* update /delete value is O(logn)
* we can achieve at the same time, get max and get min are all O(logn)
* floor()/ ceiling() is O(logn)
* lookup is O(logn)
* sorted sequenced view / range view is much more efficient (eg: for subnet with range view in [x, y], you can use iterator to achieve amortized O(1) next())

==Top K problems - Top K smallest / largest==
1. k-th smallest/largest element in unsorted array
2. k smallest/largest elements in unsorted array
3. The k closest points in 3D space to point of (0, 0, 0) - distance to (0, 0, 0)
4. k sorted array/list, pick one element from each of them, what is the smallest range, the range is defined as the difference between the largest one and the smallest one?
```
{1, 5, 1}
{2, 4, 20}
{6, 15}
Solution [5, 4, 6]
```
5. K-diff sorted array (each of the element has at most k as distance to its sorted position), how to sort it efficiently? < O(nlogn)
```
Example:
A = {3, 2, 1, 5, 4, 6} k = 2


time O(nlogK)
```