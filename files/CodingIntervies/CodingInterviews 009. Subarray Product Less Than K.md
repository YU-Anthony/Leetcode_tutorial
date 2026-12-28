# Problems
Given an array of positive integers nums and integer k, count contiguous subarrays whose product is less than k.

Example 1
```
Input: nums = [10,5,2,6], k = 100
Output: 8
Explanation: The eight subarrays are [10], [5], [2], [6], [10,5], [5,2], [2,6], [5,2,6].
Note that [10,5,2] does not have a product strictly less than 100.
```

Example 2
```
Input: nums = [1,2,3], k = 0
Output: 0
```

# Answer
A sliding window still works, but we count subarrays rather than finding the shortest or longest one. Accumulate the number of qualifying subarrays in the window.
Whenever the right boundary advances, the number of new qualifying subarrays ending there equals the current window length.
```python
class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], k: int) -> int:
        left, ret =0, 0
        total = 1

        for right, val in enumerate(nums):
            total *= val
            while left <= right and total >= k:
                total /= nums[left]
                left += 1
            if left <= right:
                ret += right-left+1
        return ret
```

TC: O(n), where n is the length of nums. Both pointers advance at most n times.
SC: O(1)