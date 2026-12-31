---
tags: [problem, binary-search]
lc: 33
difficulty: Medium
status: todo
link: https://leetcode.com/problems/search-in-rotated-sorted-array/
---
# LC 33 - Search in Rotated Sorted Array

**Link:** [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) · [[Day 04]]
**Patterns:** [[Binary Search]] (modified) · **DS:** [[Array]]

## Problem
A sorted array of **distinct** values was rotated at some unknown pivot (e.g. `[4,5,6,7,0,1,2]`). Find `target`'s index, or -1. Must be O(log n).

## One-line idea
> At any `mid`, **one half is always sorted**. Work out which one, check whether the target lies in that sorted range, and throw away the other half.

## Optimal
```cpp
int search(vector<int>& nums, int target) {
    int lo = 0, hi = (int)nums.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[lo] <= nums[mid]) {                         // left half [lo, mid] sorted
            if (nums[lo] <= target && target < nums[mid]) hi = mid - 1;
            else lo = mid + 1;
        } else {                                             // right half [mid, hi] sorted
            if (nums[mid] < target && target <= nums[hi]) lo = mid + 1;
            else hi = mid - 1;
        }
    }
    return -1;
}
```

## Complexity
- Time O(log n), Space O(1)

## Traps
- Use `nums[lo] <= nums[mid]` (with `<=`). When `lo == mid`, the left "half" is a single element and counts as sorted.
- Range checks: `nums[lo] <= target < nums[mid]` and `nums[mid] < target <= nums[hi]`. Get the strict and non-strict sides right.
- Alternative: find the pivot with [[LC 153 - Find Minimum in Rotated Sorted Array]], then do a normal binary search on the correct side.

## Follow-up: duplicates (LC 81)
When `nums[lo] == nums[mid] == nums[hi]`, you can't tell which half is sorted, so do `lo++, hi--`. The worst case becomes O(n).

## Related
- [[LC 153 - Find Minimum in Rotated Sorted Array]]
