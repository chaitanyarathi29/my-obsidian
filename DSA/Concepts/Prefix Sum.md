---
tags: [concept]
---
# Prefix Sum

Back to [[00 Home]] · Works on [[Array]]

## Core idea
Precompute running totals so **any range sum takes O(1)**.

`pre[i]` = sum of the first `i` elements (so `pre[0] = 0`, size n+1)
`sum(l..r) = pre[r+1] - pre[l]`

```cpp
vector<long long> pre(n + 1, 0);
for (int i = 0; i < n; i++) pre[i + 1] = pre[i] + nums[i];
```
> Use `long long` when sums can exceed about 2·10⁹. `int` overflow is a silent bug in C++.

> Using size **n+1 with a leading 0** removes every `l == 0` special case.

## Extensions
- **Prefix + suffix product.** The answer at `i` = product of everything to the left × everything to the right. See [[LC 238 - Product of Array Except Self]].
- **Prefix sum + hash map** counts subarrays with sum K. A subarray `(j, i]` has sum K when `pre[i] - pre[j] = K`, i.e. `pre[j] = pre[i] - K`. Keep a count of the prefix sums seen so far. See [[LC 560 - Subarray Sum Equals K]].
- Works with **negative numbers** (a sliding window doesn't).

## Problems
- [[LC 303 - Range Sum Query Immutable]]
- [[LC 238 - Product of Array Except Self]]
- [[LC 560 - Subarray Sum Equals K]]
- [[LC 42 - Trapping Rain Water]] — prefix **max** and suffix **max** arrays (same idea, with `max` in place of `+`)
- Related: [[Kadane's Algorithm]] (max subarray, can also be seen via prefix sums: `max(pre[i] - min pre[j<i])`)
