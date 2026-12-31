---
tags: [problem, binary-search]
lc: 875
difficulty: Medium
status: todo
link: https://leetcode.com/problems/koko-eating-bananas/
---
# LC 875 - Koko Eating Bananas

**Link:** [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) · [[Day 04]]
**Patterns:** [[Binary Search on Answer]] · **DS:** [[Array]]

## Problem
`piles[i]` bananas in each pile. Each hour Koko picks one pile and eats up to `k` bananas from it. If the pile has fewer, she finishes it and waits out the rest of the hour. What's the **minimum `k`** that finishes everything within `h` hours?

## One-line idea
> If speed `k` works, any faster speed works too (monotonic). Binary search `k` in `[1, max(piles)]`, checking `Σ ceil(pile / k) ≤ h`.

## Brute force
Try `k = 1, 2, 3, …` until one works: O(max · n).

## Optimal
```cpp
int minEatingSpeed(vector<int>& piles, int h) {
    int lo = 1, hi = *max_element(piles.begin(), piles.end()), ans = hi;
    while (lo <= hi) {
        int mid = lo + (hi - lo) / 2;
        long long hours = 0;
        for (int p : piles) hours += (p + (long long)mid - 1) / mid;   // ceil(p / mid)
        if (hours <= h) { ans = mid; hi = mid - 1; }   // fast enough → try slower
        else lo = mid + 1;                              // too slow → go faster
    }
    return ans;
}
```

## Complexity
- Time O(n · log(max pile)), Space O(1)

## Traps
- **`hours` must be `long long`.** With 10⁴ piles of up to 10⁹ bananas at speed 1, the total overflows `int`.
- Ceiling division: `(p + k - 1) / k`. Plain `p / k` rounds down and undercounts the hours.
- `hi = max(piles)` is enough, because at that speed every pile takes exactly 1 hour.
- `lo = 1`, not 0, or you divide by zero.

## Related
- [[LC 1011 - Capacity To Ship Packages Within D Days]] (same recipe)
