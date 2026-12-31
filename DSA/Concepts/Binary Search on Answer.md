---
tags: [concept]
---
# Binary Search on Answer

Back to [[00 Home]] · Builds on [[Binary Search]] · Day: [[Day 04]]

## Core idea
Sometimes you can't search the array directly, but you **can check** whether a given answer `x` is achievable, using a greedy `feasible(x)` in O(n).
If feasibility is **monotonic** (once `x` works, every bigger `x` also works), then binary search over the **range of possible answers**.

```
answer x:    1  2  3  4  5  6  7  8
feasible:    F  F  F  T  T  T  T  T    → minimum answer = first T
```

## How to recognise it
- "**minimum** speed / capacity / time / days **such that** …"
- "**minimise the maximum**", e.g. the largest subarray sum, or the largest load per day
- "**maximise the minimum**", e.g. the gap between placed items (aggressive cows)
- The constraints allow huge answers (up to 10⁹), but checking a single answer is easy

## Recipe
1. **Answer range:** `lo` = the smallest answer that could possibly work, `hi` = one that surely works.
2. **`feasible(x)`:** usually one greedy pass over the array.
3. **Direction:** minimise → find the first true. Maximise → find the last true.

## Template (minimise)
```cpp
long long lo = LOW, hi = HIGH, ans = HIGH;
while (lo <= hi) {
    long long mid = lo + (hi - lo) / 2;
    if (feasible(mid)) { ans = mid; hi = mid - 1; }   // works → try smaller
    else lo = mid + 1;                                // too small → go bigger
}
return ans;
```
Maximise: `if (feasible(mid)) { ans = mid; lo = mid + 1; } else hi = mid - 1;`

## Complexity
O(n · log(range)). With a range of 10⁹ that's only about 30 iterations.

## Common `feasible` shapes
| Problem | `feasible(x)` |
|---|---|
| Koko: speed `x` | Σ ceil(pile / x) ≤ h |
| Ship: capacity `x` | greedily pack days in order, days needed ≤ D |
| Split array / book allocation: max sum `x` | greedy number of parts ≤ k |
| Aggressive cows: min gap `x` | greedily place cows, count ≥ k |

## Traps
- **Overflow:** sums of up to 10⁴ × 10⁹ need `long long`.
- **`lo` must make sense.** For ship capacity, `lo = max(weight)`, because any smaller capacity can't carry the heaviest package at all.
- Ceiling division: `(a + b - 1) / b` for positive ints.
- Double-check that the predicate really is monotonic.

## Problems
- [[LC 875 - Koko Eating Bananas]]
- [[LC 1011 - Capacity To Ship Packages Within D Days]]
- Later / extra: Split Array Largest Sum (LC 410), Magnetic Force Between Two Balls (LC 1552, aggressive cows), Sqrt(x) (LC 69)
