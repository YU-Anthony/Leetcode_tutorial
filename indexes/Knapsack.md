
# Introduction
![](https://img-blog.csdnimg.cn/20210117171307407.png)
## 0/1 Knapsack
Given n items and a knapsack of capacity w, item i has weight weight[i] and value value[i]. Each item may be selected at most once. Find the selection that maximizes the total value without exceeding capacity.

Knapsack problems are often solved using dynamic programming.
Five steps of dynamic programming:

### 1. Define the DP array and the meaning of its indices

dp[i][j] is the maximum total value obtainable by selecting items from indices [0, i] with a knapsack capacity of j.
### 2. Define the recurrence
There are two possibilities for dp[i][j]:
- Exclude item i: dp[i][j] = dp[i - 1][j].
- Include item i: dp[i][j] = dp[i - 1][j - weight[i]] + value[i].

### 3. Initialize the DP table
1. If capacity j is 0, dp[i][0] = 0 regardless of the selected items (assuming positive weights).
2. When i = 0, only item 0 is available:
    - If j < weight[0], dp[0][j] = 0, because item 0 cannot fit.

    - If j >= weight[0], dp[0][j] = value[0], because item 0 can fit.

### 4. Determine the traversal order
Should we iterate over items or capacities first?
# Problems
## 1. Counting combinations
## 2. True/false problems
[139. Word Break](https://leetcode.com/problems/word-break/)<br>
## 3. Maximization and minimization problems