https://leetcode.com/problems/search-insert-position/description/


Given a sorted array and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You may assume no duplicates in the array.

Here are few examples.
[1,3,5,6], 5 → 2
[1,3,5,6], 2 → 1
[1,3,5,6], 7 → 4
[1,3,5,6], 0 → 0

Solution 1:
1. check if the target is at the start of the array or at the end of the array.
2. find any matched element
3. if there exists matched element, return its location.
4. else return the location + 1;
```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        
        if (nums[0] >= target) {
            return 0;
        }
        
        if (nums[nums.length - 1] < target) {
            return nums.length;
        }
        
        int left = 0;
        int right = nums.length - 1;
        
        while (left + 1 < right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid;
            } else {
                right = mid;
            }
        }
        
        if (nums[left] == target) {
            return left;
        } else {
            return left + 1;
        }
    }
}
```

Solution 2: **Largest smaller than the target. the answer is i + 1**
```java
class Solution {
    public int searchInsert(int[] nums, int target) {
        if (nums == null || nums.length == 0) {
            return 0;
        }
        
        if (nums[0] >= target) {
            return 0;
        }
        
        int left = 0;
        int right = nums.length - 1;
        
        while (left + 1 < right) {
            int mid = left + (right - left) / 2;
            
            if (nums[mid] == target) {
                right = mid;
            } else if (nums[mid] < target) {
                left = mid;
            } else {
                right = mid;
            }
        }
        
        if (nums[right] < target) {
            return right + 1;
        }
        
        if (nums[left] < target) {
            return left + 1;
        }
        
        return -1;
    }
}
```