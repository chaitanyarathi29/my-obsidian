---
tags: [problem, binary-search]
lc: 704
difficulty: Easy
status: todo
link: https://leetcode.com/problems/binary-search/
---
# LC 704 - Binary Search

**Link:** [Binary Search](https://leetcode.com/problems/binary-search/) · [[Day 04]]
**Patterns:** [[Binary Search]] · **DS:** [[Array]]

## Problem
Sorted array of distinct integers. Return the index of `target`, or -1 if it's missing. Must be O(log n).

## One-line idea
> Compare with the middle. If it's too small, search the right half; if too big, the left half.

## Optimal
```cpp
int search(vector<int>& nums, int target) {
    int lo = 0, hi = (int)nums.size() - 1;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) lo = mid + 1;
        else hi = mid - 1;
    }
    return -1;
}
```

## Complexity
- Time O(log n), Space O(1)

## Traps
- Use `lo <= hi` (not `<`) in this closed-interval template, or a one-element range never gets checked.
- `mid = lo + (hi - lo) / 2` to avoid overflow.
- Always `mid ± 1`. Setting `lo = mid` here can loop forever.

## Related
- [[LC 34 - Find First and Last Position of Element in Sorted Array]] (boundary version)
- STL: `binary_search(v.begin(), v.end(), x)`
