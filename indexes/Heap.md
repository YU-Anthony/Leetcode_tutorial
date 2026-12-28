> References:<br>
> [Practice Summary — Heap Problems](https://blog.csdn.net/github_36955602/article/details/117666646)
# I. Heap Fundamentals
## 1. Definition
A heap is a special binary tree with two properties:
- It is a complete binary tree.
- Each node's value is either greater than or equal to, or less than or equal to, the values of its children, depending on heap type.
## 2. Heap properties
- Insert an element: O(log n)
- Remove the root: O(log n)
- Retrieve the maximum or minimum (root): O(1)
# 3. Heap types
 Max heap: every node's value is greater than or equal to its children's values.

 Min heap: every node's value is less than or equal to its children's values.
 > Traditionally, Python's heapq interface provides a min heap. To simulate a max heap, negate all values before insertion and negate the root again when retrieving the maximum.

 # II. Heap Applications
 The initial challenge is knowing how to use a min heap. This problem uses Python's `heapq` module.
- `heapq.heapify`: transform a list into a heap in place, with the smallest element at the root.
- `heapq.heappop`: remove the root.
- `heapq.heappush`: insert a new element into the heap.
- `heapq.heapreplace`: replace the root.
 ### Find the top K largest elements
 Approach 1
 ```
1. Create a max heap.
2. Insert all elements into the max heap.
3. Remove the root and append it to result T.
4. Repeat step 3 K times to retrieve the K largest elements.
 ```
 Approach 2
 ```
1. Create a min heap of capacity K.
2. Insert elements into the min heap one by one.
3. When the heap contains K elements, compare the current element with the root:
4. If the current element is smaller than the root, skip it.
5. If it is larger than the root, remove the root and insert the current element.
6. Repeat until all elements have been processed.
 ```
 > [973.K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)<br>
 > [373.Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)

 > [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)

Min heap or bucket sort. To find the K most frequent elements, count frequencies with a hash table, then maintain a min heap of size K.

Also master the bucket sort approach.
> [692.Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/)

Similar to problem 347, but account for lexicographic ordering.

> [451.Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/)

- hashmap to store frequency
- heap to get the most frequent chars ony by one

> [857. Minimum Cost to Hire K Workers](https://leetcode.com/problems/minimum-cost-to-hire-k-workers/)

`hard`

### Kth largest element
> [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

To find the Kth largest element in a stream, maintain a min heap of size K containing the K largest numbers. Skip elements smaller than the root and insert larger ones, evicting the root. The root is the Kth largest.
> [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)

Similar to `703`, pay attention to `quick sort` method

> [378. Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)

Find the Kth smallest element in a matrix using a max heap of size K containing the K smallest values. Replace the root when a smaller element is encountered. The final root is the answer. Be careful when constructing the heap.

> [264. Ugly Number II](https://leetcode.com/problems/ugly-number-ii/)

Find the nth ugly number by generating candidates in ascending order using a min heap and a set to avoid duplicates.

> [313. Super Ugly Number](https://leetcode.com/problems/super-ugly-number/)

Almost identical to the previous problem, except the prime factors differ.

### Find the median
> [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

The median of a stream is a special order-statistics problem. Maintain a min heap for the upper half and a max heap for the lower half. Keep the min heap's size equal to the max heap's size or one larger. The median is either the average of both roots or the min heap's root.

### Heap sort
> [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/)

Medium. Repeatedly smash the two largest stones; a heap efficiently retrieves the largest stones.

> [355.Design Twitter](https://leetcode.com/problems/design-twitter/)

Hard. Use a heap to track the most recent tweets.