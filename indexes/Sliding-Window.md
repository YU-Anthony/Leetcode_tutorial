> Template adapted from Qingfeng Python. 

Two-pointer techniques typically fall into three categories:
- Opposite-end pointers: range search, such as binary search.
- Sliding window: both pointers move in the same direction, adjusting window boundaries based on a condition to compute range properties.
- Fast and slow pointers: often used in linked lists, for example to detect cycles.

Sliding window problems often contain keywords like contiguous subarray or substring, along with maximum or minimum constraints.
Follow these steps:
1. Initialize the window's left boundary to 0; the right boundary may start at 0 or be determined by a fixed window size.
2. Initialize the result ret to a suitable minimum or maximum.
3. Adjust the window size according to the problem's conditions:
- Maximum contiguous window: extend the right boundary, shrinking the left boundary when the condition is violated.
- Minimum contiguous window: shrink the left boundary while the condition holds, then extend the right boundary.
4. Compare and update ret during the process.
5. Return ret.

Template:
```
 Initialize the left boundary l = 0
 Initialize the return value ret to the minimum or maximum value
 for r in iterable:  # right boundary
    Update the window state
    while adjustment is required by the problem:
        Compare and update ret (when shrinking)
        Expand or shrink the window
    Compare and update ret (when expanding)
 return ret
```

Classic problems:
| Problems                                                                                                     | Answer                                                                                                                                                                    | Level|Comment|
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---- | ---- |
| [Coding Interviews II 008. Minimum Size Subarray Sum](https://leetcode.cn/problems/2VG8Kg/) | [Link](https://github.com/YU-Anthony/Leetcode_tutorial/blob/main/files/CodingIntervies/CodingInterviews%20008.%20Minimum%20Size%20Subarray%20Sum.md) | <font color=yellow> `Medium` </font>||
|[3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)|[Link](https://github.com/YU-Anthony/Leetcode_tutorial/blob/main/files/problems1_500/3.%20Longest%20Substring%20Without%20Repeating%20Characters.md)| <font color=yellow> `Medium` </font>|`ByteDance`,`Amazon`,`Microsoft`,`Facebook`,`BloomBerg`,`Google`,`Apple`,`Uber`|
|[159. Longest Substring with At Most Two Distinct Characters](https://leetcode.cn/problems/longest-substring-with-at-most-two-distinct-characters/)|[Link](https://github.com/YU-Anthony/Leetcode_tutorial/blob/main/files/problems1_500/159.%20Longest%20Substring%20with%20At%20Most%20Two%20Distinct%20Characters.md)| <font color=yellow> `Medium` </font>|`Amazon`,`Microsoft`|
|[340. Longest Substring with At Most K Distinct Characters](https://leetcode.cn/problems/longest-substring-with-at-most-k-distinct-characters/)|[Link](https://github.com/YU-Anthony/Leetcode_tutorial/blob/main/files/problems1_500/340.%20Longest%20Substring%20with%20At%20Most%20K%20Distinct%20Characters.md)| <font color=yellow> `Medium` </font>|`Amazon`,`Google`|
|[424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)|[Link](https://github.com/YU-Anthony/Leetcode_tutorial/blob/main/files/problems1_500/424.%20Longest%20Repeating%20Character%20Replacement.md)| <font color=yellow> `Medium` </font>|`Amazon`,`Google`,`ByteDance`,`Uber`|


## How to explain sliding window in an interview
calculate the sum of a contiguous subarray, we can utilize the sum of the previous subarray. For this, consider each subarray as a Sliding Window of size ‘k.’ To calculate the sum of the next subarray, we need to slide the window ahead by one element. So to slide the window forward and calculate the sum of the new position of the sliding window, we need to do two things:

- Subtract the element going out of the sliding window, i.e., subtract the first element of the window.
- Add the new element getting included in the sliding window, i.e., the element coming right after the end of the window.