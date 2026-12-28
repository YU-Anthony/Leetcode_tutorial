# Difference Array (Range Updates & Interval Coverage)

> **Core idea:** Mark where a range update starts and where it stops. A single prefix-sum pass reconstructs the final values.

## 1. Key Properties

- A difference array stores changes between adjacent elements: `diff[0] = nums[0]`, `diff[i] = nums[i] - nums[i - 1]`.
- For an **inclusive** range `[L, R]`, add `val` with just two updates:
  - `diff[L] += val`
  - `diff[R + 1] -= val`
- Reconstruct the array with a prefix sum: `nums[i] = sum(diff[:i + 1])`.
- Handles overlapping intervals naturally: contributions add up.
- **Complexity:** `O(1)` per range update and `O(n)` to materialize all values, or `O(n + m)` for `m` updates.
- Best for **offline/batch updates**. A plain difference array does *not* support efficient arbitrary queries interleaved with updates.

### Difference array vs. prefix sum

| Array / variable | Meaning |
| --- | --- |
| `diff[i]` | Net change at position `i` compared with the previous position |
| `active = sum(diff[:i + 1])` | Actual number of intervals covering position `i` |
| `active > 0` | Whether position `i` is covered |

For example, if two intervals cover `[1, 4]` and `[3, 6]`, the difference array and its prefix sums are:

```text
index:     0  1  2  3  4  5  6  7
diff:      0 +1  0 +1  0 -1  0 -1
coverage:  0  1  1  2  2  1  1  0
```

Even when a problem only asks whether a position is covered, use integer counts rather than boolean flags to track overlapping intervals. At index 5, one interval ends, but the other remains active.

## 2. When to Use It

**Recognition signals**
- Many operations of the form “add/subtract `x` to every element in `[L, R]`.”
- Many intervals contribute to a **coverage count**, passenger count, capacity, population, or cumulative load.
- The result is needed **after all updates**, not after every individual update.
- A brute-force solution contains nested loops that visit every index inside every updated interval.

**Choose a different technique when**
- You mainly need static range-sum queries: **prefix sums**.
- You need online point/range updates *and* intermediate queries: consider a **Fenwick tree** or **segment tree**, depending on operations.
- Coordinates are very large or sparse: use **events + sorting (sweep line)** or coordinate compression instead of allocating a huge array.
- You need the fewest number of added intervals: difference arrays describe **existing coverage**; an additional strategy such as **greedy** may be needed to optimize new placements.

## 3. Python Template

### A. Zero-initialized array, inclusive intervals

```python
def range_additions(n: int, updates: list[tuple[int, int, int]]) -> list[int]:
    diff = [0] * (n + 1)  # sentinel handles R == n - 1

    for left, right, delta in updates:
        diff[left] += delta
        diff[right + 1] -= delta

    result = [0] * n
    running = 0
    for i in range(n):
        running += diff[i]
        result[i] = running

    return result
```

Example:

```python
updates = [(1, 4, 2), (2, 5, 3), (3, 6, 1)]
assert range_additions(7, updates) == [0, 2, 5, 6, 6, 4, 1]
```

### B. Starting from an existing array

Initialize the difference array with adjacent differences *before* applying updates:

```python
def update_existing(nums: list[int], updates: list[tuple[int, int, int]]) -> list[int]:
    n = len(nums)
    diff = [0] * (n + 1)

    if n:
        diff[0] = nums[0]
    for i in range(1, n):
        diff[i] = nums[i] - nums[i - 1]

    for left, right, delta in updates:
        diff[left] += delta
        diff[right + 1] -= delta

    running = 0
    result = []
    for i in range(n):
        running += diff[i]
        result.append(running)
    return result
```

### C. Half-open intervals `[L, R)`

For an end-exclusive range (e.g., a passenger leaves *at* stop `R`):

```python
diff[L] += delta
diff[R] -= delta
```

**Do not confuse** `[L, R]` with `[L, R)`.

## 4. Common Patterns

| Pattern | Range update | What to inspect after prefix sum |
| --- | --- | --- |
| Range addition | `+delta` on `[L, R]` | Final array values |
| Coverage counting | `+1` on each covered interval | `coverage[i] > 0`, overlap counts |
| Capacity / car pooling | `+passengers` at pickup, `-passengers` at drop-off | Max concurrent load vs. capacity |
| Peak population | `+1` at birth, `-1` at death (exclusive) | Earliest year with maximum population |
| Binary search on number of operations | Apply first `k` updates in `O(n+k)` | Whether `k` operations suffice |

## 5. Worked Example: [3964. Minimum Lights to Illuminate a Road](https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/)

Existing bulb at index `i` with radius `v > 0` covers the **inclusive** interval
`[max(0, i-v), min(n-1, i+v)]`. A new bulb has radius `1`.

**Goal:** Minimize the number of new bulbs needed to cover every position.

1. Use a difference array to compute coverage from existing bulbs.
2. Scan positions from left to right.
3. When the first uncovered position `i` appears, place a new bulb at `min(i+1, n-1)`, the rightmost valid position that still covers `i`. It also covers the next one or two positions, so skip those positions.

```python
def min_additional_bulbs(lights: list[int]) -> int:
    n = len(lights)
    diff = [0] * (n + 1)

    for i, radius in enumerate(lights):
        if radius > 0:
            left = max(0, i - radius)
            right = min(n - 1, i + radius)
            diff[left] += 1
            diff[right + 1] -= 1

    covered = [False] * n
    active = 0
    for i in range(n):
        active += diff[i]
        covered[i] = active > 0

    bulbs = 0
    i = 0
    while i < n:
        if covered[i]:
            i += 1
        else:
            # Place at min(i+1, n-1); its range covers i, i+1, i+2
            # (clamped at the road boundary).
            bulbs += 1
            i += 3

    return bulbs


assert min_additional_bulbs([0, 1, 0, 0, 0, 0, 0, 1, 0, 0]) == 2
assert min_additional_bulbs([0] * 7) == 3
assert min_additional_bulbs([2, 0, 0]) == 0
```

**Why greedy works:** Let `i` be the leftmost uncovered position. Every feasible solution must add a bulb covering `i`. Choosing the rightmost possible center `min(i+1, n-1)` cannot lose any necessary coverage to the left (those positions are already covered), and maximizes coverage to the right. Repeat on the next uncovered position.

**Complexity:** `O(n)` time and `O(n)` space. Note: the number of uncovered positions divided by three is **not** necessarily the answer, since uncovered positions may be separated.

### Single-scan optimization

The bulbs' original coverage count is only needed to check whether a position is already visible. Instead of storing a full `covered` array, combine the prefix sum and greedy scan:

```python
class Solution:
    def minLights(self, lights: list[int]) -> int:
        n = len(lights)
        diff = [0] * (n + 1)

        for i, v in enumerate(lights):
            if v == 0:
                continue

            left = max(0, i - v)
            right = min(n - 1, i + v)
            diff[left] += 1
            diff[right + 1] -= 1

        curr, num = 0, 0
        curr_until = -1

        for i in range(n):
            curr += diff[i]
            if curr == 0 and i > curr_until:
                num += 1
                curr_until = min(n - 1, i + 2)

        return num
```

- `lights[i] > 0`: a working bulb exists at position `i`.
- `curr > 0`: position `i` is visible from at least one existing bulb.
- `i <= curr_until`: position `i` is covered by a previously added bulb.
- Install another bulb only when **both sources of coverage are absent**.
- Do not skip indices in this single scan: every `diff[i]` must be added to the prefix sum, even when the position is already covered.

Time remains `O(n)`; auxiliary space remains `O(n)` for `diff`, but the separate coverage array is eliminated.

## 6. Classic LeetCode Problems and Practice Roadmap

### Stage 1 — Fundamentals

| Problem | Difficulty | Key idea |
| --- | --- | --- |
| [370. Range Addition](https://leetcode.com/problems/range-addition/) | Medium | Canonical range-update template (may require Premium access) |
| [1893. Check if All the Integers in a Range Are Covered](https://leetcode.com/problems/check-if-all-the-integers-in-a-range-are-covered/) | Easy | Check whether every required position has positive coverage |
| [1854. Maximum Population Year](https://leetcode.com/problems/maximum-population-year/) | Easy | Count overlapping intervals with exclusive end dates |

### Stage 2 — Classic applications

| Problem | Difficulty | Key idea |
| --- | --- | --- |
| [1109. Corporate Flight Bookings](https://leetcode.com/problems/corporate-flight-bookings/) | Medium | Apply inclusive range increments and reconstruct totals |
| [1094. Car Pooling](https://leetcode.com/problems/car-pooling/) | Medium | Model pickup/drop-off events with half-open intervals; check capacity |
| [2381. Shifting Letters II](https://leetcode.com/problems/shifting-letters-ii/) | Medium | Accumulate forward/backward shifts on string ranges |

### Stage 3 — Combined algorithm patterns

| Problem | Difficulty | Key idea |
| --- | --- | --- |
| [3355. Zero Array Transformation I](https://leetcode.com/problems/zero-array-transformation-i/) | Medium | Difference array + feasibility check |
| [3356. Zero Array Transformation II](https://leetcode.com/problems/zero-array-transformation-ii/) | Medium | Difference array + binary search on a monotonic answer |
| [3964. Minimum Lights to Illuminate a Road](https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/) | Medium | Difference array + greedy placement |

**Recommended starting point:** 370 and 1109 are direct range-addition exercises. If 370 is unavailable, start with 1893 and then 1109.

## 7. Pitfalls / Interview Checklist

- [ ] Confirm whether interval endpoints are **inclusive** or **exclusive**.
- [ ] Allocate `n + 1` entries if using `diff[R + 1]`.
- [ ] Clamp ranges when intervals may extend beyond array bounds.
- [ ] If the initial array is nonzero, initialize its differences first.
- [ ] Apply **all updates before taking prefix sums** in the offline version.
- [ ] Overlap count `> 0` means covered; a count of `0` means uncovered.
- [ ] Skip inactive sources (such as a bulb with radius zero) before marking intervals.
- [ ] When merging prefix sums with greedy, process every index; compare the current index, not the array length, with the previous greedy coverage boundary.
- [ ] A difference array is not itself a strategy for choosing optimal new intervals.

**One-line takeaway:** *Many range additions + one final scan → difference array. For minimum new interval placements, combine coverage with greedy when justified.*
