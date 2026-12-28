> References:
> 1. [Code Notes — Linked List Summary](https://github.com/youngyangyang04/leetcode-master/blob/master/problems/%E9%93%BE%E8%A1%A8%E6%80%BB%E7%BB%93%E7%AF%87.md)
> 2. [LeetCode Practice Summary — Linked Lists](https://leetcode.cn/circle/article/YGr54o/)

# 1. Fundamentals
- Types of linked lists: singly linked, doubly linked, and circular.
- Storage: nodes are distributed in memory and connected by pointers.
- Basic operations: insert, delete, update, and search.

# 2. Classic problems
## 2.1 Basic linked list operations
### Design a linked list
> [707. Design Linked List](https://leetcode.com/problems/design-linked-list/)

A classic problem covering the fundamental linked list operations:
- Retrieve the value of the node at index.
- Insert a node at the head.
- Insert a node at the tail.
- Insert a node at an arbitrary position.
- Delete a node at an arbitrary position.
### Remove duplicates
>[82. Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/)<br>
>[83. Remove Duplicates from Sorted List](https://leetcode.com/problems/remove-duplicates-from-sorted-list/)

Master both iterative and recursive approaches.

### Reverse a linked list
> [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)<br>
> [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/)

Reversing a linked list is frequently tested. Master both iterative and recursive approaches.

### Intersection of linked lists
> [160. Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/)

First advance the head of the longer list until both remaining lengths are equal. Then advance both pointers together; if the lists intersect, both reach the same node simultaneously.

### Merge multiple linked lists
> [21. Merged Two Sorted List](https://leetcode.com/problems/merge-two-sorted-lists/) <br>
> [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)

Problem 21 uses standard iteration or recursion. Problem 23 is Hard, but the idea is simple: merge lists in pairs until only one remains.

### Partition a linked list
> [86. Partition List](https://leetcode.com/problems/partition-list/)

Instead of merging lists, partition the original list into two lists: one containing elements less than x, and the other elements greater than or equal to x. Then concatenate them. Remember to use dummy head nodes.

### Find the middle + reverse + merge a linked list
> [143.Reorder List](https://leetcode.cn/problems/reorder-list/)

A must-practice problem covering several classic linked list techniques.

## 2.2 Advanced problems
### Doubly linked lists
> [146. LRU Cache](https://leetcode.cn/problems/lru-cache/)

Doubly linked lists support traversal in both directions. This classic design problem combines a hash table with a doubly linked list.

### Linked list cycles
> [141. Linked Cycle List](https://leetcode.com/problems/linked-list-cycle/)

Fast and slow pointers: if a cycle exists, the pointers eventually meet. Otherwise, fast reaches the end first.

> [142. Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)

Fast and slow pointers: first use the method from problem 141 to detect a cycle. Once they meet, reset fast to the head and advance both pointers one step at a time. Their meeting point is the cycle entrance.
### Linked list + two pointers
>[876.Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)

A classic fast-and-slow pointer problem: fast advances one more step per iteration than slow.

> [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

Advance fast by n steps, then move fast and slow together. When fast reaches the end, remove the corresponding slow node (using its predecessor as necessary).
> [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/)

Fast advances two steps while slow advances one. Find the middle, reverse the second half, and compare the two halves.

### Sort a linked list
> [147. Insertion Sort List](https://leetcode.com/problems/insertion-sort-list/)

Insertion sort: identify the node to reorder, then scan from the head to find its insertion position.

## 2.3 Other classic problems
- [138. Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/): simulate copying a linked list using a hash table.
- [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/): traverse both lists from left to right and simulate addition.


