---
tags: [problem, binary-search, greedy]
lc: 1011
difficulty: Medium
status: todo
link: https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/
---
# LC 1011 - Capacity To Ship Packages Within D Days

**Link:** [Capacity To Ship Packages Within D Days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) · [[Day 04]]
**Patterns:** [[Binary Search on Answer]], [[Greedy]] · **DS:** [[Array]]

## Problem
Packages must ship **in the given order**, and each day the ship carries a contiguous group with total weight ≤ capacity. Find the **minimum capacity** that ships everything within `days`.

## One-line idea
> Binary search the capacity in `[max(w), sum(w)]`. Check it greedily: fill each day until the next package won't fit, then count the days.

## Optimal
```cpp
int shipWithinDays(vector<int>& weights, int days) {
    int lo = *max_element(weights.begin(), weights.end());   // must fit the heaviest
    int hi = accumulate(weights.begin(), weights.end(), 0);  // everything in 1 day
    int ans = hi;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        int need = 1, load = 0;
        for (int w : weights) {
            if (load + w > mid) { need++; load = 0; }        // start a new day
            load += w;
        }
        if (need <= days) { ans = mid; hi = mid - 1; }       // feasible → try smaller
        else lo = mid + 1;
    }
    return ans;
}
```

## Why the greedy check is correct
Packing as much as possible into each day never needs **more** days than any other split. So if greedy needs more than `days`, no split works for that capacity.

## Complexity
- Time O(n · log(sum)), Space O(1)

## Traps
- `lo = max(weights)`, **not 1**. With a smaller capacity the heaviest package can't ship at all, and the greedy loop would quietly miscount.
- Start `need` at 1 (the first day), not 0.

## Same problem in disguise
- Split Array Largest Sum (LC 410): split into k contiguous parts and minimise the largest sum
- Book Allocation / Painter's Partition (classic GFG / TLE problems)

## Related
- [[LC 875 - Koko Eating Bananas]]
