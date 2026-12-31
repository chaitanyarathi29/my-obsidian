---
tags: [problem, binary-search]
lc: 4
difficulty: Hard
status: todo
link: https://leetcode.com/problems/median-of-two-sorted-arrays/
---
# LC 4 - Median of Two Sorted Arrays

**Link:** [Median of Two Sorted Arrays](https://leetcode.com/problems/median-of-two-sorted-arrays/) · [[Day 04]]
**Patterns:** [[Binary Search]] (on a partition) · **DS:** [[Array]]

## Problem
Two sorted arrays `a` (size m) and `b` (size n). Return the median of the combined array in **O(log(m+n))**.

## One-line idea
> Split both arrays into a left part and a right part so that the left holds half of all the elements and every left element ≤ every right element. Binary search **how many elements to take from the smaller array**.

## Brute force
Merge them like in merge sort and pick the middle: O(m+n) time. (With two pointers you can stop at the middle and use O(1) space.)

## The partition idea
Take `i` elements from `a` and `j = half - i` from `b`, where `half = (m + n + 1) / 2`.
```
a:  a[0..i-1]  |  a[i..]        aL = a[i-1], aR = a[i]
b:  b[0..j-1]  |  b[j..]        bL = b[j-1], bR = b[j]
```
The partition is valid when **`aL <= bR` and `bL <= aR`**.
- `aL > bR` → you took too many from `a` → move left (`hi = i - 1`)
- `bL > aR` → you took too few from `a` → move right (`lo = i + 1`)

## Optimal
```cpp
double findMedianSortedArrays(vector<int>& a, vector<int>& b) {
    if (a.size() > b.size()) return findMedianSortedArrays(b, a);   // search the smaller
    int m = a.size(), n = b.size();
    int half = (m + n + 1) / 2;
    int lo = 0, hi = m;
    while (lo <= hi) {
        int i = lo + (hi - lo) / 2;          // taken from a
        int j = half - i;                    // taken from b
        int aL = (i == 0) ? INT_MIN : a[i - 1];
        int aR = (i == m) ? INT_MAX : a[i];
        int bL = (j == 0) ? INT_MIN : b[j - 1];
        int bR = (j == n) ? INT_MAX : b[j];
        if (aL <= bR && bL <= aR) {          // valid partition
            if ((m + n) % 2 == 1) return max(aL, bL);
            return (max(aL, bL) + (double)min(aR, bR)) / 2.0;
        }
        if (aL > bR) hi = i - 1;             // too many from a
        else lo = i + 1;                     // too few from a
    }
    return 0.0;
}
```

## Complexity
- Time O(log(min(m, n))), Space O(1)

## Traps
- Binary search the **smaller** array, so `j = half - i` stays within `[0, n]`.
- **Sentinels:** with an empty side, use `INT_MIN` / `INT_MAX` so the comparisons still work.
- `half = (m + n + 1) / 2` puts the extra element on the left for odd totals, so the median is `max(aL, bL)`.
- Cast to `double` before averaging, which also avoids `int` overflow when adding.
- `hi = m` (not `m - 1`), because taking all of `a` is a valid choice.

## Related
- The merge step ([[LC 88 - Merge Sorted Array]]) gives the O(m+n) solution
- Kth Element of Two Sorted Arrays (GFG): the same partition idea with `half = k`
