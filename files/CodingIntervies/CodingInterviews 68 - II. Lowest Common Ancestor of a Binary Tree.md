This problem resembles [Lowest Common Ancestor of a Binary Search Tree](https://github.com/YU-Anthony/Leetcode_tutorial/blob/main/files/problems1_500/235.%20Lowest%20Common%20Ancestor%20of%20a%20Binary%20Search%20Tree.md) 
but is a little harder.

# Question
Given a binary tree, find the lowest common ancestor of two specified nodes.

The lowest common ancestor of p and q in a rooted tree T is their deepest shared ancestor. A node may be its own ancestor.

For example, consider the binary tree root = [3,5,1,6,2,0,8,null,null,7,4].

![](https://assets.leetcode-cn.com/aliyun-lc-upload/uploads/2018/12/15/binarytree.png)

Example 1:
```bash
Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
Output: 3
Explanation: Node 3 is the lowest common ancestor of nodes 5 and 1.
```
Example 2:
```bash
Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 4
Output: 5
Explanation: Node 5 is the lowest common ancestor of nodes 5 and 4 because a node can be its own ancestor.
```
# Answer
Consider the following cases:
1. If root is None, return root (None).
2. If root equals either p or q, return root.
3. Otherwise:
    - If the left subtree returns nothing, return lowestCommonAncestor(root.right, p, q).
    - If the right subtree returns nothing, return lowestCommonAncestor(root.left, p, q).
    - If both subtrees return a result, return root.
  
```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None

class Solution:
    def lowestCommonAncestor(self, root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
        if not root or root==p or root==q:
            return root

        left = self.lowestCommonAncestor(root.left,p,q)
        right = self.lowestCommonAncestor(root.right,p,q)

        return root if left and right else left or right
```
