Binary search is a classic decrease-and-conquer technique: progressively shrink the search interval to reduce the problem size.

Using [704. Binary Search](https://leetcode.cn/problems/binary-search/) as an example, here are several common binary search templates.

# Template 1
The while loop terminates with an empty search interval.

Suitable when:

1. The input array contains exactly one occurrence of the target.
2. You want to exhaust the search interval if no target is found.
```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        l, r = 0, len(nums) - 1
        
        while l <= r:
            m = (l + r) // 2
            if nums[m] < target:
                l = m + 1
            elif nums[m] > target:
                r = m - 1
            elif nums[m] == target:
                return m
        return -1
```
- Initial Condition: `left = 0, right = length - 1`
- Termination: `left > right`
- Searching Left: `right = mid - 1`
- Searching Right: `left = mid + 1`
- Search interval: inclusive on both ends.

# Template 2
Use a half-open search interval [left, right). The loop terminates when left == right if the target is not found.
```python
class Solution:
    def search(self, nums: List[int], target: int) -> int:
        l, r = 0, len(nums)
        
        while l < r:
            m = (r + l) // 2
            if nums[m] < target:
                l = m + 1
            elif nums[m] > target:
                r = m
            elif nums[m] == target:
                return m
        return -1
```
- Initial Condition: `left = 0, right = length`
- Termination: `left == right`
- Searching Left: `right = mid`
- Searching Right: `left = mid + 1`
- Search interval: half-open [left, right).

Here are three different templates for solving binary search problems:

Template #1: Search for a target value in a sorted array
```python
def binarySearch(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```
Template #2: Search for the first occurrence of a target value in a sorted array
```python
def binarySearchFirst(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right) // 2
        if nums[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left if nums[left] == target else -1
```
Template #3: Search for the last occurrence of a target value in a sorted array
```python
def binarySearchLast(nums, target):
    left, right = 0, len(nums) - 1
    while left < right:
        mid = (left + right + 1) // 2
        if nums[mid] > target:
            right = mid - 1
        else:
            left = mid
    return left if nums[left] == target else -1
```
The differences between the three templates:

Template #1 is for searching for a target value in a sorted array. It returns the index of the target value if it exists, or -1 if it does not exist.

Template #2 is for searching for the first occurrence of a target value in a sorted array. It returns the index of the first occurrence of the target value if it exists, or -1 if it does not exist.

Template #3 is for searching for the last occurrence of a target value in a sorted array. It returns the index of the last occurrence of the target value if it exists, or -1 if it does not exist.


# Classic problems
| Problems                                                                                                     | Rating                                                                                                                                                                    | Level|Comment|
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | ---- |
| [704. Binary Search](https://leetcode.cn/problems/binary-search/) | 🌟🌟🌟🌟🌟 | <font color=green> Easy </font>|Introductory problem|
|[4. Median of Two Sorted Arrays](https://leetcode.cn/problems/median-of-two-sorted-arrays/)|🌟🌟🌟🌟🌟| <font color=red> Hard </font>|One of the hardest binary search problems; `Amazon`, `ByteDance`, `Apple`, `Microsoft`|
|[875.Koko Eating Bananas](https://leetcode.cn/problems/koko-eating-bananas/)|| <font color=yellow> `Medium` </font>||
|[33.Search in Rotated Sorted Array](https://leetcode.cn/problems/search-in-rotated-sorted-array/)|🌟🌟🌟🌟🌟| <font color=yellow> `Medium` </font>|`Amazon`, `Microsoft`, `Facebook`, `Bytedance`|
|[153.Find Minimum in Rotated Sorted Array](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/)|🌟🌟🌟🌟| <font color=yellow> `Medium` </font>||
|[981.Time Based Key-Value Store](https://leetcode.cn/problems/time-based-key-value-store/)|🌟🌟🌟🌟| <font color=yellow> `Medium` </font>|`Amazon`,`Google`|