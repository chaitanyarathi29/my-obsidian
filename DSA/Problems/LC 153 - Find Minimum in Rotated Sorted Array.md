---
tags: [problem, binary-search]
lc: 153
difficulty: Medium
status: todo
link: https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/
---
# LC 153 - Find Minimum in Rotated Sorted Array

**Link:** [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) · [[Day 04]]
**Patterns:** [[Binary Search]] (modified, `lo < hi`) · **DS:** [[Array]]

## Problem
A rotated sorted array of **distinct** values. Return the minimum in O(log n).

## One-line idea
> Compare `nums[mid]` with `nums[hi]`. If `mid` is bigger, the drop (the minimum) is to the right. Otherwise the minimum is at `mid` or to its left.

## Optimal
```cpp
int findMin(vector<int>& nums) {
    int lo = 0, hi = (int)nums.size() - 1;
    while (lo < hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] > nums[hi]) lo = mid + 1;   // min is strictly right of mid
        else hi = mid;                            // mid could be the min → keep it
    }
    return nums[lo];
}
```

## Why compare with `hi`, not `lo`?
For an unrotated array like `[1,2,3,4,5]`, `nums[mid] > nums[lo]` but the min is on the **left**. Comparing with `lo` can't tell "unrotated" apart from "min on the right". Comparing with `hi` always works.

## Complexity
- Time O(log n), Space O(1)

## Traps
- `hi = mid`, **not** `mid - 1`, because mid itself may be the minimum.
- The loop is `lo < hi`. It ends when `lo == hi`, at the minimum.
- The index of the minimum = **the number of rotations**.

## Related
- [[LC 33 - Search in Rotated Sorted Array]]
- With duplicates (LC 154): when `nums[mid] == nums[hi]`, do `hi--`
