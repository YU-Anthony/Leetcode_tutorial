# Problems
Given the head of a singly linked list, reverse the list and return its new head.

Example 1:
![](https://assets.leetcode.com/uploads/2021/02/19/rev1ex1.jpg)
```bash
Input: head = [1,2,3,4,5]
Output: [5,4,3,2,1]
```

Example 2:
![](https://assets.leetcode.com/uploads/2021/02/19/rev1ex2.jpg)
```bash
Input: head = [1,2]
Output: [2,1]
```

Example 3:
```bash
Input: head = []
Output: []
```

# Answer
A straightforward problem; either recursion or iteration works.
```python3
class Solution:
    def reverseList(self, head: ListNode) -> ListNode:
        # # Solution 1: Iteration
        # prev, curr = None, head

        # while curr:
        #     nxt = curr.next
        #     curr.next = prev
        #     prev = curr
        #     curr = nxt
        # return prev

        # Solution 2: Recursion
        if not head or not head.next:
            return head
        # Obtain the reversed list
        node = self.reverseList(head.next)
        # Reverse the link
        head.next.next = head
        head.next = None

        return node
```