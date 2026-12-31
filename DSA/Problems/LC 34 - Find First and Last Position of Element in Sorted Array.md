---
tags: [problem, binary-search]
lc: 34
difficulty: Medium
status: todo
link: https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/
---
# LC 34 - Find First and Last Position of Element in Sorted Array

**Link:** [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) · [[Day 04]]
**Patterns:** [[Binary Search]] (lower / upper bound) · **DS:** [[Array]]

## Problem
Sorted array, possibly with duplicates. Return `[first, last]` index of `target`, or `[-1, -1]`. Must be O(log n).

## One-line idea
> Run binary search twice. On a match, **don't stop**: record it and keep searching left (for the first) or right (for the last).

## Brute force
Find any match, then scan outwards. That's O(n) in the worst case (all elements equal).

## Optimal: two boundary searches
```cpp
vector<int> searchRange(vector<int>& nums, int target) {
    auto find = [&](bool first) {
        int lo = 0, hi = (int)nums.size() - 1, ans = -1;
        while (lo <= hi) {
            int mid = lo + (hi - lo) / 2;
            if (nums[mid] == target) {
                ans = mid;                       // record, keep going
                if (first) hi = mid - 1;         // look further left
                else lo = mid + 1;               // look further right
            }
            else if (nums[mid] < target) lo = mid + 1;
            else hi = mid - 1;
        }
        return ans;
    };
    return {find(true), find(false)};
}
```

## STL version
```cpp
vector<int> searchRange(vector<int>& nums, int target) {
    int l = lower_bound(nums.begin(), nums.end(), target) - nums.begin();
    if (l == nums.size() || nums[l] != target) return {-1, -1};
    int r = upper_bound(nums.begin(), nums.end(), target) - nums.begin() - 1;
    return {l, r};
}
```

## Complexity
- Time O(log n), Space O(1)

## Traps
- With `lower_bound`, check `l == size` **before** reading `nums[l]`.
- Count of target = `last - first + 1` (or `upper - lower`).

## Related
- [[LC 704 - Binary Search]]
- Search Insert Position (LC 35) = `lower_bound`
