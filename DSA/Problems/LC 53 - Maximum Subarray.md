---
tags: [problem, kadane, dp]
lc: 53
difficulty: Medium
status: todo
link: https://leetcode.com/problems/maximum-subarray/
---
# LC 53 - Maximum Subarray

**Link:** [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) · [[Day 01]]
**Patterns:** [[Kadane's Algorithm]] · **DS:** [[Array]]

## Problem
Largest sum of a non-empty contiguous subarray.

## One-line idea
> At each element, either extend the current subarray or start fresh: `cur = max(x, cur + x)`.

## Brute force
Every (i, j) with a running sum: O(n²).

## Optimal
```cpp
int maxSubArray(vector<int>& nums) {
    int cur = nums[0], best = nums[0];
    for (int i = 1; i < nums.size(); i++) {
        cur = max(nums[i], cur + nums[i]);
        best = max(best, cur);
    }
    return best;
}
```

## Complexity
- Time O(n), Space O(1)

## Traps
- **All negative**, e.g. `[-3,-1,-2]` → the answer is -1. Initialising with 0 would be wrong.
- The subarray must be non-empty.

## Follow-up
Divide and conquer in O(n log n): the best subarray lies in the left half, the right half, or crosses the middle.

## Related
- [[LC 121 - Best Time to Buy and Sell Stock]] (Kadane on the differences)
- Max Product Subarray (LC 152), Max Circular Subarray (LC 918)
