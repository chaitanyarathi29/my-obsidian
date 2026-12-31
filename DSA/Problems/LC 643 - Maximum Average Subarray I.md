---
tags: [problem, sliding-window, arrays]
lc: 643
difficulty: Easy
status: todo
link: https://leetcode.com/problems/maximum-average-subarray-i/
---
# LC 643 - Maximum Average Subarray I

**Link:** [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) · [[Day 03]]
**Patterns:** [[Sliding Window]] (fixed size) · **DS:** [[Array]]

## Problem
Find the contiguous subarray of length exactly `k` with the maximum average, and return that average.

## One-line idea
> Max average = max **sum** ÷ k. Slide a window of size k: add the new element and subtract the one leaving.

## Brute force
Recompute the sum of every window: O(n·k).

## Optimal
```cpp
double findMaxAverage(vector<int>& nums, int k) {
    int sum = 0;
    for (int i = 0; i < k; i++) sum += nums[i];     // first window
    int best = sum;
    for (int j = k; j < nums.size(); j++) {
        sum += nums[j] - nums[j - k];               // in: nums[j], out: nums[j-k]
        best = max(best, sum);
    }
    return (double)best / k;
}
```

## Complexity
- Time O(n), Space O(1)

## Traps
- Compare **sums**, not averages, and divide only once at the end. That avoids floating-point issues and saves work.
- Cast before dividing: `best / k` with two ints does integer division.
- Start `best` from the first window's sum, **not 0**, because all the values might be negative.

## Related
- [[LC 567 - Permutation in String]] (also a fixed window)
- Prefix sums give the same thing: `pre[j+1] - pre[j+1-k]` ([[Prefix Sum]])
