---
tags: [concept]
---
# Greedy

Back to [[00 Home]]

## Core idea
At each step, take the choice that looks best locally and never go back. It's correct only when a local best choice can't block the global best. Convince yourself with an exchange argument, or with "the best answer so far depends only on a small summary of the past."

## Common shape: track the best of the past
Keep one summary value (min so far, max so far) while scanning:
```cpp
int lo = INT_MAX, ans = 0;
for (int x : arr) {
    lo = min(lo, x);
    ans = max(ans, x - lo);
}
```

## Problems
- [[LC 121 - Best Time to Buy and Sell Stock]] — buy at the lowest price seen so far
- [[LC 11 - Container With Most Water]] — always drop the shorter wall
- [[LC 435 - Non-overlapping Intervals]] — keep the earliest-ending interval (activity selection, exchange argument)
- [[LC 1011 - Capacity To Ship Packages Within D Days]] — greedy packing as the `feasible()` check in [[Binary Search on Answer]]
- [[Kadane's Algorithm]] is a greedy/DP hybrid
