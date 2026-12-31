---
tags: [problem, sliding-window, arrays]
lc: 209
difficulty: Medium
status: todo
link: https://leetcode.com/problems/minimum-size-subarray-sum/
---
# LC 209 - Minimum Size Subarray Sum

**Link:** [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (shortest) · **DS:** [[Array]]

## Problem
All numbers are **positive**. Return the minimal length of a subarray with sum **≥ target**, or 0 if there's none.

## One-line idea
> Expand `j`. While `sum >= target`, record the length and shrink `i` to look for a shorter window.

## Brute force
Every start with a running sum: O(n²).

## Optimal
```cpp
int minSubArrayLen(int target, vector<int>& nums) {
    int i = 0, sum = 0, best = INT_MAX;
    for (int j = 0; j < nums.size(); j++) {
        sum += nums[j];
        while (sum >= target) {              // window valid
            best = min(best, j - i + 1);     // record INSIDE (shortest)
            sum -= nums[i++];                // try a smaller window
        }
    }
    return best == INT_MAX ? 0 : best;
}
```

## Why the window works here
All values are positive, so a longer window always has a bigger sum. Once `[i, j]` reaches the target, extending `j` further from the same `i` can only make it longer, so it's safe to move `i` forward.

## Complexity
- Time O(n), since each element enters and leaves once. Space O(1).

## Traps
- If no window ever reaches the target, return **0**, not `INT_MAX`.
- Compare this with the *longest* template: here the update goes **inside** the `while`.

## Follow-up: O(n log n)
Prefix sums are increasing (positive values), so for each `i`, binary-search the smallest `j` with `pre[j] - pre[i] >= target`, using `lower_bound(pre + target)`. See [[Binary Search]].

## Related
- [[LC 76 - Minimum Window Substring]] (same shortest template, with char counts)
- [[LC 560 - Subarray Sum Equals K]] (the positive-numbers window variant)
