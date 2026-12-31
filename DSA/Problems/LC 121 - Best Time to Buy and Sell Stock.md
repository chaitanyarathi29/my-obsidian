---
tags: [problem, arrays, greedy]
lc: 121
difficulty: Easy
status: todo
link: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/
---
# LC 121 - Best Time to Buy and Sell Stock

**Link:** [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) · [[Day 01]]
**Patterns:** [[Greedy]], [[Kadane's Algorithm]] · **DS:** [[Array]]

## Problem
Buy once and sell once later. Return the max profit, or 0 if you can't make one.

## One-line idea
> On each day, pretend you sell today. The best buy was the **minimum price so far**.

## Brute force
Every pair `i < j`: O(n²).

## Optimal
```cpp
int maxProfit(vector<int>& prices) {
    int minPrice = INT_MAX, best = 0;
    for (int p : prices) {
        minPrice = min(minPrice, p);
        best = max(best, p - minPrice);
    }
    return best;
}
```

## Complexity
- Time O(n), Space O(1)

## Kadane view
Let `diff[i] = prices[i] - prices[i-1]`. Profit = the max subarray sum of `diff` (floored at 0) → [[LC 53 - Maximum Subarray]].

## Traps
- Update the min **before** computing profit (or after; both work because `p - p = 0`). Just make sure you never sell before buying.
- Prices that only decrease → answer is 0, not negative.

## Related
- Stock II (LC 122, unlimited trades) → add every positive diff
