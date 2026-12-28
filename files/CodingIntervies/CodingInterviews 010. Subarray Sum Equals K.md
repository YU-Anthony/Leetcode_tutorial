# Problems
Given an integer array and an integer k, find the number of contiguous subarrays whose sum equals k.

Example 1
```bash
Input: nums = [1,1,1], k = 2
Output: 2
Explanation: The two occurrences of [1,1] represent different subarrays.
```

Example 2
```bash
Input: nums = [1,2,3], k = 3
Output: 2
```

Hints:
- 1 <= nums.length <= 2 * 104
- -1000 <= nums[i] <= 1000
- -107 <= k <= 107

# Answer
The keyword contiguous subarray initially suggested a sliding window solution, so I wrote the following:
```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        left, res = 0, 0
        total = 0
        for right, val in enumerate(nums):
            total += val
            while left <= right and total > k:
                total -= nums[left]
                left += 1
            if left <= right and total == k:
                res += 1
        return res
```
This solution works for both examples, but overlooks negative values in the input. The usual sum-based sliding window relies on nonnegative numbers.

Moving the right pointer generally adds a value and moving the left pointer removes one. With negative numbers, **adding an element may decrease the sum, and removing an element may increase it**, so a standard sliding window is unsuitable.

Correct approach:

Warning: this part takes some thought.

We need to count contiguous subarrays with sum k. Consider prefix sums:
In Example 1, the inclusive subarray [i+1,i+2] has sum prefix_arr[i+2]-prefix_arr[i]. Counting subarrays of sum k means counting pairs with prefix_arr[j]-prefix_arr[i] == k, equivalently prefix_arr[i] == prefix_arr[j]-k, for any j after i.
```bash
              i i+1 i+2
origin_arr    1  1  1
prefix_arr    1  2  3
```
Equivalently, if minuend - subtrahend = k, count the prior subtrahends equal to minuend - k.

Here, the minuend is the current running prefix sum pre_sum, and the subtrahends are the historical prefix sums equal to pre_sum-k.
```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        ret, pre_sum = 0, 0
        pre_dict = {0:1}
        for i in nums:
            pre_sum += i
            ret += pre_dict.get(pre_sum-k,0)
            pre_dict[pre_sum] = pre_dict.get(pre_sum,0)+1
        return ret
```
```
nums = [1, 1, 2, 1, 5]
k = 2
pre_sum     ret     pre_dict
    1       0       {0:1, 1:1}
    2       1       {0:1, 1:1, 2:1}
    4       2       {0:1, 1:1, 2:1, 4:1}
    5       2       {0:1, 1:1, 2:1, 4:1, 5:1}
    10      2       {0:1, 1:1, 2:1, 4:1, 5:1, 10:1}
```
