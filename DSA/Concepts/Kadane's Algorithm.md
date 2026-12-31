---
tags: [concept]
---
# Kadane's Algorithm

Back to [[00 Home]] · Related: [[Greedy]], [[Prefix Sum]]

## Core idea
For each index, the best subarray **ending here** either extends the previous one or starts fresh:

`cur = max(x, cur + x)`
`best = max(best, cur)`

If the running sum has gone negative, it can only hurt what comes next, so drop it.

```cpp
int cur = nums[0], best = nums[0];
for (int i = 1; i < nums.size(); i++) {
    cur = max(nums[i], cur + nums[i]);
    best = max(best, cur);
}
return best;
```

## Why it's DP
`dp[i]` = max sum of a subarray that ends at i, and `dp[i] = max(nums[i], dp[i-1] + nums[i])`. Only `dp[i-1]` is ever needed, so the space is O(1).

## Traps
- **All negative** input: initialise with `nums[0]`, not 0, or you'll return 0 wrongly.
- To get the subarray itself, record the start index whenever you restart.

## Variants
- Max product subarray (track both max and min)
- Max circular subarray (total − min subarray)
- [[LC 121 - Best Time to Buy and Sell Stock]] is Kadane on the price differences.

## Problems
- [[LC 53 - Maximum Subarray]]
