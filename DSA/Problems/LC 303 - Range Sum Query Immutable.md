---
tags: [problem, prefix-sum]
lc: 303
difficulty: Easy
status: todo
link: https://leetcode.com/problems/range-sum-query-immutable/
---
# LC 303 - Range Sum Query Immutable

**Link:** [Range Sum Query — Immutable](https://leetcode.com/problems/range-sum-query-immutable/) · [[Day 01]]
**Patterns:** [[Prefix Sum]] · **DS:** [[Array]]

## Problem
Answer many `sumRange(l, r)` queries (inclusive) on an array that never changes.

## One-line idea
> Precompute `pre` of size n+1. Then `sum(l..r) = pre[r+1] - pre[l]`.

## Optimal
```cpp
class NumArray {
    vector<int> pre;
public:
    NumArray(vector<int>& nums) : pre(nums.size() + 1, 0) {
        for (int i = 0; i < nums.size(); i++)
            pre[i + 1] = pre[i] + nums[i];
    }
    int sumRange(int left, int right) {
        return pre[right + 1] - pre[left];
    }
};
```

## Complexity
- Build O(n), each query O(1), Space O(n)

## Traps
- Off-by-one errors: the leading 0 and `r+1` handle `l = 0` cleanly.
- If the array can change (LC 307) → Fenwick tree / segment tree.

## Related
- [[LC 560 - Subarray Sum Equals K]] · [[LC 238 - Product of Array Except Self]]
- 2D version (LC 304)
