# Question
Given an array of n positive integers and a positive integer target.

Find the minimum length of a contiguous subarray whose sum is at least target, and return 0 if none exists.

Example 1:
```
Input: target = 7, nums = [2,3,1,2,4,3]
Output: 2
Explanation: [4,3] is the shortest qualifying subarray.
```

Example 2:
```
Input: target = 4, nums = [1,4,4]
Output: 1
```

Example 3:
```
Input: target = 11, nums = [1,1,1,1,1,1,1,1]
Output: 0
```

Answer:
Solution 1: Prefix sum + binary search
At first, we need to create the prefix sum `res`. For each index in `nums`, we need to find the least index `bound` to make `res[bound]-res[i] >= target`. So the range of 
the shorest continus subarray is `bound-i+1`.
```python
res=[0]
for i in nums:
    res.append(i+res[-1])
ans=inf
for i in range(len(nums)):
    l,r=i,len(nums)
    while l<r:
        mid=
        if res[mid+1]-res[i]>=target:
            r=mid
            ans=min(ans,mid-i+1)
        else:
            l=mid+1
return 0 if ans==inf else ans
```

Solution 2: Sliding window
Actuallt this is also `double pointers` solution. We set a variable to record the sum of subarrays. If the current sum >= target, we shrink the subarray by increasing its left bound until the sum less than target.
In the last step, we could get the least length of subarrays based on the current index.

```python
class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
        left=total=0
        ret=inf
        for right in range(len(nums)):
            total+=nums[right]
            while total>=target:
                ret=min(ret,right-left+1)
                total-=nums[left]
                left+=1
        return 0 if ret==inf else ret
```
