# Hybrid data structure
## Classic problems
* To implement a data structure that can do two things:
1. void insert(int) - insert a new element

2. int median() get the median of all the inserted elments 


## Map + DDL
* **If you know the position of the node in DDL, remove operation is O(1)**
* *Maintain the order of access sequence.*

**tail - most recently visited**

**head - least recently visited**
* Use Case: Move an element from an arbitrary position to another position with the requirement:
1. remove from arbitrary position - O(1)
2. add to the new position - O(1)

### Classic Problems
* Design a cache that can support: put(key, value), delete(key), get(key), List<Entry> getKMostRecentKeys(int k) -- most recently accessed k <key, value>s. (*HashMap + DDL maintain the access order.*)
* Design LRU Cache (https://leetcode.com/problems/lru-cache/description/) (**Note: no matter get() or put(), before you move it to tail, don't forget to connect its prev and next nodes first.**)


