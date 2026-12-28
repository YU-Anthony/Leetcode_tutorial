> References:
> 1. https://programmercarl.com/%E5%9B%9E%E6%BA%AF%E6%80%BB%E7%BB%93.html#%E8%A7%A3%E6%95%B0%E7%8B%AC%E9%97%AE%E9%A2%98

Three steps of recursion
1. Define the recursive function, its inputs, and return value.
2. Identify the termination condition.
3. Define the search logic for one level, for example:
```
for i in range(len(nums)):
    path.append(nums[i])
    backtracking(nums, i + 1)
    path.pop()
```

Template:
```python
def backtracking(parameters):
    if termination_condition:
        store_result()
        return
    for choice in elements_at_this_level:
        process_node(choice)
        backtracking(path, choices) # Recursion
        undo_choice(choice)
```
```
res = []
path = []

def backtrack(unexplored, res, path):
    if is_complete(unexplored):
        res.append(path[:]) # Copy the current path
        return
    for choice in possible_choices(unexplored):
        if is_valid(choice):
            path.append(choice)
            backtrack(next_state(unexplored, choice), res, path)
            path.pop()
```
![](https://code-thinking-1253855093.file.myqcloud.com/pics/20211030124742.png)
# Problems
1. Subsets
- [78. Subsets](https://leetcode.com/problems/subsets/)
- [90. Subsets II](https://leetcode.com/problems/subsets-ii/)
2. Combinations
- [77. Combinations](https://leetcode.com/problems/combinations/)
- [39. Combination Sum](https://leetcode.com/problems/combination-sum/)
- [40. Combination Sum II](https://leetcode.com/problems/combination-sum-ii/)
- [216. Combination Sum III](https://leetcode.com/problems/combination-sum-iii/)
- [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)


# Time and space complexity analysis
## Subsets
- Time complexity: O(2^n), since each element is either selected or omitted.
- Auxiliary space: O(n), because the recursion depth is n and each recursive call uses constant auxiliary space. result and path are shared or passed by reference, not copied at each level. This excludes the space needed to store the returned subsets.
## Permutations
- Time complexity: O(n!) search leaves: the first level has n choices, the next has n-1, and so on, giving n * (n-1) * ... * 1 = n! (excluding the cost of copying each result).
- Space complexity: O(n), for the same reason as the subsets problem.
## Combinations
- Time complexity: O(2^n) search states in the worst case; combinations are a subset selection problem.
- Space complexity: O(n), for the same reason as the subsets problem.
## N-Queens
- Time complexity: O(n!) search states as a standard upper bound when each row uses a distinct column. The search is pruned because queens cannot attack one another.
- Space complexity: O(n), for the same reason as the subsets problem.
## Sudoku solver
- Time complexity: O(9^m), where m is the number of empty cells ('.').
- Space complexity: O(n^2), since the recursion depth is at most n^2.