---
tags: [concept]
---
# Binary Search

Back to [[00 Home]] · Works on [[Array]] · Day: [[Day 04]] · Extension: [[Binary Search on Answer]]

## Core idea
On a **sorted** (more generally, **monotonic**) space, compare with the middle and throw away half. That's **O(log n)**.

The real requirement isn't "sorted array". It's a **monotonic predicate**:
```
index:  0 1 2 3 4 5 6 7
pred:   F F F F T T T T     ← find the first T (or the last F)
```
Every binary search problem comes down to finding this boundary.

## Always compute mid like this
```cpp
int mid = lo + (hi - lo) / 2;   // not (lo + hi) / 2, which can overflow int
```

---

## Template 1: find an exact value (closed interval `[lo, hi]`)
```cpp
int lo = 0, hi = n - 1;
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (a[mid] == target) return mid;
    if (a[mid] < target) lo = mid + 1;
    else hi = mid - 1;
}
return -1;
```

## Template 2: boundary with an `ans` variable (the easiest to get right)
Find the **first index where `pred` is true**:
```cpp
int lo = 0, hi = n - 1, ans = n;     // ans = "not found" default
while (lo <= hi) {
    int mid = lo + (hi - lo) / 2;
    if (pred(mid)) { ans = mid; hi = mid - 1; }   // mid works → try further left
    else lo = mid + 1;
}
return ans;
```
To find the **last** true instead, flip it: on true, set `ans = mid; lo = mid + 1;`.

## Template 3: `lo < hi`, converging (no `ans` variable)
```cpp
int lo = 0, hi = n;            // half-open [lo, hi)
while (lo < hi) {
    int mid = lo + (hi - lo) / 2;
    if (pred(mid)) hi = mid;   // mid might be the answer, so keep it
    else lo = mid + 1;
}
return lo;                     // first true (n if none)
```
> ⚠ When you write `lo = mid`, round mid **up** (`lo + (hi - lo + 1) / 2`), or the loop can run forever with `lo == mid`.

## Lower bound / upper bound
| Name | Meaning | `pred(i)` |
|---|---|---|
| lower_bound(x) | first index with `a[i] >= x` | `a[i] >= x` |
| upper_bound(x) | first index with `a[i] > x` | `a[i] > x` |

- Last index with `a[i] <= x` = `upper_bound(x) - 1`
- Count of `x` = `upper_bound(x) - lower_bound(x)`

## C++ STL
```cpp
int i = lower_bound(v.begin(), v.end(), x) - v.begin();   // first >= x
int j = upper_bound(v.begin(), v.end(), x) - v.begin();   // first > x
bool found = binary_search(v.begin(), v.end(), x);
// on a set / map, call the member: s.lower_bound(x), which is O(log n)
// (std::lower_bound on a set is O(n))
```

## Variants seen today
- **Rotated sorted array:** at least one half `[lo, mid]` or `[mid, hi]` is always sorted. Work out which one, then decide whether the target lies inside it.
- **2D matrix:** index `k` of the flattened matrix maps to `(k / cols, k % cols)`.
- **Answer space:** binary search over the possible **answers**, not over indices → [[Binary Search on Answer]].
- **Partition:** binary search over the split position ([[LC 4 - Median of Two Sorted Arrays]]).

## Traps
- `lo <= hi` vs `lo < hi`: pick one template and stick with it.
- `hi = mid` vs `hi = mid - 1`: if mid can still be the answer, keep it.
- `(int)v.size() - 1` on an empty vector → use signed ints.
- Mixing up ascending and descending order.

## Problems
- [[LC 704 - Binary Search]]
- [[LC 34 - Find First and Last Position of Element in Sorted Array]]
- [[LC 33 - Search in Rotated Sorted Array]]
- [[LC 153 - Find Minimum in Rotated Sorted Array]]
- [[LC 74 - Search a 2D Matrix]]
- [[LC 4 - Median of Two Sorted Arrays]]
- On answer: [[LC 875 - Koko Eating Bananas]], [[LC 1011 - Capacity To Ship Packages Within D Days]]
- Also: the follow-up in [[LC 209 - Minimum Size Subarray Sum]] (binary search on prefix sums)
